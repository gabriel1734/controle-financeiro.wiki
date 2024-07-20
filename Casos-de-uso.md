**Os casos de uso descrevem o comportamento básico do sistema. A figura abaixo exibe o diagrama de casos de uso do sistema para a entrada do usuário ate gerar um relatório   .**
![Sem título](https://github.com/gabriel1734/controle-financeiro/assets/161648575/89aec70e-d3c6-4fb5-a400-036224b0a5c0)



## 1. Caso de uso: Acesso do usuário  
- O sistema deve permitir aos usuários no primeiro acesso que criem uma conta de autenticação e nas seguintes que o usuário apenas coloque sua senha de acesso 

### Atores:
- Usuário.

### Pré-condição:
- O programa deve estar em execução.
- O usuário deve ter uma conta registrada no sistema.
- O usuário deve ter acesso a um dispositivo com conexão à internet.
- O usuário deve saber suas credenciais de acesso (nome de usuário e senha).

### Pós-condições:

- usuário é criado e armazenado
- Se a autenticação for bem-sucedida, o usuário terá acesso às funcionalidades do sistema.
- Se a autenticação falhar, o usuário receberá uma mensagem de erro e terá a oportunidade de tentar novamente..


## 2. Caso de uso: Entradas e saídas financeiras
- O sistema deve fornecer ao usuário a capacidade de colocar entradas e saídas financeiras categorizando-as por tipo de despesa (alimentação, transporte, moradia, etc.) .

### Atores:
- Usuário.

### Pré-condição:
- O programa deve estar em execução.
- O usuário deve estar autenticado no sistema.
- O usuário deve ter acesso à página de registro de transações.
- O usuário deve ter as informações da transação em mãos (valor, data, categoria, descrição e tipo).

### Pós-condições:

- A transação é registrada com sucesso no banco de dados.
- O sistema exibe uma mensagem de confirmação para o usuário.
- O saldo do usuário é atualizado automaticamente.

## 3.  Filtrar busca das entradas e saídas 
- Este caso de uso descreve o processo pelo qual o usuário filtra a busca de transações financeiras no sistema, permitindo que ele visualize apenas as transações que atendem a critérios específicos.

### Atores:
- Usuário.

### Pré-condição:
- O usuário deve estar autenticado no sistema.
- O usuário deve ter acesso à página de listagem de transações.

### Pós-condições:

- A lista de transações é filtrada de acordo com os critérios selecionados pelo usuário.
- O sistema exibe a lista de transações filtradas para o usuário.


## 4. Gerar relatório de acordo com a preferencia de busca do usuário  

- Este caso de uso descreve o processo pelo qual o usuário gera um relatório personalizado das suas transações financeiras, com base em critérios específicos e opções de formatação definidas pelo próprio usuário.

### Atores:
- Usuário.

### Pré-condição:
- O usuário deve estar autenticado no sistema.
- O usuário deve ter acesso à página de geração de relatórios.

### Pós-condições:

- O relatório de transações é gerado de acordo com as preferências do usuário.
- O usuário pode visualizar, baixar ou imprimir o relatório.
