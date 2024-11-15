## Modelo de Dados

![TalentSoft-03](https://github.com/user-attachments/assets/f8bd4d6c-40d9-44d6-bd0d-db28da867e51)

https://dbdiagram.io/d/TalentSoft-6735495be9daa85aca619c5d

### Tabelas e Suas Estruturas

1. **Employees**: 
   - Armazena informações pessoais e de contato de cada colaborador (nome, CPF, email, telefone, etc.).
   - Inclui atributos como data de admissão, status (ativo ou inativo) e detalhes de endereço.
   - Relacionamento **1:N** com a tabela **Roles**: cada colaborador tem um cargo, mas um cargo pode ser atribuído a vários colaboradores.
   - Chave estrangeira: `role_id` que referencia o cargo do colaborador.

2. **Roles**:
   - Armazena diferentes cargos na empresa, com um nome e descrição.
   - Relacionamento **1:N** com a tabela **Employees**: um cargo pode ser atribuído a vários colaboradores, mas cada colaborador só pode ter um cargo.

3. **Projects**:
   - Armazena informações de projetos, como nome, descrição, datas de início e término, e status (em andamento, concluído, cancelado).
   - Relacionamento **N:N** com a tabela **Employees**: um projeto pode ter vários colaboradores, e um colaborador pode participar de vários projetos.
   - A relação **N:N** é gerenciada através da tabela intermediária **Employees_Projects**.

4. **Employees_Projects**:
   - Tabela intermediária que armazena a relação entre colaboradores e projetos.
   - Inclui as chaves estrangeiras `employee_id` e `project_id` que referenciam **Employees** e **Projects**, respectivamente.
   - Contém um campo `function`, que descreve a função do colaborador em um projeto específico.
   - Define a relação **N:N** entre **Employees** e **Projects**.

5. **Notifications**:
   - Armazena notificações enviadas aos colaboradores, como notificações de novo cadastro, demissão, atribuição a projeto e aprovações pendentes.
   - Inclui campos como `message`, `send_date` e `status` (lida ou não lida).
   - Relacionamento **1:N** com **Employees**: cada colaborador pode receber várias notificações, mas uma notificação está associada a um único colaborador.

6. **Approvals**:
   - Armazena solicitações de aprovação, com relação opcional a um projeto (`project_id` pode ser nulo).
   - Inclui o status da aprovação (pendente, aprovado, rejeitado), datas de solicitação e aprovação.
   - Relacionamento **1:N** com **Employees**: cada aprovação está associada a um colaborador, mas um colaborador pode ter várias solicitações de aprovação.

7. **Reports_Projects_Employees**:
   - Armazena relatórios sobre projetos e colaboradores, com informações como data de geração, função do colaborador no projeto e status do projeto.
   - Relacionamento **1:N** com **Projects** e **Employees**: cada entrada do relatório está associada a um projeto específico e um colaborador específico.

---

### Relacionamentos

#### Resumo dos Relacionamentos:

1. **Employees e Roles**: Relação **1:N** (um cargo pode ser associado a vários colaboradores).
2. **Employees e Projects**: Relação **N:N**, gerenciada pela tabela intermediária **Employees_Projects**.
3. **Employees e Notifications**: Relação **1:N** (um colaborador pode ter várias notificações).
4. **Employees e Approvals**: Relação **1:N** (um colaborador pode ter várias solicitações de aprovação).
5. **Reports_Projects_Employees**: Relaciona **Projects** e **Employees** de maneira **1:N** com dados adicionais sobre o status e função.

---

### Como Seria em um Diagrama de Atividades

Agora, vamos ver como esses relacionamentos se traduziriam em um diagrama de atividades.

---

### Exemplo de Cenário: Cadastro de Colaboradores

1. **Início do Processo**:

   - O **RH** acessa o sistema e seleciona a opção de "Cadastrar Colaborador".

2. **Preenchimento de Dados**:

   - O sistema exibe um formulário para o RH preencher todas as informações necessárias sobre o colaborador, incluindo:
     - Dados pessoais: `name`, `cpf`, `birth_date`, `email`, `phone`, `mobile`, `marital_status`, `nationality`.
     - Dados de trabalho: `role`, `salary`, `admission_date`, `status` (definido como "Ativo" por padrão).
     - Endereço: `address_street`, `address_number`, `address_complement`, `address_neighborhood`, `address_city`, `address_state`, `address_zipcode`.
     - Observações adicionais, se houver.

3. **Validação dos Dados**:

   - Após o preenchimento do formulário, o sistema realiza uma série de validações:
     - Validação do `cpf` para garantir que não esteja duplicado.
     - Verificação do formato dos dados (ex.: formato de email, telefone).
     - Validação da integridade dos dados (ex.: se o cargo selecionado existe na tabela **Roles**).
     - Validação de dados obrigatórios (ex.: campos como `name`, `cpf`, `email`, `admission_date` e `role` devem ser preenchidos).

4. **Criação do Registro do Colaborador**:

   - Se os dados forem validados com sucesso, o sistema insere as informações do colaborador na tabela **Employees**:
     - Define um `id` único para o novo colaborador.
     - Atribui o `role_id` para associar o colaborador a um cargo específico (chave estrangeira para a tabela **Roles**).
     - Atribui a `registration_date` com a data atual automaticamente.

5. **Notificação de Novo Cadastro**:

   - Após inserir o colaborador na tabela **Employees**, o sistema cria uma entrada na tabela **Notifications** para registrar o evento:
     - Cria um registro com `type` como "Novo Cadastro".
     - Preenche o `message` com detalhes do cadastro.
     - Define a `send_date` com a data atual.
     - Define o `status` da notificação como "Nao Lida".

6. **Confirmação para o RH**:

   - O sistema exibe uma mensagem de confirmação ao **RH** de que o colaborador foi cadastrado com sucesso.
   - Opcionalmente, permite que o RH envie uma notificação ou email para o novo colaborador com instruções adicionais.

7. **Finalização do Processo**:

   - O processo de cadastro do colaborador é finalizado.

---

### Exemplo de Cenário: "Gerenciar Projetos e Atribuir Colaboradores"

1. **RH** acessa o sistema e escolhe a opção "Gerenciar Projetos".
2. O **Sistema** exibe a lista de projetos e as opções para visualizar, criar ou editar um projeto.
3. O **RH** escolhe um projeto e seleciona a opção de "Atribuir Colaboradores".
4. O **Sistema** exibe uma lista de colaboradores disponíveis e suas funções possíveis.
5. O **RH** seleciona os colaboradores e define suas funções específicas no projeto.
6. O **Sistema** cria entradas na tabela **Employees_Projects**, salvando as associações entre os colaboradores e o projeto, e grava as informações de função.
7. **Notificação**:
   - O sistema cria uma nova entrada na tabela **Notifications** para cada colaborador, informando sobre a atribuição ao projeto.
8. **Sistema** exibe uma mensagem de sucesso.

---

Os demais cenários seguem a mesma estrutura lógica, interagindo com as tabelas **Employees**, **Projects**, **Roles**, **Notifications** e outras. Isso mostra como o sistema organiza os dados e opera sobre os relacionamentos estabelecidos.

---

### Vídeo descritivo:

[![image](https://github.com/user-attachments/assets/ab361a5e-60b2-4add-a49b-38e47ce546ae)](https://youtu.be/ZxqqIqoLFp8)