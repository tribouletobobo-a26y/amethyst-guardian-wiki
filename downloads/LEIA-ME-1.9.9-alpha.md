# oBobo_kk — Amethyst Guardian 1.9.9-alpha

## O que mudou nesta versão

### Adicionado
- **Bússola do Santuário:**
  - Clique com o botão direito e ela acha o **Santuário do Geodo mais próximo** (até ~1600 blocos).
  - A agulha passa a **apontar para ele** e a distância aparece na barra de ação.
  - Tem aro de ouro, mostrador de ametista e agulha de cristal.
  - Receita: bússola no meio, 4 Fragmentos de Ametista nos lados e 4 fragmentos de ametista nos cantos.
  - Espera 3 s entre as buscas, porque a busca é pesada para o servidor. Só funciona no mundo normal.
### Desempenho
- **As criaturas do santuário "dormem"** quando não tem jogador a até 48 blocos e elas não estão perseguindo ninguém: a IA para até alguém chegar. Como quase todas ficam longe do jogador, o servidor faz bem menos trabalho.
- **Menos criaturas fixas:** o caminho principal tem esqueleto só em metade dos trechos, a cripta tem 1 aranha em vez de 1 a 2, e os corredores têm metade da chance de ter esqueleto. As criaturas continuam voltando a nascer.
### Corrigido
- Os avisos de bloco "DUMMY" no teste automático vinham de um santuário de teste colocado em cima de um santuário natural. O teste agora escolhe lugares livres.
- Tags de item sem tradução, que geravam aviso no registro.
- A Traça de Ametista não soltava nada: a tabela de drops dela estava no formato antigo. Foi convertida para o formato do 26.3.

---
**Requisitos:** Minecraft 26.3 · Fabric Loader 0.20.1+ · Fabric API · GeckoLib 5.5.7+ · Java 25
