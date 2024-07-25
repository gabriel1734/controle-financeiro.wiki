# Requisitos Funcionais
> Descrevem funcionalidades do sistema.

## RF01 Autenticação do usuário - Responsável: Gabriel Furniel

### Função:
Cria um acesso ao usuário e nas demais entradas apenas solicita senha de acesso 

### Descrição:

- Esse requisito descreve o uso de entrada do usuário ao sistema.

### Entradas:

- Valores em STRING como nomes e senhas com caracteres especiais 

### Origem:

- **Usuário**: A pessoa que está utilizando o sistema.

### Saída:
- Mensagem de sucesso.

### Ação
- Verificar se as credenciais existem no banco de dados e, se sim, gerar um token de autenticação

### Pré-condições:
- O programa deve estar em execução.

### Pós-condições:
- O usuário estará autenticado e poderá acessar as funcionalidades do sistema.


### Efeitos Colaterais

- Nenhum

## RF02 Armazenar entradas e saídas - Responsável: Diego Lima


### Função
Armazena as entradas e saídas já categorizadas no banco de dados local

### Descrição:
Ao usuário definir seu saldo e suas entradas e saídas financeiras o sistema irá armazena-las


### Entradas: 
- Valor da transação (decimal), data da transação, categoria da transação (string), descrição (string).


### Origem: 

- **Usuário**: A pessoa que está utilizando o sistema.

### Saída:
- ID da transação armazenada 

### Ação:
-  Inserir os dados da transação em uma tabela do banco de dados.


### Pré-condições:

- O programa deve estar em execução.

### Pós-condições:
- A transação estará registrada no sistema e disponível para consulta.


### Efeitos Colaterais



## RF03 Painel administrativo de controle - Responsável: Joao Crispim Moreira Neto

### Função:
- Permite que o usuário navegue pelo sistema modificando o controle de gastos 

### Descrição:
- O painel administrativo fornecerá uma interface intuitiva para que o administrador possa configurar e gerenciar todos os aspectos do sistema.


### Entradas:



### Origem:

- **Usuário**: A pessoa que está utilizando o sistema.

### Saída:
- Confirmação de sucesso ou falha das operações

### Ação
- Permitir a criação, edição e exclusão de categorias de gastos.

### Pré-condições:

- O programa deve estar em execução.

### Pós-condições:



### Efeitos Colaterais
- Nenhum.


## RF04 Gerar Relatório dos gastos - Responsável: Daniel Sarti

### Função:


### Descrição:

- Este requisito descreve o processo de gerar um relatório de gastos 

### Entradas:
- Período do relatório (data inicial, data final), tipo de relatório (resumo, detalhado), filtros (categoria, valor mínimo, valor máximo).

### Origem:

- **Usuário**: A pessoa que está utilizando o sistema.

### Saída:
- Mensagem de sucesso.

### Ação:
- Consultar o banco de dados, filtrar os dados de acordo com os critérios e gerar o relatório.
### Pré-condições:

- O programa deve estar em execução.


### Pós-condições:
- O relatório estará disponível 


### Efeitos Colaterais

- Nenhum

# Requisitos não Funcionais
> Descrevem as propriedades do sistema

## RN01 Linguagens de programação

- O sistema deve ser escrito com linguagem C#, utilizando a versão 8.0.101 ou superior do .NET.

## RN02 Ambiente de Execução

- O sistema deve ser executado em ambiente Microsoft Windows, a partir da versão 10, em equipamento com processador com ao menos dois núcleos, 1GHz de frequência, 512MB de memória RAM e 4.5GB de espaço livre em disco.
