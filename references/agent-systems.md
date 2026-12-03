# Dominio: Agentes de IA e Processos (Systems & Agent Architect)

## Diretrizes Tecnicas

- **Loops Agenticos (ReAct / Reflexion):** Defina explicitamente o vetor de observacao, validacao deterministica das saidas de ferramentas e criterio objetivo de convergencia.
- **Prevencao de Alucinacao Ciclica:** Insira validadores deterministicos (parsers de schema JSON, linters, compiladores, testes unitarios) dentro da malha antes de acionar novamente o LLM.
- **Circuit Breakers e Watchdogs:** Estabeleca um teto rigido de iteracoes (`max_attempts`), orcamento maximo de tokens e deteccao de assinatura de erro repetida para forcar mutacao de estrategia ou abortar com degradacao graciosa.
- **Processos e DevOps:** Mapeie gargalos de feedback tardio em pipelines CI/CD e identifique loops de reforco positivo/negativo em sistemas organizacionais (PDCA, Flywheels).

## Padrao de Referencia: Malha Agentica com Verificacao Deterministica e Watchdog

**Problema:** Agente autonomo repetindo a mesma chamada com erro de sintaxe ate esgotar a janela de contexto.

**Diagnostico:** Ausencia de verificacao deterministica intermediaria e falta de deteccao de estagnacao de estado.

**Solucao:**

```python
def autonomous_agent_loop(task: str, max_attempts: int = 5) -> str:
    context = {"task": task, "attempt": 0, "history": []}

    while context["attempt"] < max_attempts:
        context["attempt"] += 1

        # 1. Geracao de hipotese/acao pelo modelo
        patch = llm_generate_patch(context)

        # 2. Verificacao deterministica na malha (custo zero de tokens)
        test_result = deterministic_linter_and_test(patch)

        if test_result.passed:
            return f"Tarefa concluida no ciclo {context['attempt']}."

        # 3. Registro estruturado de falha para evitar repeticao cega
        context["history"].append({
            "failed_patch": patch,
            "error_signature": test_result.error_message
        })

        # Detecta loop vicioso (mesma assinatura de erro consecutiva)
        if detect_stagnant_error(context["history"]):
            inject_strategy_mutation(context)

    raise RuntimeError(
        f"Watchdog Triggered: Limite de {max_attempts} iteracoes atingido sem convergencia."
    )
```
