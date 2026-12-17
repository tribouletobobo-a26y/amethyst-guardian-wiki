# oBobo_kk — Amethyst Guardian 1.7.2-alpha

## O que mudou nesta versão

### Corrigido
- **"Erros nos pacotes de dados" ao criar ou abrir um mundo.** O Minecraft 26.3 mudou o formato dos arquivos de dados, e o mod foi atualizado:
  - Conquistas *Santuário*, *Quebrador de Cristais*, *Laço de Cristal* e *Santuário do Geodo* no formato novo de condições.
  - Todas as tabelas de saque (baús do santuário, drops do Colosso, blocos e recompensa do Grimório) no formato novo. Sem isso, as quantidades e a chance de 50% da Foice seriam ignoradas.
- **Escudo de Ametista 3D** não aparecia na mão: o modelo misturava texturas de bloco e de item.
### Para desenvolvedores
- Novo script `tools/dados/converter_26_3.py`, que converte tabelas de saque para o formato do 26.3.

---
**Requisitos:** Minecraft 26.3 · Fabric Loader 0.20.1+ · Fabric API · GeckoLib 5.5.7+ · Java 25
