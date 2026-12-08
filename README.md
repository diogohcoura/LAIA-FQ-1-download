[🇧🇷 Português abaixo](#laia-fq-1--português)

# LAIA FQ-1

**24-band parametric equalizer · VST3 / CLAP · Windows & Mac · free**

A precision EQ that looks and feels like studio hardware, with one thing no other EQ has:
**LAIA Follow**, bands that follow the note being played.

Resonances of voices, basses and melodic instruments move with every note. A regular EQ cuts at a fixed
frequency: right for one note, wrong for the others. In LAIA FQ-1, a band in Follow mode moves to the
harmonic you choose of the note that is sounding, and travels with the melody.

## Features

- **24 bands**: Bell, Low/High Shelf, Low/High Cut (6 to 96 dB/octave), Notch, Band Pass, Tilt
- **LAIA Follow**: the band follows harmonic N of the detected note, with cents offset, glide and Fade/Hold
- **Zero Latency** and **Linear Phase** (5 latency options)
- **Per-band dynamics**, with sidechain
- **Match EQ**: makes your tone close to a reference (an audio file or another track)
- **Spectrum analyzer** with Spectrum Grab: hover a peak to see Hz, note and cents
- **Several tracks**: see other tracks' spectra behind yours and spot collisions (e.g. kick × bass)
- **Per-band channel**: stereo, L, R, Mid or Side
- **Morph A↔B**: one (automatable) knob that turns setting A into setting B gradually
- **Explain mode**: hover the graph to see what each frequency region usually sounds like
- A/B, presets, Auto Gain, MIDI Learn and a resizable interface (75 to 200 %)
- Light: about 0.3 % of one CPU core per instance with 8 bands

## Requirements

- **Windows**: Windows 10 (version 1607 or newer) or Windows 11, 64-bit
- **Mac**: macOS 10.13 (High Sierra) or newer, Apple Silicon (M1, M2, M3, M4…) or Intel; VST3 and CLAP formats
- Ableton Live 11 or 12, or any host that loads VST3 plug-ins
- CLAP version included (on Windows, in the installer; on Mac, in the ZIP), for Bitwig, Reaper and others
- On Mac, Logic Pro and GarageBand do not load VST3 (Audio Unit only)

## Download — version 1.0.0

| File | For | Size |
|---|---|---|
| **LAIA-FQ-1-Setup-1.0.0.exe** | Installer: the easiest way. Installs the VST3, the CLAP (optional) and the manual. | 6.2 MB |
| **LAIA-FQ-1-1.0.0-Windows.zip** | Manual install: the plug-in folder, the PDF manual and the "How to install in Ableton" guide. | 6.0 MB |
| **LAIA-FQ-1-1.0.0-macOS.zip** | Mac: the VST3 and CLAP plug-ins (Apple Silicon and Intel), the PDF manual and the "How to install on Mac" guide. | 14.7 MB |

**[Download from the Releases page](https://github.com/diogohcoura/LAIA-FQ-1-download/releases/latest)** (the PDF manuals are there too).

## How to install

**With the installer**
1. Close Ableton Live.
2. Open `LAIA-FQ-1-Setup-1.0.0.exe` and follow the steps. Windows asks for permission: click **Yes**.
3. If the blue "Windows protected your PC" screen appears, click **More info → Run anyway**.
   It shows because the installer is not digitally signed yet; the file is safe.

**In Ableton Live**
1. Go to **Options → Settings… → Plug-Ins** (in Live 11: Options → Preferences…).
2. Turn on **Use VST3 Plug-In System Folders** and click **Rescan**.
3. The plug-in appears under **Plug-Ins → VST3 → LAIA → LAIA FQ-1**.

Prefer the ZIP? Follow the "HOW TO INSTALL IN ABLETON.txt" file inside it.

**On Mac**
1. Quit Ableton Live and open `LAIA-FQ-1-1.0.0-macOS.zip`.
2. Copy `LAIA FQ-1.vst3` to `~/Library/Audio/Plug-Ins/VST3` (in Finder: Go → Go to Folder…). For Reaper or Bitwig, also copy `LAIA FQ-1.clap` to `~/Library/Audio/Plug-Ins/CLAP`.
3. The plug-in is not signed by Apple yet, so macOS blocks it. To unblock it, open Terminal and paste:
   `xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"LAIA FQ-1.vst3"`
   (for the CLAP, the same line ending in `CLAP/"LAIA FQ-1.clap"`)
4. In Live: **Live → Settings… → Plug-Ins**, turn on **Use VST3 Plug-In System Folders** and click **Rescan**.

The full steps are in the "HOW TO INSTALL ON MAC.txt" file inside the ZIP.

## Privacy

LAIA FQ-1 **does not collect, store or send any personal or usage data**. The plug-in never connects to the internet:
no tracking, no ads, no online checks. It only writes the presets you save
(in `Documents\LAIA\Presets`; on Mac, `Documents/LAIA/Presets`) and its settings inside your own projects.

## Verify the download (optional)

To check that the file you downloaded is exactly the original, open PowerShell in the file's folder and type:

```
Get-FileHash .\LAIA-FQ-1-Setup-1.0.0.exe -Algorithm SHA256
```

On Mac, open Terminal in the file's folder and type `shasum -a 256 LAIA-FQ-1-1.0.0-macOS.zip`.

The code shown must match:

| File | SHA-256 |
|---|---|
| LAIA-FQ-1-Setup-1.0.0.exe | `a7cfcb9b94759984f9b54dc48bcada5328420550a4063ec743d884f6f994512a` |
| LAIA-FQ-1-1.0.0-Windows.zip | `4f5ee33979ccc7203ad1669886de8e42a4f31ea597ce0e77e51da6aae88d0e65` |
| LAIA-FQ-1-1.0.0-macOS.zip | `701e2d3465bd6d2774826800e876f56bbe91e6b0f8bba1ce9e9a934f32ace934` |

## Licence and credits

LAIA FQ-1 is free for personal and commercial use (in your music and productions).
Reselling the plug-in or redistributing modified copies is not allowed.
Made with JUCE. Chakra Petch, JetBrains Mono and Big Shoulders Display fonts (SIL Open Font License).
CLAP format: clap-juce-extensions (MIT). Full licence texts come with the download.

VST is a registered trademark of Steinberg Media Technologies GmbH. Ableton and Live are trademarks of Ableton AG. Mac and macOS are trademarks of Apple Inc.
LAIA FQ-1 is not affiliated with these companies.

## Contact

Questions or problems: [contato@laiaaudiolab.com](mailto:contato@laiaaudiolab.com)

---

# LAIA FQ-1 — Português

**Equalizador paramétrico de 24 bandas · VST3 / CLAP · Windows e Mac · grátis**

Um EQ de precisão com cara de equipamento de estúdio, e com um recurso que nenhum outro tem:
**LAIA Follow**, bandas que seguem a nota que está tocando.

Ressonâncias de voz, baixo e instrumentos melódicos mudam de lugar a cada nota. Um EQ comum corta numa
frequência fixa: acerta uma nota e erra as outras. No LAIA FQ-1, uma banda em modo Follow vai para o
harmônico que você escolher da nota que está soando, e anda junto com a melodia.

## Recursos

- **24 bandas**: Bell, Low/High Shelf, Low/High Cut (6 a 96 dB/oitava), Notch, Band Pass, Tilt
- **LAIA Follow**: a banda segue o harmônico N da nota detectada, com ajuste em cents, glide e Fade/Hold
- **Zero Latency** e **Linear Phase** (5 opções de latência)
- **Dinâmica por banda**, com sidechain
- **Match EQ**: deixa o timbre parecido com o de uma referência (arquivo de áudio ou outra faixa)
- **Analisador de espectro** com Spectrum Grab: passe o mouse num pico e veja Hz, nota e cents
- **Várias faixas**: veja o espectro de outras faixas por trás do seu e encontre colisões (ex.: bumbo × baixo)
- **Canal por banda**: estéreo, L, R, Mid ou Side
- **Morph A↔B**: um knob (automatizável) que transforma o ajuste A no B aos poucos
- **Modo Explica**: passe o mouse no gráfico e veja o que cada região de frequência costuma soar
- A/B, presets, Auto Gain, MIDI Learn e interface redimensionável (75 a 200 %)
- Leve: cerca de 0,3 % de um núcleo de CPU por instância com 8 bandas

## Requisitos

- **Windows**: Windows 10 (versão 1607 ou mais nova) ou Windows 11, 64 bits
- **Mac**: macOS 10.13 (High Sierra) ou mais novo, Apple Silicon (M1, M2, M3, M4…) ou Intel; formatos VST3 e CLAP
- Ableton Live 11 ou 12, ou qualquer programa que carregue plugins VST3
- Versão CLAP incluída (no Windows, no instalador; no Mac, no ZIP), para Bitwig, Reaper e outros
- No Mac, Logic Pro e GarageBand não carregam VST3 (só Audio Unit)
- Interface do plugin em inglês (manual em português e em inglês)

## Download — versão 1.0.0

| Arquivo | Para quem | Tamanho |
|---|---|---|
| **LAIA-FQ-1-Setup-1.0.0.exe** | Instalador: o jeito mais fácil. Instala o VST3, o CLAP (opcional) e o manual. | 6,2 MB |
| **LAIA-FQ-1-1.0.0-Windows.zip** | Instalação manual: a pasta do plugin, o manual em PDF e o guia "Como instalar no Ableton". | 6,0 MB |
| **LAIA-FQ-1-1.0.0-macOS.zip** | Mac: o plugin VST3 e o CLAP (Apple Silicon e Intel), o manual em PDF e o guia "Como instalar no Mac". | 14,7 MB |

**[Baixar na página de Releases](https://github.com/diogohcoura/LAIA-FQ-1-download/releases/latest)** (os manuais em PDF também estão lá).

## Como instalar

**Com o instalador**
1. Feche o Ableton Live.
2. Abra o `LAIA-FQ-1-Setup-1.0.0.exe` e siga as telas. O Windows vai pedir permissão: clique em **Sim**.
3. Se aparecer a tela azul "O Windows protegeu o computador", clique em **Mais informações → Executar assim mesmo**.
   Ela aparece porque o instalador ainda não tem assinatura digital; o arquivo é seguro.

**No Ableton Live**
1. Vá em **Options → Settings… → Plug-Ins** (no Live 11: Options → Preferences…).
2. Ligue **Use VST3 Plug-In System Folders** e clique em **Rescan**.
3. O plugin aparece em **Plug-Ins → VST3 → LAIA → LAIA FQ-1**.

Preferiu o ZIP? Siga o arquivo "COMO INSTALAR NO ABLETON.txt" que vem dentro dele.

**No Mac**
1. Feche o Ableton Live e abra o `LAIA-FQ-1-1.0.0-macOS.zip`.
2. Copie `LAIA FQ-1.vst3` para a pasta `~/Library/Audio/Plug-Ins/VST3` (no Finder: Ir → Ir para a Pasta…). Para Reaper ou Bitwig, copie também `LAIA FQ-1.clap` para `~/Library/Audio/Plug-Ins/CLAP`.
3. O plugin ainda não tem assinatura da Apple, então o macOS o bloqueia. Para liberar, abra o Terminal e cole:
   `xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"LAIA FQ-1.vst3"`
   (para o CLAP, a mesma linha com `CLAP/"LAIA FQ-1.clap"` no final)
4. No Live: **Live → Settings… → Plug-Ins**, ligue **Use VST3 Plug-In System Folders** e clique em **Rescan**.

O passo a passo completo está no arquivo "COMO INSTALAR NO MAC.txt", dentro do ZIP.

## Privacidade

O LAIA FQ-1 **não coleta, não guarda e não envia nenhum dado pessoal ou de uso**. O plugin não se conecta à internet:
não tem rastreamento, propaganda nem verificação online. Ele só grava os presets que você salva
(na pasta `Documentos\LAIA\Presets`; no Mac, `Documentos/LAIA/Presets`) e os ajustes dentro dos seus próprios projetos.

## Verificar o download (opcional)

Para conferir que o arquivo baixado é exatamente o original, abra o PowerShell na pasta do arquivo e digite:

```
Get-FileHash .\LAIA-FQ-1-Setup-1.0.0.exe -Algorithm SHA256
```

No Mac, abra o Terminal na pasta do arquivo e digite `shasum -a 256 LAIA-FQ-1-1.0.0-macOS.zip`.

O código mostrado deve ser igual a este:

| Arquivo | SHA-256 |
|---|---|
| LAIA-FQ-1-Setup-1.0.0.exe | `a7cfcb9b94759984f9b54dc48bcada5328420550a4063ec743d884f6f994512a` |
| LAIA-FQ-1-1.0.0-Windows.zip | `4f5ee33979ccc7203ad1669886de8e42a4f31ea597ce0e77e51da6aae88d0e65` |
| LAIA-FQ-1-1.0.0-macOS.zip | `701e2d3465bd6d2774826800e876f56bbe91e6b0f8bba1ce9e9a934f32ace934` |

## Licença e créditos

O LAIA FQ-1 é gratuito para uso pessoal e comercial (nas suas músicas e produções).
Não é permitido revender o plugin nem redistribuí-lo modificado.
Feito com JUCE. Fontes Chakra Petch, JetBrains Mono e Big Shoulders Display (SIL Open Font License).
Formato CLAP: clap-juce-extensions (MIT). As licenças completas acompanham o download.

VST é marca registrada da Steinberg Media Technologies GmbH. Ableton e Live são marcas da Ableton AG. Mac e macOS são marcas da Apple Inc.
O LAIA FQ-1 não é afiliado a essas empresas.

## Contato

Dúvidas ou problemas: [contato@laiaaudiolab.com](mailto:contato@laiaaudiolab.com)
