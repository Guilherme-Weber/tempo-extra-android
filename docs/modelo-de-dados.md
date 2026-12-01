# Modelo de dados (Room / SQLite)

O TempoExtra persiste seus dados localmente em **três bancos SQLite independentes**, cada um gerenciado por uma subclasse de `RoomDatabase` na versão `1`. Os esquemas JSON gerados pelo `room-compiler` estão versionados em [app/schemas/](../app/schemas/).

## Visão geral das entidades

```mermaid
erDiagram
    ALUNO {
        INTEGER id PK
        TEXT userID "E-mail do aluno"
        TEXT senha
        TEXT nome
        INTEGER horas "Saldo acumulado"
        TEXT curso
    }
    COORDENADOR {
        INTEGER id PK
        TEXT coordenaID "E-mail do coordenador"
        TEXT senha
        TEXT nome
        TEXT curso
    }
    PEDIDO {
        INTEGER id PK
        TEXT alunoID "Vínculo lógico -> Aluno.userID"
        TEXT coordenaID "Vínculo lógico -> Coordenador.coordenaID"
        TEXT alunoNome
        TEXT alunoCurso
        TEXT tipo
        TEXT texto
        TEXT status
    }

    ALUNO ||--o{ PEDIDO : "envia (por e-mail)"
    COORDENADOR ||--o{ PEDIDO : "analisa (por e-mail)"
```

Como cada entidade reside em um arquivo de banco separado, não há restrições `FOREIGN KEY` no nível do SQLite; a integridade referencial é verificada pela aplicação em Java antes da inserção.

## Bancos e tabelas

### 1. `UserDatabase` (arquivo SQLite: `user`, tabela: `Aluno`)

Definido em [UserEntity.java](../app/src/main/java/com/example/tempoextra/data/UserEntity.java) e exportado em [UserDatabase/1.json](../app/schemas/com.example.tempoextra.data.UserDatabase/1.json).

| Coluna SQLite | Campo Java | Tipo | Observações |
| --- | --- | --- | --- |
| `id` | `id` | `INTEGER` | Chave primária (`autoGenerate = true`) |
| `userID` | `UserId` | `TEXT` | E-mail de login do aluno |
| `senha` | `Senha` | `TEXT` | Senha da conta |
| `nome` | `Nome` | `TEXT` | Nome completo |
| `horas` | `Horas` | `INTEGER` | Total de horas complementares deferidas (inicia em `0`) |
| `curso` | `Curso` | `TEXT` | Curso ao qual o aluno está vinculado |

### 2. `CoordenaDatabase` (arquivo SQLite: `coordenador`, tabela: `Coordenador`)

Definido em [CoordenaEntity.java](../app/src/main/java/com/example/tempoextra/data/CoordenaEntity.java) e exportado em [CoordenaDatabase/1.json](../app/schemas/com.example.tempoextra.data.CoordenaDatabase/1.json).

| Coluna SQLite | Campo Java | Tipo | Observações |
| --- | --- | --- | --- |
| `id` | `id` | `INTEGER` | Chave primária (`autoGenerate = true`) |
| `coordenaID` | `CoordenaId` | `TEXT` | E-mail de login do coordenador |
| `senha` | `Senha` | `TEXT` | Senha da conta |
| `nome` | `Nome` | `TEXT` | Nome do coordenador |
| `curso` | `Curso` | `TEXT` | Curso sob coordenação |

### 3. `PedidoDatabase` (arquivo SQLite: `pedido`, tabela: `Pedido`)

Definido em [PedidoEntity.java](../app/src/main/java/com/example/tempoextra/data/PedidoEntity.java) e exportado em [PedidoDatabase/1.json](../app/schemas/com.example.tempoextra.data.PedidoDatabase/1.json).

| Coluna SQLite | Campo Java | Tipo | Observações |
| --- | --- | --- | --- |
| `id` | `id` | `INTEGER` | Chave primária (`autoGenerate = true`) |
| `alunoID` | `AlunoId` | `TEXT` | E-mail do aluno remetente |
| `coordenaID` | `CoordenaId` | `TEXT` | E-mail do coordenador destinatário |
| `alunoNome` | `AlunoNome` | `TEXT` | Nome do aluno copiado na abertura do pedido |
| `alunoCurso` | `Curso` | `TEXT` | Curso do aluno copiado na abertura do pedido |
| `tipo` | `Tipo` | `TEXT` | Categoria selecionada no `Spinner` (`R.array.tipo`) |
| `texto` | `Texto` | `TEXT` | Descrição detalhada da atividade realizada |
| `status` | `Status` | `TEXT` | Gravado como `"Enviado"` na criação |

## Operações dos DAOs

| DAO | Método | Consulta SQL |
| --- | --- | --- |
| `UserDao` | `registerUser(UserEntity)` | `@Insert` em `Aluno` |
| `UserDao` | `login(userID, senha)` | `SELECT * from Aluno where userID=(:userID) and senha=(:senha)` |
| `UserDao` | `loginEmail(userID)` | `SELECT * from Aluno where userID=(:userID)` |
| `UserDao` | `updateUserQ(horas, userID)` | `Update Aluno set horas=(:horas) WHERE userID=(:userID)` |
| `CoordenaDao` | `registerCoordena(CoordenaEntity)` | `@Insert` em `Coordenador` |
| `CoordenaDao` | `login(coordenaID, senha)` | `SELECT * from Coordenador where coordenaID=(:coordenaID) and senha=(:senha)` |
| `CoordenaDao` | `loginEmail(coordenaID)` | `SELECT * from Coordenador where coordenaID=(:coordenaID)` |
| `PedidoDao` | `registerPedido(PedidoEntity)` | `@Insert` em `Pedido` |
| `PedidoDao` | `getAllPedidosAluno(alunoId)` | `SELECT * FROM Pedido where alunoID=(:alunoId)` |
| `PedidoDao` | `getAllPedidosCoordena(coordenaId)` | `SELECT * FROM Pedido where coordenaID=(:coordenaId)` |
| `PedidoDao` | `deletePedidoQ(alunoId, texto)` | `Delete from Pedido where alunoID=(:alunoId) and texto=(:texto)` |

Os três bancos configuram `.fallbackToDestructiveMigration()`, recriando as tabelas caso o número de versão seja incrementado sem migração explícita.
