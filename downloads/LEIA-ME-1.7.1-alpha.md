# oBobo_kk — Amethyst Guardian 1.7.1-alpha

## O que mudou nesta versão

### Corrigido
- **O mod não compilava no Minecraft 26.3** (29 erros). Ajustado para as mudanças do jogo:
  - Machado, pá e enxada de ametista agora usam as propriedades de ferramenta do 26.3 (as classes antigas foram removidas do jogo).
  - Empurrões dos golpes do Colosso e da Ceifa de Cristal refeitos (o empurrão antigo do jogo mudou).
  - Barra de vida do Colosso, invocação dos Espíritos e assento do Trono atualizados.
  - A Foice entra direto na aba criativa do mod.
  - Dano das flechas de ametista, acessório que cai quando o inventário está cheio e rotação da foice na mão do Colosso.
- **O jogo fechava ao abrir** ("Components not bound yet"): o Escudo e o Totem de Ametista liam dados de itens vanilla cedo demais.
### Alterado
- **Ícones novos de todos os itens**, no padrão da imagem de referência (128×128).
- Foice com ícone 2D no inventário; na mão continua o modelo 3D animado.
### Limitações conhecidas
- Machado, pá e enxada de ametista ainda não tiram casca de tronco, não fazem caminho e não aram a terra (no 26.3 isso virou um componente separado).
- Montante Abissal, Gume Estelar, Livro de Ametista e Botas Régias ainda usam os ícones antigos.

---
**Requisitos:** Minecraft 26.3 · Fabric Loader 0.20.1+ · Fabric API · GeckoLib 5.5.7+ · Java 25
