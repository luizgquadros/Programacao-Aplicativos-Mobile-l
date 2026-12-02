# Programação de Aplicativos Mobile I (PAM I)

Repositório com os aplicativos Android desenvolvidos na matéria **Programação de Aplicativos Mobile I**, do **2º ano do curso MTEC – Desenvolvimento de Sistemas** da **Etec Uirapuru** (São Paulo).

Cada pasta é um projeto independente do Android Studio, feito em **Java** com layouts em **XML**. Os slides e materiais de apoio das aulas ficam na pasta `docs/` de cada projeto.

## Aplicativos

| App | O que faz | Conceitos trabalhados |
|---|---|---|
| [AlunoNotas](AlunoNotas/) | Calcula a média de 4 notas e diz se o aluno foi aprovado ou reprovado (por nota ou por faltas) | `ConstraintLayout`, `EditText`, `Button`, validação de campos, `Toast` |
| [SharedPreferences](SharedPreferences/) | Cadastro, login e tela inicial com opção de "lembrar credenciais" | `SharedPreferences`, `Intent`, várias telas (Activities), validação |
| [ExecutandoVideos](ExecutandoVideos/) | Tela de detalhes de um episódio de Dragon Ball Z com player de vídeo em tela cheia | `VideoView`, `MediaController`, recursos em `res/raw`, orientação landscape |

## Como rodar

1. Clone o repositório:
   ```bash
   git clone https://github.com/luizgquadros/Programacao-Aplicativos-Mobile-l.git
   ```
2. No Android Studio, use **File → Open** e abra **a pasta do app** que quer testar (por exemplo `AlunoNotas`), não a pasta raiz.
3. Espere o Gradle sincronizar e rode em um emulador ou celular com Android 7.0 (API 24) ou superior.

## Tecnologias

- Java
- Android SDK (compileSdk/targetSdk 36, minSdk 24)
- Gradle com Kotlin DSL (`build.gradle.kts`)
- AndroidX (AppCompat, ConstraintLayout, Material)

## Autor

**Luiz Gustavo Nogueira de Quadros** – aluno do 2º ano do MTEC Desenvolvimento de Sistemas, Etec Uirapuru.
