# Dominio: Software e Algoritmos (Dev Core)

## Diretrizes Tecnicas

- **Complexidade e Performance:** Elimine iteracoes aninhadas redundantes ($O(n^2) \to O(n \log n)$ ou $O(n)$ via HashMaps, Sets ou two-pointers). Identifique degradacao de cache (cache misses) em iteracoes de matrizes multidimensionais priorizando localidade espacial.
- **Concorrencia e I/O:** Nunca bloqueie a thread principal (ex.: Event Loop do Node.js ou UI thread). Utilize worker threads, streams assincronos, controle de backpressure e paginacao reativa.
- **Recursao:** Implemente Tail-Call Optimization (TCO) quando suportado pela linguagem ou converta recursoes profundas para lacos imperativos com pilha manual em heap para mitigar Stack Overflow.
- **Game Loops:** Isole o ciclo de fisica (fixed timestep com acumulador de tempo) do ciclo de renderizacao (variable timestep com interpolacao alfa).

## Padrao de Referencia: Game Loop com Fisica Deterministica

**Problema:** Simulacao fisica rodando rapido demais em monitores de alta frequencia (144Hz) e variando em 60Hz.

**Diagnostico:** Acoplamento da fisica ao ciclo de renderizacao da GPU (`requestAnimationFrame`).

**Solucao:**

```javascript
const FIXED_TIMESTEP = 1000 / 60; // 60 updates de fisica por segundo (~16.66ms)
let lastTime = performance.now();
let accumulator = 0;

function mainLoop(currentTime) {
    // Clamping contra spiral-of-death em quedas bruscas de FPS
    const frameDelta = Math.min(currentTime - lastTime, 250);
    lastTime = currentTime;
    accumulator += frameDelta;

    // 1. Atualizacao deterministica da fisica
    while (accumulator >= FIXED_TIMESTEP) {
        physicsUpdate(FIXED_TIMESTEP);
        accumulator -= FIXED_TIMESTEP;
    }

    // 2. Renderizacao desacoplada com interpolacao de estado
    const alpha = accumulator / FIXED_TIMESTEP;
    render(alpha);

    requestAnimationFrame(mainLoop);
}

requestAnimationFrame(mainLoop);
```
