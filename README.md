<div align="center">
  <img src="app/src/main/ic_launcher-playstore.png" alt="Ícone do TempoExtra" width="88" height="88" />
  <h1>TempoExtra</h1>
  <p><strong>Aplicativo Android em Java com Room (SQLite) para envio e validação de requerimentos de horas complementares universitárias.</strong></p>

  <p>
    <a href="https://github.com/Guilherme-Weber/tempo-extra-android/releases/latest"><img src="https://img.shields.io/github/v/release/Guilherme-Weber/tempo-extra-android?style=flat-square&label=vers%C3%A3o" alt="Última versão" /></a>
    <img src="https://img.shields.io/badge/Android-5.0%2B%20(API%2021%E2%80%9332)-3DDC84?style=flat-square" alt="Android 5.0+" />
    <img src="https://img.shields.io/badge/Java-8%20(Gradle%20JDK%2017)-007396?style=flat-square" alt="Java" />
    <img src="https://img.shields.io/badge/persist%C3%AAncia-Room%202.4.2-555555?style=flat-square" alt="Room 2.4.2" />
    <img src="https://img.shields.io/badge/UNIFACEAR-Projeto%20Integrador%20V%20(2022)-2E7D32?style=flat-square" alt="UNIFACEAR Projeto Integrador V 2022" />
  </p>
</div>

Desenvolvido como trabalho acadêmico para o Projeto Integrador V do curso de Sistemas de Informação do Centro Universitário UNIFACEAR (2022), o TempoExtra organiza o fluxo de solicitações de atividades complementares em três perfis locais — administrador, coordenador e aluno — com persistência em SQLite via Android Jetpack Room. A base de código soma 22 arquivos Java (1.890 linhas), 9 `Activities`, 11 layouts XML e 3 bancos Room exportados em `app/schemas/`, empacotados no APK `TempoExtra-v1.1a-release.apk` (`5,58 MiB`).

> [!NOTE]
> Os dados são armazenados localmente no dispositivo em três bancos SQLite (`user`, `coordenador` e `pedido`), sem servidor remoto. O APK publicado na release é assinado com a chave de debug para facilitar a instalação em demonstrações.

## Telas do aplicativo

| Login | Home (aluno) | Solicitação de pedido | Painel do coordenador |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/01-login.png" alt="Tela de login do TempoExtra" width="180" /> | <img src="docs/screenshots/02-home-aluno.png" alt="Tela inicial do aluno no TempoExtra" width="180" /> | <img src="docs/screenshots/03-solicitacao-pedido.png" alt="Tela de solicitação de requerimento no TempoExtra" width="180" /> | <img src="docs/screenshots/04-home-coordenador.png" alt="Lista de pedidos recebidos pelo coordenador no TempoExtra" width="180" /> |

## Perfis e funcionalidades

| Perfil | Autenticação | Capacidades implementadas |
| --- | --- | --- |
| **Administrador** | Credencial local `admin` / `1234` em `MainActivity` | Cadastra coordenadores (`TelaAdm`) com nome, e-mail único entre perfis, senha confirmada e curso |
| **Coordenador** | Consulta em `CoordenaDatabase` | Lista pedidos direcionados ao seu e-mail (`TelaHomeCoordenador`), analisa detalhes (`TelaCoordenadorAnalisa`) e defere (creditando horas ao aluno) ou indefere |
| **Aluno** | Consulta em `UserDatabase` | Realiza autocadastro (`TelaCadastroAluno`), acompanha saldo de horas (`TelaHomeScreen`), abre requerimentos (`TelaAlunoPedido`) e consulta pedidos enviados (`TelaAlunoVisualizar` e `TelaAlunoAnalisa`) |

### Categorias de atividade complementar

O `Spinner` de requerimento (`res/values/strings.xml`, array `tipo`) oferece quatro categorias:

- Capacitação
- Produção Científica
- Atividades Humanísticas
- Vivência Profissional Complementar

## Requisitos

| Componente | Requisito | Observações |
| --- | --- | --- |
| Dispositivo / Emulador | Android 5.0 (API 21) ou superior | `compileSdk 32`, `targetSdk 32`, `buildToolsVersion 33.0.0`. |
| IDE | Android Studio | Sincronização via Gradle Wrapper incluído no repositório. |
| JDK do Gradle | JDK 17 | Compilação Java definida como compatibilidade `1.8` em `app/build.gradle`. |
| SDK Android | Platform 32 (Android 12L) e Build-Tools 33.0.0 | Instalados pelo *SDK Manager*. |

## Instalação e compilação

### APK pronto (demonstração)

