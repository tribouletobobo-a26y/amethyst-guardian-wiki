# oBobo_kk — Amethyst Guardian 1.9.16-alpha

## O que mudou nesta versão

### Criaturas grandes demais para os corredores
- O **Guardião de Geodo** ficava preso nas paredes: o modelo era mais largo e mais alto que a caixa de colisão. Agora o modelo está 22% menor (cerca de 2,1 blocos de altura) e a caixa tem 1,2 × 2,1.
- A **Aranha de Cristal** (as pernas tinham 3,7 blocos de envergadura) ficou 25% menor, e a **Sentinela Fantasma**, 18% menor (caixa de 2,2 de altura). As três passam pelos corredores de 3 de largura e por baixo dos arcos.
### Criaturas brigando entre si
- Flechas, ondas, giros e projéteis de uma criatura acertavam outra, e a atingida revidava e chamava as outras. Agora as criaturas do santuário e o Colosso são **aliados**: não se ferem e nunca escolhem um aliado como alvo.
- O teste automático confere que um golpe de uma criatura não fere as outras nem o Colosso.
### Ataques de costas
- Só a cabeça virava para o alvo; o corpo demorava a girar, e os golpes e tiros saíam de lado ou de costas. Agora, em combate, o corpo inteiro gira para encarar o alvo (até 25° por tick; o Guardião de Geodo, 14°).
- O Guardião de Geodo para de seguir você depois que a martelada começa, então ainda dá para desviar.

---
**Requisitos:** Minecraft 26.3 · Fabric Loader 0.20.1+ · Fabric API · GeckoLib 5.5.7+ · Java 25
