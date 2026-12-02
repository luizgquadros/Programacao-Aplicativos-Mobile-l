# AlunoNotas – App de Média

App Android que calcula a média final de um aluno a partir de 4 notas e do número de faltas, e mostra se ele foi aprovado ou reprovado.

Projeto da matéria **Programação de Aplicativos Mobile I** – 2º ano do MTEC Desenvolvimento de Sistemas (Etec Uirapuru).

## Como funciona

1. O usuário digita as notas 1, 2, 3 e 4 (de 0 a 99, só números) e o número de faltas.
2. Ao tocar em **Calcular**, o app confere se todos os campos foram preenchidos. Se algum estiver vazio, ele mostra um aviso no próprio campo e um `Toast` com "Preencha todos os campos!".
3. A média é calculada como `(n1 + n2 + n3 + n4) / 4.0`.
4. O resultado aparece embaixo do botão:

| Situação | Mensagem | Cor |
|---|---|---|
| Média ≥ 6 e faltas ≤ 20 | Aluno foi Aprovado com Media Final X | Verde |
| Faltas > 20 | Aluno REPROVADO por faltas | Vermelho |
| Média < 6 | Aluno REPROVADO POR Nota Media final X | Vermelho |

## Estrutura

```
app/src/main/
├── java/android/luiz/alunonotas/
│   └── MainActivity.java      # lógica: leitura dos campos, validação e cálculo
└── res/
    ├── layout/activity_main.xml   # tela em ConstraintLayout
    └── values/colors.xml          # cores light_gray e gray usadas no layout
```

### IDs do layout

| Componente | ID |
|---|---|
| Nota 1 a 4 | `nota1`, `nota2`, `nota3`, `nota4` |
| Número de faltas | `numeroFaltas` |
| Botão Calcular | `btnCalcular` |
| Texto do resultado | `resultado` |

## Conceitos trabalhados

- Montagem de tela com `ConstraintLayout`
- `EditText` com `inputType="number"` e `maxLength`
- `findViewById` e `setOnClickListener`
- Validação de campos com `setError`
- Conversão de texto para número com `Integer.parseInt`
- Mensagens com `Toast` e troca de cor do texto com `setTextColor`

## Como rodar

Abra a pasta `AlunoNotas` no Android Studio, espere o Gradle sincronizar e rode em um emulador ou celular (Android 7.0 / API 24 ou superior).

## Material de apoio

Os slides da aula estão em [`docs/`](docs/).

## Autor

Luiz Quadros - https://github.com/luizgquadros
