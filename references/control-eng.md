# Dominio: Engenharia de Controle e Automacao (Control Engineer)

## Diretrizes Tecnicas

- **Fechamento de Malha:** Toda malha fechada deve explicitar a topologia completa: Sensor -> Comparador/Erro -> Controlador -> Atuador -> Planta -> Feedback.
- **Ajuste de PID:** Implemente protecao contra integral windup (clamp do termo integral ou back-calculation) e aplique filtragem passa-baixa no termo derivativo ($D$) para evitar amplificacao de ruido de alta frequencia.
- **Histerese:** Aplique bandas mortas (deadbands) ou gatilhos de duplo limiar (Schmitt trigger) em sensores ruidosos para evitar comutacoes rapidas e desgaste mecanico (chatter).
- **CLP/PLC e RPA:** Respeite o ciclo de varredura deterministico (Leitura de Entradas -> Execucao da Logica -> Atualizacao de Saidas) e defina watchdogs de hardware/software para falhas de comunicacao.

## Padrao de Referencia: Controle On-Off com Histerese e Trava Temporal

**Problema:** Aquecedor industrial controlado por rele comutando repetidamente perto do setpoint devido a ruido no termopar.

**Diagnostico:** Ausencia de banda morta (histerese) em torno do limiar de acionamento.

**Solucao:**

```python
class BangBangHysteresisController:
    def __init__(self, setpoint: float, deadband: float, min_switch_delay_sec: float):
        self.setpoint = setpoint
        self.half_band = deadband / 2.0
        self.min_switch_delay = min_switch_delay_sec
        self.state = False  # False: OFF, True: ON
        self.last_switch_time = 0.0

    def update(self, current_temp: float, current_time: float) -> bool:
        # Trava temporal para protecao da contatora mecanica
        if (current_time - self.last_switch_time) < self.min_switch_delay:
            return self.state

        lower_limit = self.setpoint - self.half_band
        upper_limit = self.setpoint + self.half_band

        if self.state and current_temp >= upper_limit:
            self.state = False
            self.last_switch_time = current_time
        elif not self.state and current_temp <= lower_limit:
            self.state = True
            self.last_switch_time = current_time

        return self.state
```
