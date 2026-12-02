# Programação de Aplicativos Mobile I (PAM I)

> Atividades desenvolvidas na disciplina de **Programação de Aplicativos Mobile I**, no **2º ano do Ensino Médio Técnico** da **Etec Uirapuru**.

Repositório com os aplicativos Android feitos nas aulas.

Cada pasta é um projeto independente do Android Studio, feito em **Java** com layouts em **XML**. Os slides e materiais de apoio das aulas ficam na pasta `docs/` de cada projeto.

## Aplicativos

| App | O que faz | Conceitos trabalhados |
|---|---|---|
| [AlunoNotas](AlunoNotas/) | Calcula a média de 4 notas e diz se o aluno foi aprovado ou reprovado (por nota ou por faltas) | `ConstraintLayout`, `EditText`, `Button`, validação de campos, `Toast` |
| [SharedPreferences](SharedPreferences/) | Cadastro, login e tela inicial com opção de "lembrar credenciais" | `SharedPreferences`, `Intent`, várias telas (Activities), validação |
| [ExecutandoVideos](ExecutandoVideos/) | Tela de detalhes de um episódio de Dragon Ball Z com player de vídeo em tela cheia | `VideoView`, `MediaController`, recursos em `res/raw`, orientação landscape |

## Tecnologias

- Java
- Android SDK (compileSdk/targetSdk 36, minSdk 24)
- Gradle com Kotlin DSL (`build.gradle.kts`)
- AndroidX (AppCompat, ConstraintLayout, Material)

## Autor

Luiz Quadros - https://github.com/luizgquadros
