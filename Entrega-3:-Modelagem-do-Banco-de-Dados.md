## Modelo de Dados

![TalentSoft (1)](https://github.com/user-attachments/assets/f16c9e6e-7a61-4cd2-9560-1526c93ad7df)

### Tabelas e Suas Estruturas

1. **Colaboradores**: 
   - Armazena informações pessoais e de contato de cada colaborador (nome, CPF, email, telefone, etc.).
   - Inclui atributos como data de admissão, status (ativo ou inativo), e detalhes de endereço.
   - Relacionamento **1:N** com a tabela **Cargos**: cada colaborador tem um cargo, mas um cargo pode ser atribuído a vários colaboradores.
   - Chave estrangeira: `cargo_id` que referencia o cargo do colaborador.

2. **Cargos**:
   - Armazena diferentes cargos na empresa, com um nome e descrição.
   - Relacionamento **1:N** com a tabela **Colaboradores**: um cargo pode ser atribuído a vários colaboradores, mas cada colaborador só pode ter um cargo.

3. **Projetos**:
   - Armazena informações de projetos, como nome, descrição, datas de início e término, e status (em andamento, concluído, cancelado).
   - Relacionamento **N:N** com a tabela **Colaboradores**: um projeto pode ter vários colaboradores, e um colaborador pode participar de vários projetos.
   - A relação **N:N** é gerenciada através da tabela intermediária **Colaboradores_Projetos**.

4. **Colaboradores_Projetos**:
   - Tabela intermediária que armazena a relação entre colaboradores e projetos.
   - Inclui as chaves estrangeiras `colaborador_id` e `projeto_id` que referenciam **Colaboradores** e **Projetos**, respectivamente.
   - Contém um campo `funcao`, que descreve a função do colaborador em um projeto específico.
   - Define a relação **N:N** entre **Colaboradores** e **Projetos**.

5. **Notificacoes**:
   - Armazena notificações enviadas aos colaboradores, como notificações de novo cadastro, demissão, atribuição a projeto, e aprovações pendentes.
   - Inclui campos como `mensagem`, `data_envio`, e `status` (lida ou não lida).
   - Relacionamento **1:N** com **Colaboradores**: cada colaborador pode receber várias notificações, mas uma notificação está associada a um único colaborador.

6. **Aprovacoes**:
   - Armazena solicitações de aprovação, com relação opcional a um projeto (`projeto_id` pode ser nulo).
   - Inclui o status da aprovação (pendente, aprovado, rejeitado), datas de solicitação e aprovação.
   - Relacionamento **1:N** com **Colaboradores**: cada aprovação está associada a um colaborador, mas um colaborador pode ter várias solicitações de aprovação.

7. **Relatorio_Projetos_Colaboradores**:
   - Armazena relatórios sobre projetos e colaboradores, com informações como data de geração, função do colaborador no projeto, e status do projeto.
   - Relacionamento **1:N** com **Projetos** e **Colaboradores**: cada entrada do relatório está associada a um projeto específico e um colaborador específico.

### Relacionamentos

#### Resumo dos Relacionamentos:

1. **Colaboradores e Cargos**: Relação **1:N** (um cargo pode ser associado a vários colaboradores).
2. **Colaboradores e Projetos**: Relação **N:N**, gerenciada pela tabela intermediária **Colaboradores_Projetos**.
3. **Colaboradores e Notificacoes**: Relação **1:N** (um colaborador pode ter várias notificações).
4. **Colaboradores e Aprovacoes**: Relação **1:N** (um colaborador pode ter várias solicitações de aprovação).
5. **Relatorio_Projetos_Colaboradores**: Relaciona **Projetos** e **Colaboradores** de maneira **1:N** com dados adicionais sobre o status e função.

### Como Seria em um Diagrama de Atividades

Agora, vamos ver como esses relacionamentos se traduziriam em um diagrama de atividades.

### Exemplo de Cenário: Cadastro de Colaboradores

1. **Início do Processo**:

   - O **RH** acessa o sistema e seleciona a opção de "Cadastrar Colaborador".

2. **Preenchimento de Dados**:

   - O sistema exibe um formulário para o RH

      preencher todas as informações necessárias sobre o colaborador, incluindo:

     - Dados pessoais: `nome`, `cpf`, `data_nascimento`, `email`, `telefone`, `celular`, `estado_civil`, `nacionalidade`.
     - Dados de trabalho: `cargo`, `salario`, `data_admissao`, `status` (definido como "Ativo" por padrão).
     - Endereço: `endereco_rua`, `endereco_numero`, `endereco_complemento`, `endereco_bairro`, `endereco_cidade`, `endereco_estado`, `endereco_cep`.
     - Observações adicionais, se houver.

3. **Validação dos Dados**:

   - Após o preenchimento do formulário, o sistema realiza uma série de validações:
     - Validação do `cpf` para garantir que não esteja duplicado.
     - Verificação do formato dos dados (ex.: formato de email, telefone).
     - Validação da integridade dos dados (ex.: se o cargo selecionado existe na tabela **Cargos**).
     - Validação de dados obrigatórios (ex.: campos como `nome`, `cpf`, `email`, `data_admissao` e `cargo` devem ser preenchidos).

4. **Criação do Registro do Colaborador**:

   - Se os dados forem validados com sucesso, o sistema insere as informações do colaborador na tabela Colaboradores:
     - Define um `id` único para o novo colaborador.
     - Atribui o `cargo_id` para associar o colaborador a um cargo específico (chave estrangeira para a tabela **Cargos**).
     - Atribui a `data_cadastro` com a data atual automaticamente.

5. **Notificação de Novo Cadastro**:

   - Após inserir o colaborador na tabela Colaboradores, o sistema cria uma entrada na tabela Notificacoes para registrar o evento:
     - Cria um registro com `tipo` como "Novo Cadastro".
     - Preenche o `mensagem` com detalhes do cadastro.
     - Define a `data_envio` com a data atual.
     - Define o `status` da notificação como "Nao Lida".

6. **Confirmação para o RH**:

   - O sistema exibe uma mensagem de confirmação ao **RH** de que o colaborador foi cadastrado com sucesso.
   - Opcionalmente, permite que o RH envie uma notificação ou email para o novo colaborador com instruções adicionais.

7. **Finalização do Processo**:

   - O processo de cadastro do colaborador é finalizado.

#### Exemplo de Cenário: "Gerenciar Projetos e Atribuir Colaboradores"

1. **RH** acessa o sistema e escolhe a opção "Gerenciar Projetos".
2. O **Sistema** exibe a lista de projetos e as opções para visualizar, criar, ou editar um projeto.
3. O **RH** escolhe um projeto e seleciona a opção de "Atribuir Colaboradores".
4. O **Sistema** exibe uma lista de colaboradores disponíveis e suas funções possíveis.
5. O **RH** seleciona os colaboradores e define suas funções específicas no projeto.
6. O **Sistema** cria entradas na tabela **Colaboradores_Projetos**, salvando as associações entre os colaboradores e o projeto, e grava as informações de função.
7. **Notificação**:
   - O sistema cria uma nova entrada na tabela **Notificacoes** para cada colaborador, informando sobre a atribuição ao projeto.
8. **Sistema** exibe uma mensagem de sucesso.

#### Exemplo de Cenário: "Demitir Colaborador"

1. **RH** escolhe a opção "Gerenciar Colaboradores" no sistema.
2. O **RH** seleciona o colaborador a ser demitido e escolhe a opção "Demitir".
3. O **Sistema** solicita a confirmação e, após confirmação, altera o `status` do colaborador para "Inativo" na tabela **Colaboradores**.
4. O **Sistema** atualiza a **Colaboradores_Projetos** removendo o colaborador dos projetos atribuídos.
5. O **Sistema** cria uma entrada na tabela **Notificacoes** para informar o colaborador sobre a demissão.
6. O **Sistema** exibe uma mensagem de sucesso para o **RH**.

#### Exemplo de Cenário: "Gerar Relatório de Colaboradores por Projeto"

1. **RH** acessa o sistema e escolhe a opção "Relatórios".
2. O **RH** define os filtros do relatório, como período, cargo, ou status do projeto.
3. O **Sistema** consulta a tabela **Relatorio_Projetos_Colaboradores** aplicando os filtros selecionados.
4. O **Sistema** gera o relatório com os dados e exibe ao **RH**.
5. O **RH** pode visualizar ou exportar o relatório em formatos como PDF ou Excel.

### Visualização Resumida

Em resumo, as relações entre as tabelas no diagrama de atividades mostram como o sistema interage com o banco de dados para realizar operações, como atribuição de colaboradores a projetos, demissão de colaboradores, e geração de relatórios. Cada ação do RH desencadeia interações que manipulam dados nas tabelas relacionadas, como **Colaboradores_Projetos** para relacionamentos N:N, e **Notificacoes** para alertas e confirmações.


---

### Vídeo descritivo:

[![image](https://github.com/user-attachments/assets/ab361a5e-60b2-4add-a49b-38e47ce546ae)](https://youtu.be/ZxqqIqoLFp8)