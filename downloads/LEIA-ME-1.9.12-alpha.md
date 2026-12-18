# oBobo_kk — Amethyst Guardian 1.9.12-alpha

## O que mudou nesta versão

O botão **Amethyst Guardian** do menu de pausa (ESC) agora abre uma central de configurações. Ela funciona **sem ter um Guardião**.
### Gráficos
- **Qualidade:** Baixo, Médio, Alto e Fabuloso ajustam tudo de uma vez. Se você mudar um item sozinho, a qualidade aparece como "Personalizado".
- **Partículas de todo o mod:** criaturas, chefe, Guardião, armas, ritual e blocos. No Baixo saem cerca de 25% das partículas; no Fabuloso saem mais que o normal.
- **Brilho no escuro:** olhos, cristais e gemas das criaturas, do Colosso, do Guardião e da foice. Pode ser desligado.
- **Brilho da armadura:** pode ficar pulsando, fixo ou desligado.
- **Efeitos das armaduras:** liga ou desliga.
- **Brilhos nas criaturas do santuário:** liga ou desliga (vem ligado no Fabuloso).
- **Efeitos do Guardião:** baixos, médios ou altos.
### Sons
- Volume separado (0 a 100%) para: criaturas do santuário, Colosso, Guardião, armas e magia, rituais e blocos, e interface.
- Funciona também em servidor: o servidor manda cada som com o volume escolhido por cada jogador.
### Teclas
- **Todas** as teclas do mod numa tela só: menu, mochila, habilidades 1 a 7, modo da IA, grimório, conquistas e a nova tecla "Abrir configurações" (vem sem atalho).
- Clique, aperte a tecla nova e pronto. ESC deixa a tecla sem atalho. Conflitos com outras teclas aparecem em vermelho. Dá para restaurar uma tecla ou todas.
### Interface
- Liga ou desliga a barra de habilidades, as cargas do Escudo de Ametista e a prévia animada do menu do Guardião.
- Atalho para os slots de acessórios e um botão para restaurar tudo.
### Jogo (arquivo `config/amethystguardian.json`)
- Vida e dano das criaturas do santuário (25% a 400%), vida e dano do Colosso, criaturas dormindo longe do jogador e a distância para acordarem.
- Alcance e espera da Bússola do Santuário, e se as traças invocadas somem.
- No mundo de um jogador, você muda isso direto pela tela. Num servidor, só o dono do servidor muda, editando o arquivo.
### Correções
- **O menu do Guardião não abria pelo ESC ou pela tecla U** quando ele estava a mais de 8 blocos. Agora abre com o Guardião a qualquer distância, desde que ele esteja carregado. Se não estiver, aparece a posição dele no chat.
- A tela antiga de configurações, que não abria por nenhum caminho, foi trocada pela nova.

---
**Requisitos:** Minecraft 26.3 · Fabric Loader 0.20.1+ · Fabric API · GeckoLib 5.5.7+ · Java 25
