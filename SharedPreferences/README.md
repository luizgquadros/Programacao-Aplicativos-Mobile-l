# SharedPreferences – Cadastro e Login

App Android com cadastro de usuário, tela de login e tela inicial. Os dados ficam salvos no próprio celular usando **SharedPreferences**, com a opção de lembrar as credenciais para entrar direto.

Projeto da matéria **Programação de Aplicativos Mobile I** – 2º ano do MTEC Desenvolvimento de Sistemas (Etec Uirapuru).

## Telas

| Tela | Classe | O que faz |
|---|---|---|
| Login (tela inicial) | `LoginActivity` | Valida e-mail e senha com os dados salvos. Se "Lembrar minhas credenciais" estiver marcado, nas próximas vezes abre direto a Home |
| Cadastro | `MainActivity` | Salva nome, e-mail e senha no SharedPreferences e volta para o login |
| Home | `HomeActivity` | Mostra "Olá, nome!", o e-mail e a data/hora do último acesso. Tem botão de **Logoff** e de **Limpar dados de login** |

## Como os dados são salvos

Tudo fica no arquivo de preferências `login` (`MODE_PRIVATE`), com estas chaves:

| Chave | Tipo | Conteúdo |
|---|---|---|
| `Nome` | String | Nome cadastrado |
| `Email` | String | E-mail cadastrado |
| `Senha` | String | Senha cadastrada |
| `remember` | boolean | Se deve entrar direto na Home |
| `Data` | String | Data e hora do último acesso (`dd/MM/yyyy HH:mm:ss`) |

- **Logoff:** muda `remember` para `false` e fecha o app.
- **Limpar dados de login:** apaga tudo do arquivo (`clear()`).

## Estrutura

```
app/src/main/
├── java/com/luiz/etimpamiluizquadrosappdelivery/
│   ├── LoginActivity.java
│   ├── MainActivity.java      # cadastro
│   ├── HomeActivity.java
│   └── Usuario.java           # classe modelo (nome, email, senha)
└── res/
    ├── layout/                # activity_login, activity_main, activity_home
    └── drawable/borda.xml     # fundo com borda arredondada dos campos
```

## Conceitos trabalhados

- Gravar e ler dados com `SharedPreferences` e `SharedPreferences.Editor`
- Navegação entre telas com `Intent` e `finish()`
- Tela inicial definida no `AndroidManifest.xml`
- Validação de campos com `setError` e mensagens com `Toast`
- Data e hora formatadas com `SimpleDateFormat`

## Como rodar

Abra a pasta `SharedPreferences` no Android Studio, espere o Gradle sincronizar e rode em um emulador ou celular (Android 7.0 / API 24 ou superior). Na primeira vez, toque em **NOVO USUARIO** para criar a conta.

## Material de apoio

Os slides das aulas estão em [`docs/`](docs/).

## Autor

Luiz Quadros - https://github.com/luizgquadros
