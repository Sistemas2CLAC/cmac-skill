# Dominio: Design, Motion e Audiovisual (Motion Architect)

## Diretrizes Tecnicas

- **Seamless Loops (Animacao):** Garanta que a posicao, tangente e derivada primeira (velocidade) da curva de interpolacao no instante final ($t = 1$) sejam identicas as do instante inicial ($t = 0$) para eliminar saltos visuais.
- **Audio Loops:** Realize cortes estritamente em pontos de cruzamento por zero (zero-crossing points) da forma de onda e na mesma inclinacao de fase, ou aplique micro-crossfades (2 ms a 10 ms) para suprimir cliques e transientes acusticos.
- **UX Feedback Loops:** Estruture ciclos comportamentais e de retencao seguindo o modelo ciclico: Gatilho -> Acao -> Recompensa Variavel -> Investimento, evitando loops de atrito ou fadiga de notificacao.
- **Sincronia de Frames:** Alinhe duracoes de ciclos visuais a multiplos inteiros do frame rate alvo (ex.: 24, 30 ou 60 fps) para evitar drift temporal em exportacoes Lottie, CSS ou video.

## Padrao de Referencia: Interpolacao Ciclica Suave (Seamless Wave)

Para criar oscilacoes continuas sem descontinuidade nas extremidades do ciclo, utilize funcoes trigonometricas normalizadas no intervalo $t \in [0, 1]$:

```javascript
/**
 * Retorna um valor suave entre 0 e 1 que inicia e termina exatamente em 0
 * com derivada primeira nula nas extremidades (sem solavanco visual).
 * @param {number} t - Progresso normalizado do ciclo [0.0, 1.0]
 */
function seamlessPingPong(t) {
    return 0.5 * (1 - Math.cos(2 * Math.PI * t));
}
```
