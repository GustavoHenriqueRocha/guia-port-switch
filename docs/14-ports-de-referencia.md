# Ports de referência

Antes de começar um port, ou quando um gargalo aparece, vale olhar o que outros ports de Switch já fizeram. Este capítulo é o catálogo dos que foram lidos para este guia: o que cada um é, o que dá para reaproveitar e o que não vale copiar.

Como ler cada técnica:

- **medido aqui**: medido no console neste port;
- **número da fonte**: o número é do próprio port, não foi refeito aqui;
- **sem número**: a fonte não traz medida.

Além disso, cada técnica diz se **roda neste port** e se o ganho dela foi **medido isolado**. Uma técnica pode estar em uso sem número próprio, porque entrou junto com outras mudanças.

Ganho de outro jogo não se transfere: serve para escolher o que testar primeiro, não para prometer resultado. A última passada no catálogo foi em 03/12/2026.

## Recompilação de jogos de 3DS (o mesmo runtime deste guia)

### TriAevum (coccofresco)

[coccofresco/TriAevum](https://github.com/coccofresco/TriAevum). É a recompilação estática do Ocarina of Time 3D e do Majora's Mask 3D para PC (Vulkan/NRI), base de todos os ports abaixo.

- **Aproveitável:** o lado do renderer das correções de jogo. Superfícies produzidas pela GPU e lidas como textura (bloom em ping-pong); UI estendida para 16:9 com o clip Y comprimido; catálogo de warp por área para o tour automático.
- **Não copiar:** a free list do heap no host. Entrou num commit e foi revertida pelos próprios autores.

### ctr-recomp (Producdevity), lido em 04/12/2026

[Producdevity/ctr-recomp](https://github.com/Producdevity/ctr-recomp) (2bc3c958, GPL-3.0). Recompilação AOT de 3DS
para o Azahar, testada no MK7. A fonte diz que fica empatada com o dynarmic.

- **Aproveitável (só a ideia, pela licença):** uma checagem de página só para os acessos com a mesma base no bloco
  (`runtime/ctr_ops.h`); registradores em variáveis locais com flush só dos sujos; caminho lento com
  `preserve_most`, que só existe no Clang. Número da fonte: módulo 101,6 → 74,2 MB; com PGO, 4,8% menos CPU no
  módulo. Num port com fastmem a checagem agrupada perde quase todo o sentido.

### MM3D-PC (Volpe34)

[Volpe34/MM3D-PC](https://github.com/Volpe34/MM3D-PC). Majora's Mask 3D no mesmo runtime, só para PC.

- **Ideia de pacing:** o passo do guest numa thread própria, com snapshot copy-on-write por página para o host. Sobrepõe o trabalho do host, mas não reduz o tempo do guest. Sem número.
- **IDs de diagnóstico só com flag:** o caminho de cada draw deixa de montar identidades que ninguém lê. Sem número.
- **Não copiar no Switch:** o VFP com float do host (só x86) e os caches de pipeline Vulkan.

### Ocarina-ReTuned (OTPR26)

[OTPR26/Ocarina-ReTuned](https://github.com/OTPR26/Ocarina-ReTuned). Fork do OoT3D com backend deko3d, validado só em emulador.

- **Aproveitável:** o hash do conteúdo da textura, em vez de reenviar a textura a cada uso (184 → 33 ms, número da fonte, em emulador). Este port já tinha a técnica.
- **Não copiar:** `dkFenceWait` a cada submit, que é pior que um anel de fences, e a compilação de GLSL no console. Pré-compile os shaders (capítulo 6).

### TriAevum-Switch, fork do John (JohnUzoka)

[JohnUzoka/TriAevum-Switch](https://github.com/JohnUzoka/TriAevum-Switch). OoT3D no Switch, derivado deste port.

- **Janela fastmem:** reserva plana do espaço do guest. Os acessos inline leem uma tabela de flags por página e vão direto à janela, sem percorrer a tabela de páginas. Estimativa da fonte: 7–10 %, "2–3 ms de 25–30 ms" por passo. Roda neste port; ganho isolado não medido.
- **Caminhos rápidos da thread do jogo:** despacho da lista PICA por tabela; snapshots de vértice e de textura com caminho de acerto; captura só do que mudou; LRU em O(1) no cache de geometria. Roda neste port, medido aqui: desligar essas chaves piorou o pico do guest numa área pesada de 14,9 para 19,4 ms.
- **Uma amostra por linha apresentada** (`config/deko3d_line_samples`, 0604d730): o alvo da tela de cima fica com metade
  da largura (720x1280 em vez de 1440x1280 a 3x) e a transferência não tira mais a média do par de colunas. É a maior
  diferença de GPU entre o OoT3D (ligado) e o MM3D (sem, 1536x1280): 2,1x pixels. Lição de 08/12: ao comparar dois
  títulos, compare o tamanho do alvo e os arquivos de `config/`, não só a escala.
- **Read-back com fence:** a cópia de textura que o jogo lê de volta vira fence + leitura adiada, no lugar da espera síncrona. Número da fonte, só nas cenas que leem de volta: 38,5 ms por cópia e 15 fps.
- **Novos em 30/11/2026 (english 54ef853c, lido em 04/12):**
  - **Arena de textura** (e5ae18ae): imagens de até 4 MiB em blocos `GpuCached|Image` de 16 MiB, no lugar de um `dkMemBlockCreate` por textura. Número da fonte: ~0,9 ms por criação, 54 blocos = 46 ms numa entrada de área.
  - **Pré-decodificação que esquece o despejado** (e5ae18ae, 7e0d1c56): textura despejada e desenhada de novo volta a ser decodificada antes, fora da render thread. Número da fonte: ~6 ms por textura.
  - **Save fora da thread do guest** (e054eb71). Número da fonte: quadros de 73–106 ms quando o jogo salvava.
  - **Diagnóstico de travadas** (f548fec1): linha `host stall` acima de 20 ms e amostra de PC/LR em `logs/stalls.txt` quando a thread fica 150 ms parada.
- **Não copiar:** o modo de desempenho por clkrst. Mexer no clock dentro do app briga com o sys-clk.

### mm3d-dekui, mm3dr e mm3d-practice-tools

[tgacquin/mm3d-dekui](https://github.com/tgacquin/mm3d-dekui), [Z3DR/mm3dr](https://github.com/Z3DR/mm3dr) e [PhlexPlexico/mm3d-practice-tools](https://github.com/PhlexPlexico/mm3d-practice-tools) são mods do Majora's Mask 3D, não ports.

- **Aproveitável:** a interface em 16:9 do dekui. Os headers do mm3dr dão os offsets das estruturas do jogo, e o warp do practice tools serviu de base para o tour automático por área (capítulo 8).
- **Desempenho:** nada. Nenhum dos três corta trabalho do jogo.
- **Interpolação a 60 (dekui):** 25 casos de partícula com vértices da CPU tratados um a um (gelo, água, respingo, fogo…). No MM3D-Switch a mesma classe de defeito (névoa em retângulos, UV de atlas interpolado) saiu com uma regra genérica: shader sem coordenadas de textura conhecidas segura os vértices do quadro atual no intermediário (08/12/2026; TriAevum `docs/GUIA_PORT_3DS_SWITCH.md` §4.5).

### majora-nx (azselim), lido em 07/12/2026

[azselim/majora-nx](https://github.com/azselim/majora-nx) (0.1.0, push de 30/11/2026). Majora's Mask 3D no Switch
**emulado**: é o DekUI sobre o Dekopon, port de Switch do Azahar. Não é port nativo.

- **Desempenho:** 30 fps por padrão. Cenas cheias ainda caem. Com a interpolação 60 fps por CPU, os shaders de
  hardware desligam e o jogo cai a ~8 fps. Número da fonte, no KNOWN_ISSUES.
- **Aproveitável:** nada além do DekUI, que já está acima.

## Ports de Switch de outros jogos

### nfsmw-nx (StevensND)

[StevensND/nfsmw-nx](https://github.com/StevensND/nfsmw-nx). Need for Speed: Most Wanted (decomp) no Switch.

- **Flags de PGO:** `-fprofile-correction`, que aceita contadores inconsistentes de várias threads, e `-fno-profile-values`, que evita o perfil de chamada indireta. Esse perfil lê o `tpidr_el0`, que no Horizon é 0. Sem número da fonte. Neste port (MM3D, 25/11) entraram num pacote com o VFP nativo e a pilha enxuta que piorou o tempo do jogo em 61 % (29,2 → 22,5 fps); medido no pacote, não isolado, e por isso saíram do build até um teste só delas.
- **LTO do GCC + ordem de funções** (`--section-ordering-file`): favorece o I-cache do A57. O link com LTO de uma base grande pede `-flto=2` mesmo com 16 GB.
- **Não copiar:** `nwindowSetSwapInterval(0)` e afinidade com máscara exclusiva, que a própria fonte mediu pior.

### Dusk by aleks (Twilight Princess)

[Alexgg1014/The-Legend-of-Zelda-Twilight-Princess-Alek-s-Ultimate-NX-Edition](https://github.com/Alexgg1014/The-Legend-of-Zelda-Twilight-Princess-Alek-s-Ultimate-NX-Edition) (CC0). Port de Switch do Dusklight (decomp do Twilight Princess), com deko3d via Aurora e shaders DKSH offline. O [HayatoG/dusklight](https://github.com/HayatoG/dusklight) é creditado só pela camada NVK original.

- **Nada deste port foi testado aqui ainda.**
- **malloc direto:** o newlib do devkitPro manda todo malloc acima de 31 B para `memalign(32)`, com até 2 frees extras sob o lock global. A técnica embrulha `malloc` e chama `_malloc_r` direto. Número da fonte só no conjunto de mudanças: +2 a +9 fps.
- **Swap interval 2 em 30 fps puro:** cadência de 2 vblanks constante, no lugar de pares 1v/3v.
- **Wake "quieto":** só sinalizar se o outro lado anunciou que vai dormir, porque no libnx todo notify vira `svcSignalProcessWideKey`. Sem número.
- **Amostrador de PC de ~1 ms** (`svcSetThreadActivity` + `svcGetThreadContext3`): mostrou que a thread principal deles passava ≈ 50 % do tempo esperando. Confira a espera antes de otimizar a CPU.
- **PGO:** as mesmas duas flags do nfsmw-nx.
- **Lição de PGO (v1.1.4–v1.1.6, e3a88dbe, lida em 04/12):** o PGO dobra ou inlina funções que são alvo de hook de mod; elas passaram a levar `DUSK_NOINLINE`.
- **Não copiar:** o "GPU Boost" (`apmSetPerformanceConfiguration`). A própria fonte diz que ele põe a CPU em 1020 MHz.

### SwitchWaker e SwitchWakerHD (centollOS)

[centollOS/SwitchWaker](https://github.com/centollOS/SwitchWaker) e [centollOS/SwitchWakerHD](https://github.com/centollOS/SwitchWakerHD). Já citados no capítulo 6 pelos patches de cache de shaders.

- **Quarto núcleo pelo forwarder** (NPDM com `highest_cpu_id=3`, máscara 0xF): tira a render thread ou o áudio dos núcleos 1–2. Exige forwarder ou NSP.
- **Swap interval 2 em 30 fps:** o mesmo do Dusk.
- **Staging com cache de CPU** (`DkMemBlockFlags_CpuCached` + flush): teste sintético 160,6 ms → 2,47 + 0,52 ms; no jogo real, nada (32,36 contra 32,47 ms), números da fonte. Só vale se o perfil mostrar escrita em memória sem cache.

### DS2_switch e ds2scholar-nx (Dark Souls II)

[XDASCATX/DS2_switch](https://github.com/XDASCATX/DS2_switch) e [KostinKD/ds2scholar-nx](https://github.com/KostinKD/ds2scholar-nx). Dark Souls II no Switch sobre Vulkan/NVK. O DS2_switch é o exemplo do capítulo 4 sobre quando trocar a API.

- **Aproveitável:** o quarto núcleo pelo forwarder, a mesma técnica do SwitchWakerHD.
- **Não copiar:** `appletSetCpuBoostMode` e o pipeline cache do Vulkan, que não se aplica ao deko3d.

### Ports de Xbox 360 com o reNut no deko3d (lidos em 26/11/2026)

Dezenas de ports de outubro e novembro de 2026 sobre o [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk). A
maioria usa o reNut, renderer em nível de Direct3D do masterspike52, no deko3d. Os de partida são
[ChanseyIsTheBest/renut-nx](https://github.com/ChanseyIsTheBest/renut-nx) (bfa19fd9) e
[ChanseyIsTheBest/sa2-nx](https://github.com/ChanseyIsTheBest/sa2-nx) (56ecc20d). O estudo de caso é
[Thorhax/Thorhax-deko3d-reference](https://github.com/Thorhax/Thorhax-deko3d-reference) (b7e298f9): USF4 a 60 fps a 720p.

- **Aproveitável:**
  - **O quarto núcleo pelo forwarder do Sphaira, sem NSP.** A NRO calcula o program id do forwarder a partir do
    caminho e grava o `main.npdm` em `atmosphere/contents/<id>/exefs`. O áudio e as compilações de shader vão para o
    núcleo 3, como no NetherSX2_nx. Custam ~0,4 núcleo, segundo o renut-nx `docs/four-core-mode.md`. O próprio
    Sphaira cria forwarder de 4 núcleos desde 204fddee (13/08/2026), sem NPDM escrito pelo jogo. Só vale se os
    núcleos 0–2 estiverem cheios: no MM3D só a thread do jogo lota (núcleo 0), e o 1 e o 2 sobram.
  - **Loops de espera do guest que cedem ou dormem.** Threads de mesma prioridade travam umas às outras no Horizon.
    No USF4, a luta foi de 10–12 fps para 60.
  - **Hash escalonado de textura linear estável.** A render thread caiu de 6,4 para 2,8 ms.
  - **Entrada tardia pela folga do limitador.** O atraso caiu de 34 para 31 ms.
  - **Instalador no navegador.** Gera os shaders a partir do jogo do jogador.
  - **Mgrr-nx** ([Spawnn-7/Mgrr-nx](https://github.com/Spawnn-7/Mgrr-nx), 72374152, lido em 04/12): o FPCR só é
    escrito quando o valor muda (`sdk/include/rex/ppc/context.h:188-190`); `-mearly-ra=none` e `-fipa-pta` no código
    recompilado (`app/CMakeLists.txt:254,265`). Sem número.
  - **Gears-NX** (StevensND/Gears-NX, 28/11): LTO, PGO e as funções mais quentes reescritas em código nativo. Não lido a fundo.
- **Não copiar:**
  - o reNut em si num jogo que não é de Direct3D;
  - o código GPL-3.0 num projeto de outra licença: leve a ideia, com crédito.

### mesa-switch (danfromtico)

[danfromtico/mesa-switch](https://github.com/danfromtico/mesa-switch). Mesa com NVK para o Switch. É referência para quem fica no Vulkan; para um port em deko3d não traz técnica de desempenho. Lição (7b1eb231): o período do timestamp da GPU do TX1 é 625/384 ns por tique.

## Recompilação de jogos de Switch para outras plataformas

### Peanuts Native (igawa6), lido em 03/12/2026

[igawa6/peanuts-native](https://github.com/igawa6/peanuts-native) (663e598b). Roda jogos de Switch 1 no Android
(foco no AYN Thor, de duas telas). Na segunda tela mostra um "companion" que lê o estado do jogo ao vivo: mapa,
grupo e itens. São 153 jogos na 0.1.11, com 2 mil estrelas e 231 forks em três semanas. A linhagem é
[nxnative](https://github.com/seedds/nxnative) (Mac/iOS) → Banana Native (moceure, Switch 2, git.eden-emu.dev)
→ Peanuts, que se separou do Banana em 02/12.

O modelo é o do Wine, não o de um emulador. O código ARM64 do jogo roda direto na CPU do celular e só é reescrito
onde o host exige (`dm/tools/patch_nso.py`). O host responde às SVCs do Horizon e aos serviços do SDK (`nn::`). O
NVN vira Vulkan (`dm/gfx/vk_android`), e os shaders são traduzidos para SPIR-V antes do jogo rodar.

- **Aproveitável (todas as técnicas sem número):**
  - **Endereço por build ID e cortes casados por função.** Todo endereço fixo fica preso ao build ID do NSO.
    Numa atualização, `nso_fnmap.py` carrega os endereços por assinatura de função, e eles são conferidos na
    desmontagem. Nunca roda endereço fixo num build onde ele não foi achado. Serve para as versões 1.0.x do OoT3D.
  - **"Smoother next start".** Grava os pipelines que as partidas usaram e cria esses primeiro, antes do jogo abrir
    (`vka_pso.c`). É a mesma ideia do nosso pack de shaders montado a partir dos logs.
  - **Áudio no ritmo do jogo.** O mixer avança pelos quadros que o jogo de fato entregou
    (`dm/peanuts/peanuts_audiosync.c`), sem relógio fixo.
  - **Overlay com gráfico de frame time, 1% low e temperatura.** É a métrica que este guia já usa.
  - **Índice de sintomas.** `docs/agents/symptoms.md` leva da linha do log à entrada de `docs/reference`
    (sintoma, causa, correção e jogos onde apareceu).
- **Não copiar:**
  - o caminho NVN → Vulkan num port que já roda no deko3d;
  - o código sem conferir a licença. O LICENSE é MIT (seedds, do nxnative), mas o README do Peanuts diz
    GPL-3.0-or-later.

### Longshot 4.0 (Team MagicBean, OoT do Switch 2 no PC), lido em 10/12/2026

Recompilação estática do remake de Ocarina of Time do Switch 2 para Windows e Linux x86-64 (GPL-3.0-or-later). É a
continuação do Hookshot, e o repositório oficial fica no Forgejo da MagicBean, com espelhos no GitHub
([Recomper/Longshot](https://github.com/Recomper/Longshot)). Segundo a
[notícia da 4.0](https://scenegaming.com/en/news/longshot-4-0-reescribe-en-rust-el-zelda-de-switch-2-para-pc)
(06/12), o launcher, o builder e o "lado do jogo" foram reescritos em Rust.

- **Números da notícia, comparação do próprio projeto:**
  - build do zero 3,5x mais rápido; rebuild depois de mudança pequena em 5–10 s;
  - saída do build de 26 GB para 1,6 GB, porque o jogo lê os dados direto do arquivo original;
  - RTX 3090 a 1080p: de 108 para 127 fps (3.2.0 contra nightly 4.0); Steam Deck: de 32 para 37 fps;
  - até 2,7 GB a menos de VRAM.
- **O que não está escrito:**
  - o motivo da reescrita, quanto tempo ela levou e o que ficou em C/C++;
  - o `docs/development.md` do espelho (talvez anterior à 4.0) descreve outra coisa: código do jogo levantado
    para C, runtime Horizon em C, Vulkan em C++, lifter em Python e builder em .NET 8;
  - nenhum alvo de console ou homebrew;
  - ninguém mostrou que o ganho veio da linguagem: o de disco vem de ler o arquivo original.
- **De onde veio o fps (lido em 10/12 no [anúncio](https://longshot.magicbean.dev/news/longshot-4-0-0/) e nas
  [notas da v4.0.0](https://git.magicbean.dev/MagicBeanDev/Longshot/releases/tag/v4.0.0)):**
  - nenhuma fonte liga o 108 → 127 (1% low 81 → 105), o 32 → 37 ou os 2,7 GB ao Rust; a base é a 3.2.0 contra um
    nightly da 4.0, sem limite de fps, mediana das rodadas;
  - o anúncio só diz que o Rust "runs better" e que o lado do jogo "uses less memory", sem número;
  - as notas listam mudanças de renderer. Ao pé da letra: vídeo decodificado num worker (#2913), SPIR-V
    compactado (#2778) e 2772 pipelines a mais preparados antes do título;
  - números sem texto literal conferido (a página longa foi resumida): depth/stencil com fast Z-clear de +3,8 a
    6,2% de fps, upscaler mais leve de +4,5 a 6,3%, targets SDR de 32 bits de +2,0 a 2,5%, oclusão por
    software (AVX2), thread de render fixa num núcleo; na VRAM, imagens do FSR alocadas uma vez, eviction
    SIEVE e pools por tamanho.
- **Aproveitável:** ler os dados direto do dump, sem pasta extraída; medir o rebuild incremental como meta de
  número (o MM3D relinkou em 32 s em 09/12).
- **Não copiar:** a reescrita em si. No Switch, Rust é alvo tier 3, e o deko3d e a libnx não têm bindings
  mantidos; o ganho medido não separa linguagem de arquitetura.

## Como manter este catálogo

- Port lido entra aqui, com o commit consultado e a data. A técnica entra com o selo de número; o que não vale copiar entra com o motivo.
- Antes de um port novo, passe por esta lista e pelas [lições](13-licoes.md). Repo que não mudou desde a última passada não precisa ser relido.
