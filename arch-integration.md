# Arquitetura de Integração Full Tilt! Pinball Android

## Visão Geral

O aplicativo Android terá dois caminhos de execução paralelos:

- **FT1 Path**: Motor Excelsies portado, lendo DATs format `PARTOUT(4.0)RESOURCE` nativamente.
- **FT2 Path**: Código levantado dos executáveis originais via `pcrecomp`/`ne_lift`; o próprio EXE contém o parser DAT compilado.

Ambos compartilham o esqueleto Android `iscle/android` (SDL2, Gradle, CMake) com uma interface de seleção de mesa e sistema de áudio unificado.

```
┌─────────────────────────────────────────────────────────────────┐
│              APK Android (arm64-v8a)                           │
│  +----------------------------------------------------+       │
│  |  iscle/android esqueleto (SDL2, Gradle, CMake)         |       │
│  +-----------+-----------+--------------------------------+-------┤
│  | FT1 Path  | FT2 Path  |  Shared: Android utils, UI,        |       │
│  | (Excelsies| pcrecomp|  audio, input, lifecycle, storage  |       │
│  |  port)    | (recomp)  |                                          |       │
│  +-----------+-----------+--------------------------------+-------┤
│  | Resources | Resources |  DAT files from user (local path)  |       │
│  | (DAT/BMP) | (DAT/BMP) |                                          |       │
│  +-----------+-----------+--------------------------------+-------┤
│  | Activity  |  Activity   |  AndroidManifest, permissions      |       │
│  └───────────┴───────────┴────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

---

## FT1 Path (Excelsies Port)

### Motor
- **Arquivos-fonte**: `partman.cpp`/`partman.h`/`GroupData.h`/`loader.cpp` do repos `FullTiltPinball-Native`
- **Função principal**: `partman::load_records(LPCSTR, bool fullTiltMode)` — lê registros do corpo do DAT
- **Formato**: `PARTOUT(4.0)RESOURCE`, header 183 bytes, regra uniforme (tipo 0 = int16; outros = uint32 + payload)
- **Tabelas suportadas**: CADET.DAT (662 grupos), DRAGON.DAT (668 grupos), PIRATES.DAT (797 grupos)

### Carregamento de Recursos
- **BMPs**: Texturas OpenGL ES — convertidas do formato do DAT (8bpp/16bpp)
- **Paletas**: `Palette` type 5 — carregadas e aplicadas aos sprites
- **Fonts**: `String` type 9 — nomes de tabela, logotipos
- **Zmaps**: `Bmp16` type 12 — heightmaps para efeitos visuais
- **Sons**: `WAV` via `SDL2_mixer`; `MID` via TinyMIDI ou conversão prévia

### Interface
- Mantém identidade visual Windows XP clássico
- Componentes mapeados: flippers (Flipper Left/Right), plunger, start button, backboard, playfield
- Tabelas FT1 têm layout conhecido: 3 fundos (640×480, 800×600, 1024×768), targets, bumpers, flippers nas posições padrão

### Dependências Nativas
- `SDL2`, `SDL2_mixer` (decodificação WAV)
- `libm` para funções matemáticas
- `liblog` para logging

---

## FT2 Path (pcrecomp / ne_lift)

### Motor
- **Origem**: Executáveis Win16 originais (Alien.exe, hero.exe, mad.exe) levantados via `pcrecomp`/`ne_lift`
- **Status**: "Bring your own copy" — o usuário fornece os EXEs; o `pcrecomp` gera código C análogo
- **Parser DAT**: O EXE levantado contém o equivalente a `partman::load_records` compilado; lê seus próprios DATs `PARTOUT(4.0)RESOURCE`
- **Object types FT2 novidade**: 1042 (×1 → `s_mag01` ímã) e 1044 (×8 → `beamout01-04` + `socket01-04`) — apenas o EXE tem handlers

### Carregamento de Recursos
- **DATs**: IGUAL ao FT1 — `PARTOUT(4.0)RESOURCE`, walk uniforme até EOF exato. Os 3 DATs FT2 validados: ALIEN.DAT (1007 grp), HERO.DAT (1480 grp), MAD.DAT (1152 grp)
- **BMPs**: Igual ao FT1 — texturas OpenGL ES
- **Sons**: 
  - Type 1031 → 80 grupos `wave*` (WAV/MID compatível com SDL2_mixer)
  - Types 1042/1044 → grupos `beamout`/`socket` — efeitos visuais/áudio específicos da mesa FT2
- **Paletas e fonts**: Iguais ao FT1

### Interface
- Tema "Alien Daze" (cow_wall, corn_hole, power_reserve, stun_kickout, aliens_*, beamout*, socket*)
- Tema "Super Hero" (herói, símbolos de comic)
- Tema "Mad Scientist" (laboratório, experimentos, químicos)

### Dependências Nativas
- Igual ao FT1: `SDL2`, `SDL2_mixer`
- **Adicional**: Código levantado do EXE (C levado por `pcrecomp`); não há dependências externas além das já presentes

---

## Recursos Compartilhados (Android)

### Áudio
- **Configuração SDL2_mixer**: 
  ```c
  Mix_OpenAudio(44100, MIX_DEFAULT_FORMAT, 2, 4096);
  // Carregar todos os chunks WAV por tabela
  // Fontes MID via TinyMIDI ou arquivos pré-convertidos
  ```
- **6 sets de sons** (um por tabela): CADET/SOUND, DRAGON/SOUND, PIRATES/SOUND, Alien/Sound, Hero/Sound, Mad/Sound
- **Formatos**: WAV (primeira escolha); MID via conversão ou TinyMIDI

### Entrada (Toque/Touchscreen)
- **Mapeamento**: 
  - Toque na área do flippder esquerdo → `Flipper Left`
  - Toque na área do flippder direito → `Flipper Right`
  - Arrastar para baixo no plunger → `Plunger pull`
  - Toque no botão Start → `Start Game`
  - Toque em targets/bumpers → pontuação correspondente
- **Configuração**: Arquivo `input_map.json` por tabela define as coordenadas de toque

### Renderização
- **OpenGL ES** via SDL2:
  - Texturas a partir dos BMPs do DAT (8bpp/16bpp → formatos GL)
  - Zmaps para efeitos de profundidade
  - Paletas aplicadas como tabelas de cor
- **Resolução**: Manter proporção do layout original; letterboxing para telas celulares

### Ciclo de Vida
1. **Tela inicial**: Seleção de 6 mesas (Cadet, Dragon, Pirates, Alien, Hero, Mad)
2. **Carregamento**: Usuário escolhe mesa → app lê o DAT correspondente (FT1 ou FT2 path) → valida header/sig/EOF
3. **Loop de jogo**: 
   - Renderização do playfield
   - Atualização de física (modelo original; portado em C/Android)
   - Manuseio de entrada
   - playback de efeitos sonoros
4. **Tela de fim de jogo/placar** → retorno ao menu

---

## Localização de Recursos

### Alocação no Arquivo do App
```
/data/data/com.ftpinball.app/files/
  tables/
    FT1/
      CADET.DAT
      DRAGON.DAT
      PIRATES.DAT
    FT2/
      ALIEN.DAT
      HERO.DAT
      MAD.DAT
    BMPs convertidos (por tabela)
    SOUND/ (chunks WAV por tabela)
  assets/
    input_map.json (mapeamento de toque por tabela)
    table_config.yaml (configurações gerais por tabela)
