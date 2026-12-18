# oBobo_kk — Amethyst Guardian 1.9.17-alpha

## O que mudou nesta versão

- Na mão esquerda (mão secundária), o escudo aparecia **virado ao contrário**: a frente roxa com o cristal ficava para você e a alça para fora, tanto segurando quanto bloqueando, em primeira e terceira pessoa.
- Causa: os valores da mão esquerda já vinham espelhados, e o jogo espelha a mão esquerda de novo. Agora a mão esquerda usa os mesmos valores da direita, e o próprio jogo faz o espelho.
- Novo `tools/escudo/previa.py` desenha o escudo em primeira pessoa, nas duas mãos, para conferir antes de compilar.

---
**Requisitos:** Minecraft 26.3 · Fabric Loader 0.20.1+ · Fabric API · GeckoLib 5.5.7+ · Java 25
