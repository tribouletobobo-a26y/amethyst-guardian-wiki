# oBobo_kk — Amethyst Guardian 1.9.6-alpha

## O que mudou nesta versão

### Corrigido
- **Martelada e salto com martelada:** as mãos e o martelo davam voltas sem parar no meio do golpe. Havia duas causas:
  - Com o martelo de pé, os ângulos de rotação dele se confundiam (travamento de eixos). Agora o martelo tem dois ossos, um só para girar no chão e outro para o balanço.
  - Em cada quadro, o braço podia pular para outra posição que alcançava o mesmo ponto do cabo. Agora cada quadro parte da posição do anterior, e a mão de baixo escorrega pelo cabo devagar, sem pular.
### Alterado
- O martelo dá um pequeno **quique** depois de bater no chão, e o corpo afunda e volta com o impacto.
- Na martelada e no salto, o martelo volta ao lugar girando suave, sem mudar de posição de uma vez no fim.

---
**Requisitos:** Minecraft 26.3 · Fabric Loader 0.20.1+ · Fabric API · GeckoLib 5.5.7+ · Java 25
