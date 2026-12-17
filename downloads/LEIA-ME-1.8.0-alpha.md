# oBobo_kk — Amethyst Guardian 1.8.0-alpha

## O que mudou nesta versão

### Adicionado
- **O Santuário do Geodo agora tem 3 andares**, como uma fortaleza de verdade:
  - **Andar de cima:** vestíbulo, biblioteca, capela, refeitório e jardim.
  - **Andar do meio:** prisão, laboratório, tesouraria, biblioteca e refeitório.
  - **Andar de baixo:** cripta, prisão, tesouraria, jardim, capela e a **arena do Colosso**.
- **Escadarias retas** e **escadas em caracol** (em volta de um pilar de ametista) ligam os corredores de um andar ao de cima ou ao de baixo.
- O **caminho principal** atravessa o andar de cima, desce uma **grande escadaria**, cruza o andar do meio, desce outra e chega à arena, no fundo.
- **4 criaturas novas**, que nascem nas salas do santuário e não somem sozinhas:
  - **Esqueleto de Ametista** (26 de vida): ossos lilás e espada de cristal. Prisões, refeitórios, caminho principal, escadarias e corredores.
  - **Golem de Geodo** (90 de vida): lento, com soco que joga longe. Tesourarias e encruzilhadas.
  - **Aranha de Cristal** (20 de vida): rápida, pula no alvo e sobe paredes. Criptas, jardins e laboratórios.
  - **Sentinela Fantasma** (22 de vida): flutua e dispara rajadas de ametista de longe. Bibliotecas, capelas e laboratórios.
  - Cada uma tem modelo e animações próprias (andar, parada e ataque), olhos e cristais que brilham no escuro e saque próprio.
### Alterado
- **Salas maiores:** de 15×15×9 para **19×19×11** blocos, com colunas nos cantos, arandelas nas paredes e teias no teto.
- Santuários bem maiores: de **15 a 38 salas** (média de 25) e uns 140 trechos.
- O santuário começa mais alto (andar de cima entre y −12 e 4) para os 3 andares caberem acima do fundo do mundo.
- Grimório, wiki (fichas das 4 criaturas, página do Santuário) e mapa atualizados.
### Observação
- Só os santuários gerados em **chunks novos** têm o formato novo.
- As criaturas ainda não têm ovo de geração; para testar, use `/summon amethystguardian:amethyst_skeleton` (ou `geode_golem`, `crystal_spider`, `phantom_sentinel`).

---
**Requisitos:** Minecraft 26.3 · Fabric Loader 0.20.1+ · Fabric API · GeckoLib 5.5.7+ · Java 25
