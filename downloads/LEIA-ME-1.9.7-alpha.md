# oBobo_kk — Amethyst Guardian 1.9.7-alpha

## O que mudou nesta versão

### Alterado
- **Os golpes do Guardião foram trocados e a animação reformulada.** Martelada, golpe de lado e salto com martelada saíram.
  - O martelo agora fica preso à mão da ponta do cabo: mão e martelo se movem como uma peça só, sem cálculo de braço quadro a quadro. Isso acaba de vez com os giros das mãos e do martelo.
  - Nos golpes a outra mão solta o cabo e abre para equilibrar.
  - Uma correção automática levanta o braço só o necessário para a cabeça do martelo nunca entrar no chão.
- **Golpes novos:**
  - **Golpe ascendente:** varre de baixo para cima na frente e joga o alvo para o alto.
  - **Pancada:** a cada três golpes, ergue o martelo com um braço e bate no chão. O martelo quica e o corpo sente o impacto.
  - **Giro:** quando tem gente dos lados ou atrás, ou dois ou mais por perto, dá uma volta inteira com o martelo e acerta tudo em volta.
  - **Pisão sísmico:** a cada ~10 s, de 4 a 10 blocos, levanta o pé, pisa e bate o martelo. Uma onda de cristal corre pelo chão até 7 blocos, e quem pular na hora escapa.
- Parado, andando, dano e morte foram refeitos no mesmo sistema.

---
**Requisitos:** Minecraft 26.3 · Fabric Loader 0.20.1+ · Fabric API · GeckoLib 5.5.7+ · Java 25
