# Requisitos, concorrência e regras de negócio

Este documento sintetiza o levantamento acadêmico registrado em [documentacao-projeto-integrador.docx](documentacao-projeto-integrador.docx) (Projeto Integrador V — UNIFACEAR, 2022) e mapeia cada item ao comportamento implementado no aplicativo.

## Análise de concorrência

Por não haver aplicativos móveis abertos dedicados à gestão de horas complementares na época do levantamento, o estudo comparou a proposta com o **SisHora** (Sistema de Gerenciamento de Atividades Complementares da Unilasalle Rio de Janeiro):

| Aspecto | TempoExtra | SisHora (referência do estudo) |
| --- | --- | --- |
| Plataforma | Aplicativo Android nativo (Java + Room) | Sistema web institucional |
| Envio de requerimentos | Formulário móvel direto para o e-mail do coordenador | Envio online com redução de papel |
| Atualização do saldo de horas | Atualização imediata em `Aluno.horas` no deferimento | Confirmação manual e avaliação mais lenta apontadas no estudo |
| Escopo de persistência | Banco SQLite local no dispositivo (protótipo acadêmico) | Servidor institucional centralizado |

## Requisitos funcionais

| ID | Descrição no documento original | Situação no código |
| --- | --- | --- |
| **RF01** | O sistema deve exigir login | Atendido em `MainActivity`, que bloqueia o acesso às telas internas sem credencial válida |
| **RF02** | O sistema deve possibilitar gerenciar os alunos | Parcial: suporta autocadastro em `TelaCadastroAluno` e atualização automática de horas em `TelaCoordenadorAnalisa` (sem edição/exclusão de perfil) |
| **RF03** | O sistema deve possibilitar gerenciar os coordenadores | Parcial: suporta cadastro de coordenadores pelo administrador em `TelaAdm` (sem edição/exclusão) |
| **RF04** | O sistema deve permitir gerar e gerenciar pedidos de horas complementares | Atendido por `TelaAlunoPedido`, `TelaAlunoVisualizar`, `TelaAlunoAnalisa`, `TelaHomeCoordenador` e `TelaCoordenadorAnalisa` |

## Requisitos não funcionais

| ID | Restrição definida no documento original | Situação no código |
| --- | --- | --- |
| **RNF01** | Garantir usabilidade direta para alunos e coordenadores | Telas dedicadas por perfil, `RecyclerView` com cartões e feedback via `StyleableToast` |
| **RNF02** | Ser desenvolvido para Android | Aplicativo Android nativo (`minSdk 21`, `targetSdk 32`) em Java |
| **RNF03** | Exigir autenticidade da conta | Validação de par `(e-mail, senha)` em `UserDao.login()` e `CoordenaDao.login()` |
| **RNF04** | Garantir validação nos cadastros | Validação de campos obrigatórios, confirmação de senha e unicidade de e-mail nos dois bancos |
| **RNF05** | Permitir apenas um cadastro por e-mail | Atendido: `TelaAdm` e `TelaCadastroAluno` recusam e-mails presentes em `Aluno` ou `Coordenador` |
| **RNF06** | Dupla checagem de senhas no cadastro | Atendido: comparação entre `senhaText` e `confsenhaText` em `TelaAdm` e `TelaCadastroAluno` |

## Regras de negócio

1. **Separação de e-mails entre perfis:** um mesmo e-mail não pode ser cadastrado simultaneamente como aluno e como coordenador (verificado em `TelaCadastroAluno` e `TelaAdm`).
2. **Unicidade de e-mail no sistema:** tentativas de cadastro com e-mail já existente exibem `Email já Cadastrado!` e reiniciam o formulário.
3. **E-mail válido do coordenador no requerimento:** antes de salvar um pedido em `TelaAlunoPedido`, o aplicativo consulta `CoordenaDao.loginEmail()` e recusa e-mails não cadastrados.
4. **Conteúdo mínimo do pedido:** cada requerimento exige e-mail do coordenador, seleção de uma das quatro categorias (`Capacitação`, `Produção Científica`, `Atividades Humanísticas` ou `Vivência Profissional Complementar`) e texto explicativo descrevendo a atividade e a carga horária pleiteada.
