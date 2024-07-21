## Base de dados

A base de dados do sistema está sendo armazenada localmente utilizando SQLite. As informações são armazenadas em um arquivo de extensão .db.

## Estrutura da lista

Cada índice da lista possui os seguintes campos separados por linha:

### Tabela: `Categorias`

| Nome | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| Id | INTEGER | PRIMARY KEY AUTOINCREMENT | Identificador único da categoria. Deve conter obrigatoriamente 1 caractere numérico. |
| Nome | TEXT | Mínimo 1 caractere, máximo 100 caracteres | Representa o nome da categoria. |
| Status | BOOLEAN | Não nulo | Representa o status da categoria (ativo/inativo). |

### Tabela: `Usuarios`

| Nome | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| Id | INTEGER | PRIMARY KEY AUTOINCREMENT | Identificador único do usuário. Deve conter obrigatoriamente 1 caractere numérico. |
| Username | TEXT | Mínimo 1 caractere, máximo 100 caracteres | Representa o nome de usuário. |
| Senha | TEXT | Não nulo | Representa a senha do usuário. Deve conter obrigatoriamente 1 caractere. |

### Tabela: `Transacoes`

| Nome | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| Id | INTEGER | PRIMARY KEY AUTOINCREMENT | Identificador único da transação. Deve conter obrigatoriamente 1 caractere numérico. |
| UsuarioId | INTEGER | Chave estrangeira referenciando `Usuarios.Id` | Representa o identificador do usuário associado à transação. Deve conter obrigatoriamente 1 caractere numérico. |
| CategoriaId | INTEGER | Chave estrangeira referenciando `Categorias.Id` | Representa o identificador da categoria associada à transação. Deve conter obrigatoriamente 1 caractere numérico. |
| Valor | Decimal | Não nulo | Representa o valor da transação. Deve ser um número decimal. |
| Data | TEXT | Não nulo | Representa a data da transação. Deve ser uma data válida no formato `YYYY-MM-DD hh:mm:ss`. |
| Descricao | TEXT | Não nulo | Representa a descrição da transação. Deve conter obrigatoriamente 1 caractere. |
| Tipo | TEXT | Mínimo 1 caractere, máximo 10 caracteres | Representa o tipo da transação (entrada ou saída). |

### Tabela: `Saldos`

| Nome | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| Id | INTEGER | PRIMARY KEY AUTOINCREMENT | Identificador único do saldo. Deve conter obrigatoriamente 1 caractere numérico. |
| UsuarioId | INTEGER | Chave estrangeira referenciando `Usuarios.Id` | Representa o identificador do usuário associado ao saldo. Deve conter obrigatoriamente 1 caractere numérico. |
| TransacaoId | INTEGER | Chave estrangeira referenciando `Transacoes.Id` | Representa o identificador da transação associada ao saldo. Deve conter obrigatoriamente 1 caractere numérico. |
| ValorSaldo | TEXT | Não nulo | Representa o valor do saldo. Deve conter obrigatoriamente 1 caractere. |

## Relacionamentos

* `Transacoes.UsuarioId` está relacionado com `Usuarios.Id`
* `Transacoes.CategoriaId` está relacionado com `Categorias.Id`
* `Saldos.UsuarioId` está relacionado com `Usuarios.Id`
* `Saldos.TransacaoId` está relacionado com `Transacoes.Id`


## Descrição dos Campos

### Categorias

* **Id**: Representa o identificador único da categoria. Deve conter obrigatoriamente 1 caractere numérico.
* **Nome**: Representa o nome da categoria. Deve conter entre 1 e 100 caracteres.
* **Status**: Representa o status da categoria (ativo/inativo).

### Usuarios

* **Id**: Representa o identificador único do usuário. Deve conter obrigatoriamente 1 caractere numérico.
* **Username**: Representa o nome de usuário. Deve conter entre 1 e 100 caracteres.
* **Senha**: Representa a senha do usuário. Deve conter obrigatoriamente 1 caractere.

### Transacoes

* **Id**: Representa o identificador único da transação. Deve conter obrigatoriamente 1 caractere numérico.
* **UsuarioId**: Representa o identificador do usuário associado à transação. Deve conter obrigatoriamente 1 caractere numérico.
* **CategoriaId**: Representa o identificador da categoria associada à transação. Deve conter obrigatoriamente 1 caractere numérico.
* **Valor**: Representa o valor da transação. Deve ser um número decimal.
* **Data**: Representa a data da transação. Deve ser uma data válida no formato `YYYY-MM-DD hh:mm:ss`.
* **Descricao**: Representa a descrição da transação. Deve conter obrigatoriamente 1 caractere.
* **Tipo**: Representa o tipo da transação (entrada ou saída). Deve conter entre 1 e 10 caracteres.

### Saldos

* **Id**: Representa o identificador único do saldo. Deve conter obrigatoriamente 1 caractere numérico.
* **UsuarioId**: Representa o identificador do usuário associado ao saldo. Deve conter obrigatoriamente 1 caractere numérico.
* **TransacaoId**: Representa o identificador da transação associada ao saldo. Deve conter obrigatoriamente 1 caractere numérico.
* **ValorSaldo**: Representa o valor do saldo. Deve conter obrigatoriamente 1 caractere.


