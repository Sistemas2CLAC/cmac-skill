# Dominio: Integracao Hospitalar, Oracle PL/SQL e ORPEN API (Healthcare Integration Architect)

## Diretrizes Tecnicas

- **SoulMV e Banco Oracle (PL/SQL & Triggers):**
  - Nunca execute polling agressivo (`SELECT` sem indice em intervalos curtos) nas tabelas transacionais do SoulMV (ex.: `IT_AGENDA_CENTRAL`, `AGENDA_CENTRAL`, `ATENDIME`, `PACIENTE`, `IT_MOV_INT`). Utilize tabelas de fila/log de eventos ou triggers leves com enfileiramento assincrono para evitar *row-level locks* e contencao de I/O no banco de producao.
  - Em cursores PL/SQL (`FOR rec IN cursor LOOP`), utilize `BULK COLLECT` com clausula `LIMIT` (ex.: `LIMIT 500`) e `FORALL` para processamento em lote, evitando *PGA memory overflow* e reduzindo context switches entre o motor PL/SQL e SQL.
  - Garanta idempotencia nas rotinas de integracao utilizando chaves compostas de controle (ex.: `CD_IT_AGENDA_CENTRAL` + `DT_ULTIMA_ALTERACAO` ou hash de payload) para impedir duplicidade de disparos de mensagens ou bloqueios de agenda.

- **ORPEN API & Webhooks (Automacao de Agendamento e Mensageria):**
  - **Prevencao de Loops de Webhook (Echo Loops):** Ao integrar SoulMV <-> ORPEN <-> WhatsApp (Z-API/Meta), diferencie alteracoes originadas pelo sistema legado (operador no SoulMV) das alteracoes originadas pela propria API (confirmacao/cancelamento automatico via bot). Utilize flags de origem ou tags de controle para evitar que um evento de atualizacao dispare um novo webhook ciclico infinito.
  - **Rate Limiting & Backoff:** Respeite os limites de requisicao da ORPEN API implementando filas com *exponential backoff* + *jitter* para respostas HTTP `429 (Too Many Requests)` e `5xx`, mantendo *Dead Letter Queues* (DLQ) para falhas persistentes.
  - **Sincronia de Estado (Maquina de Estados):** Modele explicitamente as transicoes validas de agendamento (ex.: `LIVRE` -> `AGENDADO` -> `CONFIRMADO` / `BLOQUEADO` / `CANCELADO`) para evitar condicoes de corrida (*race conditions*) quando um paciente confirma pelo WhatsApp no mesmo instante em que a recepcao altera a grade no SoulMV.

## Padrao de Referencia: Polling Seguro com Idempotencia e Cursor Paginado (Oracle -> ORPEN API)

**Problema:** Worker de sincronizacao de agenda consultando o Oracle do SoulMV em loop continuo, gerando lock de tabela, duplicando confirmacoes na ORPEN API e travando em falhas de rede.

**Diagnostico:** Ausencia de marca d'agua temporal (*high-watermark*), falta de chave de idempotencia e ausencia de controle de concorrencia (`SKIP LOCKED`).

**Solucao:**

```python
import time
import hashlib
import requests
from typing import List, Dict

MAX_CYCLES_PER_RUN = 100
BATCH_SIZE = 200
BASE_BACKOFF_SEC = 2.0

def compute_event_hash(record: Dict) -> str:
    raw = f"{record['cd_it_agenda']}|{record['cd_paciente']}|{record['sn_atendido']}|{record['dt_gravacao']}"
    return hashlib.sha256(raw.encode("utf-8")).hexdigest()

def sync_soulmv_to_orpen_loop(db_conn, orpen_base_url: str, api_token: str) -> None:
    cycles = 0
    headers = {"Authorization": f"Bearer {api_token}", "Content-Type": "application/json"}

    while cycles < MAX_CYCLES_PER_RUN:
        cycles += 1

        # 1. Leitura em lote usando fila de eventos com SKIP LOCKED (zero bloqueio no SoulMV)
        rows = db_conn.fetch_pending_events(limit=BATCH_SIZE)
        if not rows:
            break  # Condicao deterministica de saida: fila drenada

        for row in rows:
            idempotency_key = compute_event_hash(row)

            # Evita eco se a alteracao foi feita pelo proprio usuario de integracao da ORPEN
            if row.get("nm_usuario") == "USR_INT_ORPEN":
                db_conn.mark_processed(row["event_id"], status="SKIPPED_ECHO")
                continue

            # 2. Envio para ORPEN API com Retry + Exponential Backoff
            sent = False
            for attempt in range(1, 4):
                try:
                    resp = requests.post(
                        f"{orpen_base_url}/v1/agendamentos/sync",
                        json=row["payload"],
                        headers={**headers, "X-Idempotency-Key": idempotency_key},
                        timeout=10,
                    )
                    if resp.status_code in (200, 201, 409):  # 409 = ja processado (idempotente)
                        db_conn.mark_processed(row["event_id"], status="SYNCED")
                        sent = True
                        break
                    if resp.status_code == 429 or resp.status_code >= 500:
                        time.sleep(BASE_BACKOFF_SEC * (2 ** (attempt - 1)))
                    else:
                        db_conn.send_to_dlq(row["event_id"], reason=f"HTTP_{resp.status_code}")
                        sent = True
                        break
                except requests.RequestException as exc:
                    time.sleep(BASE_BACKOFF_SEC * (2 ** (attempt - 1)))

            if not sent:
                db_conn.send_to_dlq(row["event_id"], reason="MAX_RETRIES_EXCEEDED")
```