Baixe `TempoExtra-v1.1a-release.apk` (`5,58 MiB`) na página de [Releases](https://github.com/Guilherme-Weber/tempo-extra-android/releases/latest) e instale no dispositivo ou emulador (habilitando a instalação de fontes desconhecidas).

### Compilação a partir do código-fonte

```powershell
git clone https://github.com/Guilherme-Weber/tempo-extra-android.git
cd tempo-extra-android
.\gradlew.bat assembleDebug
```

- APK de debug: `app/build/outputs/apk/debug/`
- APK de release (`TempoExtra-v1.1a-release.apk`): `.\gradlew.bat assembleRelease` -> `app/build/outputs/apk/release/`

No Android Studio, abra a raiz do repositório, aguarde a sincronização do Gradle e execute o módulo `app`.

## Fluxo de teste ponta a ponta

1. Na tela de login (`MainActivity`), entre como administrador com usuário `admin` e senha `1234` e cadastre um coordenador vinculado a um curso.
2. Volte à tela inicial, toque no botão de cadastro e registre um aluno com e-mail distinto do coordenador.
3. Faça login com a conta do aluno e abra um pedido informando o **e-mail exato do coordenador**, o tipo de atividade e a descrição.
4. Saia, faça login como coordenador, abra o pedido na lista e selecione **Deferir** (informando a quantidade inteira de horas a creditar) ou **Indeferir**.
5. Faça login novamente como aluno para verificar o saldo atualizado de horas em `TelaHomeScreen`.

## Tecnologias principais

| Camada | Bibliotecas e versões (`app/build.gradle`) |
| --- | --- |
| Linguagem e UI | Java 8, AndroidX AppCompat `1.4.2`, Material Components `1.6.1`, ConstraintLayout `2.1.4`, Navigation `2.4.2`, ViewBinding |
| Persistência local | Android Jetpack Room `2.4.2` (`room-runtime`, `room-compiler`, `room-paging`, `room-rxjava2/3`, `room-guava`) sobre SQLite |
| Feedback visual | `io.github.muddz:styleabletoast:2.4.0` |
| Testes (dependências base) | JUnit `4.13.2`, AndroidX Test Ext `1.1.3`, Espresso `3.4.0`, `room-testing:2.4.2` |

## Documentação

| Documento | Conteúdo |
| --- | --- |
| [docs/arquitetura.md](docs/arquitetura.md) | Fluxo de navegação entre as 9 `Activities`, roteamento de login por perfil, ciclo dos pedidos e pontos de atenção técnicos |
| [docs/modelo-de-dados.md](docs/modelo-de-dados.md) | Diagrama ER, esquema dos 3 bancos Room (`user`, `coordenador`, `pedido`), métodos dos DAOs e vínculo lógico por e-mail |
| [docs/requisitos.md](docs/requisitos.md) | Comparativo com o SisHora, requisitos funcionais, não funcionais, regras de negócio e rastreabilidade frente ao código |
| [docs/documentacao-projeto-integrador.docx](docs/documentacao-projeto-integrador.docx) | Documento acadêmico original completo (PM Canvas, análise de concorrência, diagramas UML/ER e protótipos Figma) |
| [CHANGELOG.md](CHANGELOG.md) | Notas da versão publicada (`v1.1a`) |

## Estrutura do repositório

```text
tempo-extra-android/
├── app/
│   ├── schemas/                                Esquemas JSON exportados dos 3 bancos Room (versão 1)
│   └── src/main/
│       ├── java/com/example/tempoextra/
│       │   ├── data/                           3 Entities, 3 DAOs e 3 RoomDatabases (9 arquivos)
│       │   └── ui/                             9 Activities e subpacote adapter/ (13 arquivos)
│       ├── res/                                11 layouts XML, drawables, temas e strings
│       └── AndroidManifest.xml
├── docs/
│   ├── screenshots/                            4 capturas reais das telas do aplicativo Android
│   ├── arquitetura.md                          Navegação de telas, perfis e análise técnica
│   ├── documentacao-projeto-integrador.docx    Documentação acadêmica original (UNIFACEAR, 2022)
│   ├── modelo-de-dados.md                      Esquema Room/SQLite e operações dos DAOs
│   └── requisitos.md                           Requisitos, regras de negócio e rastreabilidade
├── CHANGELOG.md
├── build.gradle
└── README.md
```

## Créditos acadêmicos

- **Autores:** Guilherme da Luz Weber e Mateus Chaves (Sistemas de Informação)
- **Orientador:** Prof. Rafael do Carmo Kerneski
- **Instituição:** Centro Universitário UNIFACEAR — Projeto Integrador V (2022)
