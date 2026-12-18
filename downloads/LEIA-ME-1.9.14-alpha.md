# oBobo_kk — Amethyst Guardian 1.9.14-alpha

## O que mudou nesta versão

### Grimório
- Novo capítulo **Santuário do Geodo**: a fortaleza e os 3 andares, a Bússola do Santuário, as 5 criaturas e como enfrentar cada uma, o saque de cada andar e a arena do Colosso.
- Novo capítulo **Configurações**: onde ficam, gráficos, sons, teclas, interface, regras do mundo e Mod Menu.
- Nova página **Conquistas** no começo e página **Blocos de construção** em Estruturas.
- Textos atualizados: bônus das armaduras e níveis das armas (balanceamento da 1.9.11), troca de teclas pela central de configurações, menu do Guardião a qualquer distância e posição dos slots de acessório.
- **Receitas:** agora são 72. Entraram a Bússola do Santuário, os 13 blocos de construção e os Tijolos Rachados (feitos na fornalha).
- Corrigidos ícones e nomes que estavam errados nas receitas: calcita, basalto liso e gancho de armadilha apareciam com ícone quebrado ou com o código no lugar do nome.
- O índice cabe os 12 capítulos.
### Testes automáticos (a versão só é publicada se todos passarem)
- **Dados:** todas as receitas, conquistas e tabelas de saque do mod precisam carregar. Se o jogo descartar alguma por erro, o teste falha.
- **Baús:** cada baú do santuário é aberto 10 vezes e precisa dar itens.
- **Combate:** cada criatura nasce numa arena de vidro com um alvo. Esqueleto, Aranha, Traça, Sentinela e Guardião de Geodo precisam acertar o alvo em 25 segundos. Depois, todas as criaturas, o Colosso e o Guardião de Ametista levam dano e morrem, sem erro.
- **Grimório:** confere se toda textura e todo nome usado no Grimório existem no mod ou no Minecraft.

---
**Requisitos:** Minecraft 26.3 · Fabric Loader 0.20.1+ · Fabric API · GeckoLib 5.5.7+ · Java 25
