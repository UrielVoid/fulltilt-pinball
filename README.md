# fulltilt-pinball

Projeto de investigação e planejamento para unificação de mesas do **Full Tilt! Pinball** em um APK Android.

## Estrutura das mesas

| Grupo | Status | Arquivo ZIP | DAT |
|-------|--------|-------------|-----|
| **FT1** | Validadas | `FULLTILT.zip` | CADET.DAT, DRAGON.DAT, PIRATES.DAT |
| **FT2** | Validadas | `Alien.zip`, `Hero.zip`, `Mad.zip` | ALIEN.DAT, HERO.DAT, MAD.DAT |

## Formato de dados `.DAT`

- **Assinatura**: `PARTOUT(4.0)RESOURCE` (183 bytes de header)
- **Regra uniforme**: tipo 0 = `int16` fixo (2 bytes); todo tipo ≠ 0 = `uint32` tamanho + payload
- **EOF exato**: todos os 6 DATs (3 FT1 + 3 FT2) fecham em `pos == len(dat)`
- **Tipos de campo**: apenas `0,1,3,5,9,10,11,12` — nenhum tipo 14/15/16 (bug anterior de "tipo 15" foi corrigido na regra uniforme)
- **369 grupos nomeados** por mesa; temas: Space Cadet, Dragon's Keep, Pirate's Cove, Space Alien, Super Hero, Mad Scientist

## Arquivos binários `.EXE`

- Todos os EXEs são **NE v6.01 (Win16/Win3.1)**
- Caminho recomendado para FT2: **pcrecomp** (recompilação estática Win95/Win31)
- FT1: motor próprio (Excelsies/iscle), não usa os EXEs originais

## Status do projeto

- ✅ 6 zips validados (sem erros EOCD, integridade confirmada)
- ✅ 6 DATs walkados com regra uniforme (EOF exato em todos)
- ✅ Formato de dados idêntico entre FT1 e FT2
- ⏳ Modo plano READ‑ONLY ativo — Etapa 2 (merge Excelsies ↔ iscle/android) depende de aprovação do usuário
- 📁 Repositório: https://github.com/UrielVoid/fulltilt-pinball

## Próximos passos (após aprovação)

1. Etapa 2: merge do motor Excelsies com o esqueleto iscle/android
2. Gerar APK com as 6 mesas (Cadet, Dragon, Pirates, Alien, Hero, Mad)
3. Integração de som (WAV/MID) e BMPs
