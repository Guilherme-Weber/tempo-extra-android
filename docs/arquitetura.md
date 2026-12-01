# Arquitetura e fluxo de telas

O TempoExtra adota uma arquitetura de `Activities` Android em Java conectadas diretamente a três instâncias singleton de `RoomDatabase` (`UserDatabase`, `CoordenaDatabase` e `PedidoDatabase`). Os dados de sessão do usuário autenticado trafegam entre telas por extras de `Intent` (`nome`, `email`, `curso`, `horas`).

## Mapa de navegação das Activities

```mermaid
flowchart TD
    Main["MainActivity\nLogin e roteamento por perfil"]
    CadAluno["TelaCadastroAluno\nAutocadastro do aluno"]
    Adm["TelaAdm\nCadastro de coordenador"]

    HomeAluno["TelaHomeScreen\nSaldo de horas e menu do aluno"]
    NovoPed["TelaAlunoPedido\nAbertura de requerimento"]
    ListAluno["TelaAlunoVisualizar\nRecyclerView via AlunoPedidoAdapter"]
    DetAluno["TelaAlunoAnalisa\nDetalhes do pedido enviado"]

    HomeCoord["TelaHomeCoordenador\nRecyclerView via CoordenadorPedidoAdapter"]
    DetCoord["TelaCoordenadorAnalisa\nDeferir (+horas) ou Indeferir"]

    Main -->|"Botão Cadastrar"| CadAluno
    CadAluno --> Main
    Main -->|"admin / 1234"| Adm
    Adm --> Main

    Main -->|"UserDao.login() != null"| HomeAluno
    HomeAluno --> NovoPed
    HomeAluno --> ListAluno
    ListAluno --> DetAluno
    DetAluno --> ListAluno
    NovoPed --> HomeAluno

    Main -->|"CoordenaDao.login() != null"| HomeCoord
    HomeCoord --> DetCoord
    DetCoord --> HomeCoord
```

### Inventário de classes em `app/src/main/java/com/example/tempoextra/`

| Pacote | Classes | Papel |
| --- | --- | --- |
| `data` | `UserEntity`, `UserDao`, `UserDatabase` | Persistência de alunos no banco `user` |
| `data` | `CoordenaEntity`, `CoordenaDao`, `CoordenaDatabase` | Persistência de coordenadores no banco `coordenador` |
| `data` | `PedidoEntity`, `PedidoDao`, `PedidoDatabase` | Persistência da fila de pedidos no banco `pedido` |
| `ui` | `MainActivity`, `TelaCadastroAluno`, `TelaAdm` | Entrada, autenticação e cadastros de contas |
| `ui` | `TelaHomeScreen`, `TelaAlunoPedido`, `TelaAlunoVisualizar`, `TelaAlunoAnalisa` | Fluxo completo do perfil **Aluno** |
| `ui` | `TelaHomeCoordenador`, `TelaCoordenadorAnalisa` | Fluxo completo do perfil **Coordenador** |
| `ui.adapter` | `AlunoPedidoAdapter`, `AlunoPedidoViewHolder`, `CoordenadorPedidoAdapter`, `CoordenadorPedidoViewHolder` | Renderização dos itens nos `RecyclerView` de pedidos (`pedido_linha.xml` e `pedidocoordenador_linha.xml`) |

## Fluxo de autenticação e validação

1. **Administrador:** `MainActivity` compara `email.equals("admin") && senha.equals("1234")` antes de abrir o Room e redireciona diretamente para `TelaAdm`.
2. **Aluno ou Coordenador:** uma `Thread` secundária consulta simultaneamente `userDao.login(email, senha)` e `coordenaDao.login(email, senha)`:
   - ambos `null`: exibe toast `Login ou Senha Incorretos!`;
   - `userEntity != null` e `coordenaEntity == null`: abre `TelaHomeScreen`;
   - `coordenaEntity != null` e `userEntity == null`: abre `TelaHomeCoordenador`.
3. **Unicidade de e-mail entre perfis:** tanto `TelaAdm` quanto `TelaCadastroAluno` verificam `userDao.loginEmail(email)` e `coordenaDao.loginEmail(email)` antes de gravar, impedindo o uso do mesmo e-mail como aluno e coordenador, além de exigir confirmação idêntica de senha (`senhatext` igual a `confsenhatext`).

## Ciclo de vida de um pedido de horas

1. **Envio (`TelaAlunoPedido`):** valida em thread secundária se o e-mail informado corresponde a um coordenador cadastrado (`coordenaDao.loginEmail()`). Se existir, insere o registro em `PedidoDatabase` com `status = "Enviado"`.
2. **Análise (`TelaCoordenadorAnalisa`):**
   - **Deferir:** lê o total inteiro digitado em `text_horas`, consulta o aluno via `userDao.loginEmail(email)`, soma ao saldo atual (`horas + horasaluno`), atualiza via `userDao.updateUserQ(horasfinal, email)` e remove o pedido da tabela `Pedido` (`pedidoDao.deletePedidoQ(email, mensagem)`).
   - **Indeferir:** remove o pedido da tabela `Pedido` via `pedidoDao.deletePedidoQ(email, mensagem)` sem alterar o saldo do aluno.

## Pontos de atenção técnicos

Comportamentos reais presentes no código entregue em 2022, documentados para manutenção futura:

- **Ausência de histórico de pedidos encerrados:** tanto o deferimento quanto o indeferimento excluem o registro da tabela `Pedido` (`deletePedidoQ`). O campo `status` permanece sempre `"Enviado"` enquanto o pedido estiver na fila.
- **Chave de exclusão por `(alunoID, texto)`:** `PedidoDao.deletePedidoQ(String alunoId, String texto)` exclui todas as linhas com o mesmo e-mail de aluno e o mesmo texto de descrição em vez de filtrar pela chave primária `id`.
- **Consultas na thread principal:** `UserDatabase` e `PedidoDatabase` configuram `.allowMainThreadQueries()`, enquanto `CoordenaDatabase` não permite consultas na UI thread. `TelaCoordenadorAnalisa` chama `userDao` e `pedidoDao` diretamente no `onClick()` da thread principal.
- **Senhas em texto plano e conta fixa:** as senhas de alunos e coordenadores são gravadas em texto puro no SQLite, e a credencial do administrador (`admin` / `1234`) está fixa em `MainActivity.java`.
- **Atualização do saldo na `Intent`:** `TelaHomeScreen` recebe `horas` via `Intent`; após o coordenador deferir horas, o aluno visualiza o novo total ao realizar novo login (ou quando a tela recarrega do banco).
