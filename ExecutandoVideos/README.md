# ExecutandoVideos – Player de Vídeo

App Android que mostra a tela de detalhes de um episódio de **Dragon Ball Z** (imagem, título, ano, avaliação e descrição) e, ao tocar no botão de play, abre o vídeo em tela cheia.

Projeto da matéria **Programação de Aplicativos Mobile I** – 2º ano do MTEC Desenvolvimento de Sistemas (Etec Uirapuru).

## Telas

| Tela | Classe | O que faz |
|---|---|---|
| Detalhes (tela inicial) | `MainActivity` | Mostra a capa com o botão de play, título, "1999 Episódio 1", avaliação de 5 estrelas (`RatingBar`) e a descrição do anime |
| Player | `PlayerActivity` | Toca o vídeo `res/raw/video.mp4` em tela cheia, na horizontal, com os controles de play/pause/avanço |

## Como o vídeo é reproduzido

```java
videoView.setMediaController(new MediaController(this));
videoView.setVideoPath("android.resource://" + getPackageName() + "/" + R.raw.video);
videoView.start();
```

- O vídeo fica dentro do app, na pasta `res/raw`.
- A `PlayerActivity` está registrada no `AndroidManifest.xml` com `android:screenOrientation="landscape"`.
- A barra de status e a barra de navegação são escondidas para o vídeo ocupar a tela inteira.

## Estrutura

```
app/src/main/
├── java/android/luiz/executandovideos/
│   ├── MainActivity.java      # tela de detalhes
│   └── PlayerActivity.java    # player em tela cheia
└── res/
    ├── layout/                # activity_main, activity_player
    ├── drawable/              # fundo.png (capa) e play.png (botão)
    └── raw/video.mp4          # vídeo reproduzido
```

## Conceitos trabalhados

- `VideoView` e `MediaController`
- Arquivos de mídia em `res/raw`
- `ImageView` clicável abrindo outra tela com `Intent`
- `RatingBar` e `ConstraintLayout`
- Orientação de tela e modo tela cheia

## Como rodar

Abra a pasta `ExecutandoVideos` no Android Studio, espere o Gradle sincronizar e rode em um emulador ou celular (Android 7.0 / API 24 ou superior).

## Material de apoio

O passo a passo da aula está em [`docs/`](docs/).

## Autor

Luiz Quadros - https://github.com/luizgquadros
