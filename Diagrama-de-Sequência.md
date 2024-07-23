# Diagrama de Sequência para RF01: Autenticação do Usuário

Participantes:
* Usuário
* Sistema
* Banco de Dados

Fluxo de Eventos:

1. Usuário inicia autenticação:
    * Usuário acessa página de login
    * Usuário insere nome de usuário e senha
    * Usuário clica em "Entrar"
2. Sistema valida credenciais:
    * Sistema recebe credenciais do usuário
    * Sistema envia requisição ao BD para verificar credenciais
3. Banco de Dados verifica credenciais:
    * BD recebe requisição do sistema
    * BD consulta registros para verificar nome de usuário e senha
4. Banco de Dados retorna resultado:
    * Se credenciais forem válidas:
        * BD envia resposta positiva ao sistema
    * Se credenciais forem inválidas:
        * BD envia resposta negativa ao sistema
5. Sistema processa resultado:
    * Se credenciais forem válidas:
        * Sistema gera token de autenticação
        * Sistema armazena token no navegador do usuário
        * Sistema redireciona usuário para página inicial
    * Se credenciais forem inválidas:
        * Sistema exibe mensagem de erro
        * Usuário retorna à página de login

# Diagrama de Sequência para RF02: Gerenciamento de Transações Financeiras

Participantes:
* Usuário
* Sistema
* Banco de Dados

Fluxo de Eventos (Registro de Transação):

1. Usuário inicia registro de transação:
    * Usuário acessa página de registro de transações
    * Usuário seleciona tipo de transação (entrada/saída)
    * Usuário insere informações da transação (valor, data, categoria, descrição)
    * Usuário clica em "Salvar"
2. Sistema valida transação:
    * Sistema recebe informações da transação do usuário
    * Sistema valida se todas as informações obrigatórias foram preenchidas e se os valores estão corretos
3. Sistema registra transação:
    * Se transação for válida:
        * Sistema envia informações da transação para o BD
        * BD armazena transação no registro do usuário
        * Sistema atualiza saldo do usuário
        * Sistema exibe mensagem de confirmação
    * Se transação for inválida:
        * Sistema exibe mensagem de erro
        * Usuário corrige informações da transação e tenta novamente

Fluxo de Eventos (Edição de Transação):

1. Usuário inicia edição de transação:
    * Usuário acessa lista de transações
    * Usuário seleciona transação que deseja editar
    * Sistema exibe detalhes da transação
    * Usuário altera informações da transação
    * Usuário clica em "Salvar"
2. Sistema valida e atualiza transação:
    * Sistema recebe informações atualizadas da transação do usuário
    * Sistema valida se informações estão corretas
    * Se transação for válida:
        * Sistema envia informações atualizadas para o BD
        * BD atualiza transação no registro do usuário
        * Sistema atualiza saldo do usuário (se necessário)
        * Sistema exibe mensagem de confirmação
    * Se transação for inválida:
        * Sistema exibe mensagem de erro
        * Usuário corrige informações da transação e tenta novamente

Fluxo de Eventos (Remoção de Transação):

1. Usuário inicia remoção de transação:
    * Usuário acessa lista de transações
    * Usuário seleciona transação que deseja remover
    * Sistema exibe mensagem de confirmação
2. Usuário confirma remoção:
    * Se usuário confirmar:
        * Sistema envia solicitação de remoção para o BD
        * BD remove transação do registro do usuário
        * Sistema atualiza saldo do usuário (se necessário)
        * Sistema exibe mensagem de confirmação
    * Se usuário cancelar:
        * Sistema retorna para lista de transações

# Diagrama de Sequência para RF03: Relatórios Financeiros

Participantes:
* Usuário
* Sistema
* Banco de Dados

Fluxo de Eventos:

1. Usuário inicia geração de relatório:
   

 * Usuário acessa página de geração de relatórios
    * Usuário define os critérios do relatório (data, tipo de transação,

## Representação em Diagrama
![Untitled](https://github.com/user-attachments/assets/7805f442-2a6e-4a6b-a1d9-d7d4fbae2634)
