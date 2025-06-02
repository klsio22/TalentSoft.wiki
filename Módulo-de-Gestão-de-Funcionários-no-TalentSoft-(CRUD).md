# Módulo de Gestão de Funcionários no TalentSoft

## Informações da Entrega

### Descrição Geral
O módulo de **Gestão de Funcionários** implementa operações CRUD (Create, Read, Update, Delete) completas para gerenciar funcionários no sistema **TalentSoft**. A funcionalidade foi desenvolvida seguindo o padrão MVC, com rotas RESTful e validações robustas para garantir a integridade dos dados.

### Link para PR
[PR #42 - Implementação do Módulo de Gestão de Funcionários](https://github.com/klsio22/TalentSoft/tree/feature/new-crud-system)

### Populate de Dados de Acesso
Para rodar o populate, basta seguir o modelo do `README` atual da aplicação. O repositório pode ser acessado no seguinte link:
- **Repositório**: [TalentSoft - Feature New CRUD System](https://github.com/klsio22/TalentSoft/tree/feature/new-crud-system)

---

## Apresentação da Funcionalidade

O módulo de **Gestão de Funcionários** é um componente essencial do sistema **TalentSoft**, projetado para gerenciar de forma eficiente o ciclo de vida completo dos colaboradores na organização. Ele permite que administradores e profissionais de RH realizem todas as operações necessárias relacionadas ao cadastro e gerenciamento de funcionários.

A gestão centralizada de funcionários facilita processos administrativos, garante a integridade dos dados e fornece informações atualizadas para tomadas de decisão. A implementação inclui validações abrangentes e uma interface amigável.

---

## Funcionalidades Principais

### Operações CRUD
O módulo suporta todas as operações CRUD necessárias:

- **Cadastro**: Criação de novos registros de funcionários com validações rigorosas.
- **Leitura**: Listagem e visualização detalhada de funcionários cadastrados.
- **Atualização**: Edição de informações existentes com validações específicas.
- **Exclusão**: Remoção segura de registros, preservando a integridade do banco de dados.

---

## Demonstração Prática

### Cadastro de Funcionários
1. Acesse a rota `/employees/create`.
2. Preencha os campos obrigatórios com dados válidos.
3. Envie o formulário.
4. O sistema registra o novo funcionário e exibe a mensagem:  
   **"Funcionário cadastrado com sucesso!"**
5. Redireciona para a lista de funcionários.

> **Nota**: Se os campos obrigatórios não forem preenchidos ou os dados forem inválidos, o sistema exibirá mensagens de erro específicas próximas aos campos correspondentes.

---

### Atualização de Funcionários
1. Acesse a rota `/employees/{id}/edit`.
2. Altere os campos desejados com dados válidos.
3. Envie o formulário.
4. O sistema atualiza os dados e exibe a mensagem:  
   **"Funcionário atualizado com sucesso!"**
5. Redireciona para a página de detalhes do funcionário.

---

### Listagem de Funcionários
1. Acesse a rota `/employees`.
2. Visualize todos os funcionários cadastrados em uma tabela com filtros avançados:
   - Busca por nome/email.
   - Filtragem por cargo e status.
3. Cada registro possui botões para visualizar, editar ou excluir.

---

### Exclusão de Funcionários
1. Na listagem de funcionários, clique no botão **"Excluir"**.
2. Confirme a exclusão no modal exibido.
3. O sistema remove o funcionário e suas credenciais, exibindo a mensagem:  
   **"Funcionário removido com sucesso!"**

> **Nota**: Não é possível excluir o próprio usuário logado. O sistema exibirá uma mensagem de erro apropriada neste caso.

---

## Rotas RESTful

As rotas do módulo seguem o padrão RESTful, garantindo uma API intuitiva e consistente:

| Método HTTP | Rota                     | Descrição                              |
|-------------|--------------------------|----------------------------------------|
| GET         | `/employees`             | Lista todos os funcionários            |
| GET         | `/employees/create`      | Exibe formulário de criação            |
| POST        | `/employees`             | Cria um novo funcionário               |
| GET         | `/employees/{id}`        | Exibe detalhes de um funcionário       |
| GET         | `/employees/{id}/edit`   | Exibe formulário de edição             |
| POST        | `/employees/update`      | Atualiza um funcionário existente      |
| POST        | `/employees/destroy`     | Remove um funcionário                  |

---

## Estrutura do Banco de Dados

O módulo utiliza duas tabelas principais:

### Tabela `Employees`
Armazena todos os dados dos funcionários:
- `id`: Identificador único (PK).
- `name`: Nome completo do funcionário.
- `cpf`: CPF do funcionário (único).
- `email`: Email do funcionário (único).
- `birth_date`: Data de nascimento.
- `role_id`: Referência ao cargo (FK para a tabela Roles).
- `salary`: Salário.
- `hire_date`: Data de contratação.
- `status`: Status do funcionário (Active/Inactive).

### Tabela `UserCredentials`
Armazena as credenciais de acesso:
- `id`: Identificador único (PK).
- `employee_id`: Referência ao funcionário (FK para Employees).
- `password_hash`: Hash da senha.
- `last_updated`: Data da última atualização da senha.