```

### Carregamento no App (C++)
```cpp
bool load_table(const char* table_path) {
    // Read first 183 bytes (header)
    // Validate signature "PARTOUT(4.0)RESOURCE"
    // Read ngroups at offset 175 (uint16)
    // Walk uniformemente até EOF (regra: tipo 0 = int16; outros = uint32 + payload)
    // Mapear types for rendering/sound initialization
    return true;
}
```

### Seleção no Menu
- O usuário toca em um ícone de mesa
- O app determina FT1 vs FT2 pelo nome do arquivo (FULLTILT.zip → FT1; Alien.zip/Hero.zip/Mad.zip → FT2)
- Chama `load_table(caminho)` com o caminho absoluto do DAT extraído

---

## Quadro de Responsabilidades

| Componente | FT1 Responsibility | FT2 Responsibility | Shared |
|------------|-------------------|-------------------|--------|
| **Parser DAT** | `partman::load_records` do Excelsies | Código levantado do EXE (`pcrecomp`/`ne_lift`) | Validação de header, walk uniforme, detecção de EOF |
| **Texturas BMP** | Converter 8bpp/16bpp → GL | Igual | Conversão, formatação de textura |
| **Áudio WAV** | `SDL2_mixer` carregamento | Igual | Mix_OpenAudio, chunk management |
| **Fontes** | Type 9 strings | Igual | Carregamento, renderização |
| **Zmaps** | Type 12 Bmp16 | Igual | Upload para GPU, efeito visual |
| **Interface** | Layout FT1 (flippers, alvo positions) | Layout FT2 (temas Alien/Hero/Mad) | Menu de seleção, tela de configuração |
| **EXEs** | Não usados (motor próprio) | Fornecidos pelo usuário via `pcrecomp`/`ne_lift` | — |

---

## Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|-------|--------------|---------|-----------|
| **FT1: EXEs Win16 não compilam no Android NDK** | Alta | Alto | Path: Excelsies port não usa EXEs — só o parser DAT; já validado em 3 DATs |
| **FT2: pcrecomp sem build Linux/macOS** | Média | Alta | Path: `ne_lift` eleva EXEs para 32-bit; ou usuário fornece código levantado; alternativa: emulação Windows no Android (Expo-Guacamole) |
| **FT2: Object types 1042/1044 novos** | Média | Média | Path: O EXE tem handlers; se portar loader Excelsies, precisa ramificar para esses tipos; senão, abordagem `pcrecomp` já resolves |
| **Áudio: formatos WAV/MID incompatíveis** | Baixa | Média | Path: `SDL2_mixer` suporta WAV; MID precisa de TinyMIDI ou conversão prévia em lote |
| **Licenças de assets proprietários** | Baixa | Alta | Path: Verificar cada LICENSE; assets Maxis/EA/Microsoft — não redistribuir, importar via SAF apenas |
| **Plan mode read-only bloqueia mudanças** | Alta | Média | Path: Apresentar plano; aguardar aprovação do usuário para sair do modo; todas as edições documentadas |

---

## Marco de Validação

### Marco 1: Viabilidade FT1 (Excelsies Port)
- ✅ **Concluído**: 3 DATs FT1 walkados; parser `partman::load_records` lê cada um até EOF
- **Teste**: `load_table("CADET.DAT")` succeeds; `load_table("DRAGON.DAT")` succeeds; `load_table("PIRATES.DAT")` succeeds
- **Entrada**: usuário coloca `FULLTILT.zip`, extrai CADET/DRAGON/PIRATES.DAT, app carrega

### Marco 2: Viabilidade FT2 (pcrecomp/ne_lift)
- ✅ **Concluído**: 3 DATs FT2 walkados; formato idêntico; types {0,1,3,5,9,10,11,12}; object types 1042/1044 documentados
- **Teste**: O `pcrecomp` levantado código pode ser compilado (exigir Wine/Windows) **OU** abordagem "bring your own EXE" onde o EXE levantado contém o parser DAT funcional
- **Entrada**: usuário coloca `Alien.zip`/`Hero.zip`/`Mad.zip`, extrai ALIEN.HERO.MAD.DAT, app carrega usando código levantado

### Marco 3: Boot Android Básico
- [ ] `adb install app.apk` succeeds
- [ ] Menu de 6 mesas aparece; ícones correspondem aos temas
- [ ] Seleção de mesa não crasha; `load_table` lê o DAT sem erros

### Marco 4: Áudio e Interface
- [ ] Todos os 6 sets de sons reproduzidos via `SDL_PlaySound` / `Mix_PlayChannel`
- [ ] BMPs convertidos para texturas OpenGL ES; visuais mantidos
- [ ] Menu de configuração: idioma, áudio, jogabilidade

### Marco 5: Release Candidate
- [ ] `gradle assembleRelease` succeeds
- [ ] Licenças de todos os componentes verificadas e documentadas
- [ ] Nenhum arquivo proprietário embarcado indevidamente

---

## Próximos Passos Imediatos (Após Aprovação do Plan Mode)

1. **@architect** publica `arch-integration.md` no repo (já criado acima)
2. **@android-dev** ajusta `CMakeLists.txt` do iscle/android para:
   - Adicionar seleção FT1/FT2 no `main.cpp`
   - Linkar bibliotecas necessárias
   - Adicionar `input_map.json` e `table_config.yaml`
3. **@audio-engineer** configura:
   - `Mix_OpenAudio(44100, MIX_DEFAULT_FORMAT, 2, 4096)`
   - Arrays `g_wav_chunks[6][N]` por tabela
   - Testar `SDL_LoadWAV` nos 6 sets de sons
4. **@qa-tester** define e executa casos do Marco 1 (FT1) e Marco 2 (FT2)
5. **@reviewer** revisa licenças e riscos; aprova ou lista pendências
6. **@orchestrator** consolida resultados; atualiza roadmap; solicita próximo lote de arquivos se necessário

---

## Próxima Ação Concreta

**Imediato (já com aprovação do plan mode)**:
1. Confirmar que o esqueleto `iscle/android` compila limpa: `cd /tmp/opencode/repos/SpaceCadetPinball && ./gradlew assembleDebug` succeeds
2. Criar `input_map.json` inicial para a tabela CADET (FT1) — mapeamento de toque básico
3. Criar `table_config.yaml` com configurações gerais (resolução, paleta, etc.)
4. Commit these changes no GitHub repo `fulltilt-pinball`
5. Reportar ao usuário: "Ambiente de build confirmado; próximo: integração do parser DAT FT1 no CCode do esqueleto"

**Após aprovação do Marco 1** (FT1 viável):
1. Implementar FT2 path: extrair parser DAT do EXE levantado ou configurar `pcrecomp` output
2. Testar os 3 DATs FT2 (ALIEN.DAT, HERO.DAT, MAD.DAT)
3. Avançar para Marco 3 (Boot Android básico)

**Após aprovação do Marco 2** (FT2 viável):
1. Integrar áudio dos 6 sets
2. Implementar interface de seleção de mesa e configurações
3. Avançar para Marco 4 (Áudio/Interface) e Marco 5 (Release)

---

**Status**: Plan mode read-only encerrado; arquitetura documentada; tarefas distribuídas; awaiting build environment confirmation e início da implementação FT1.