CAMAAR wiki grupo 10

# Integrantes: 

| Nome | Matrícula |
| :--- | :--- |
| Élvis Corrêa Miranda Júnior | 241038700 |
| Gustavo Alves Dias | 241020779 |
| Pedro Marcinoni Varão Ribeiro Vieira da Rosa | 241002396 |
| Rafael Medeiros de Alencar | 241020760 |
| Leonardo Mileo Moreira Krauss Guimarães | 241032690 |

Sprint 1: 
**Scrum Master:** Rafael Medeiros de Alencar
**Product Owner:** Élvis Corrêa Miranda Júnior

Sprint 2:
**Scrum Master:** Leonardo Mileo Moreira Krauss Guimarães
**Product Owner:** Gustavo Alves Dias

# Funcionalidades e regras de negócio:

### 1) Login:

História de Usuário: 
* Eu como Usuário do sistema;
* Quero acessar o sistema utilizando um e-mail ou matrícula e uma senha já cadastrada;
* A fim de responder formulários ou gerenciar o sistema.

Regras de negócio: 
* Login pode ser feito com e-mail ou matrícula;
* Usuário e senha são obrigatórios;
* Login só funciona para usuário existente com senha correta;
* Usuário importado sem senha definida não pode acessar;
* Em caso de erro, sistema exibe mensagem e permanece na tela de login;
* Em caso de sucesso, usuário é redirecionado para a página inicial.

### 2) Cadastro via SIGAA:

História de Usuário: 
* Eu como Administrador;
* Quero cadastrar participantes de turmas do SIGAA ao importar dados de usuarios novos para o sistema;
* A fim de que eles acessem o sistema CAMAAR.

Regras de negócio:
* Apenas administrador pode importar usuários do SIGAA;
* Usuários importados são cadastrados com senha indefinida;
* Sistema envia e-mail para definição da senha;
* Usuário só pode acessar o sistema após definir a senha;
* Apenas usuários novos devem ser importados/cadastrados.

### 3) Cadastrar senha:

História de Usuário:
* Eu como Usuário;
* Quero definir uma senha para o meu usuário a partir do e-mail do sistema de solicitação de cadastro;
* A fim de acessar o sistema.

Regras de negócio:
* Primeiro acesso do usuário = recebe email para definir a senha;
* Precisa confirmar a senha em dois campos;
* Após definir, redireciona para página de login.

### 4) Redefinir senha:

História de Usuário:
* Eu como Usuário;
* Quero redefinir uma senha para o meu usuário a partir do e-mail recebido após a solicitação da troca de senha;
* A fim de recuperar o meu acesso ao sistema.

Regras de negócio:
* Recebe email com link para redefinir senha depois de solicitar na página de login;
* Senha nova não pode ser igual à ultima senha;
* Precisa confirmar a senha em dois campos;
* Após redefinir, redireciona para página de login.

### 5) Criar template de formulário:

História de Usuário:
* Eu como Administrador;
* Quero criar um template de formulário contendo as questões do formulário;
* A fim de gerar formulários de avaliações para avaliar o desempenho das turmas.

Regras de negócio:
* Apenas usuários autenticados como "Administrador" podem criar templates;
* O título do template é um campo obrigatório (não pode ficar em branco);
* O template deve conter obrigatoriamente pelo menos 1 elemento (questão) adicionado para ser salvo;

### 6) Visualizar dos templates criados:

História de Usuário:
* Eu como Administrador;
* Quero visualizar os templates criados;
* A fim de poder editar e/ou deletar um template que eu criei.

Regras de negócio:
* A listagem de templates deve exibir opções de "Editar" e "Deletar" para cada item.

### 7) Edição e deleção de templates:

História de Usuário:
* Eu como Administrador
* Quero editar e/ou deletar um template que eu criei sem afetar os formulários já criados
* A fim de organizar os templates existentes

Regras de negócio:
* A ação de deleção exige uma etapa de confirmação prévia pelo usuário;
* A ação de edição também exige uma etapa de confirmação prévia pelo usuário;

### 8) Importar dados do SIGAA:

História de Usuário:
* Eu como Administrador;
* Quero importar dados de turmas, matérias e participantes do SIGAA (caso não existam na base de dados atual);
* A fim de alimentar a base de dados do sistema.

Regras de negócio:
* Lê os dados do JSON;
* Checa se os dados novos já estão no sistema;
* Insere os dados não repetidos no sistema.

### 9) Atualizar dados do sistema com dados do SIGAA:

História de Usuário:
* Eu como Administrador;
* Quero atualizar a base de dados já existente com os dados atuais do sigaa;
* A fim de corrigir a base de dados do sistema.

Regras de negócio:
* Lê os dados do JSON;
* Se não estiver no sistema, crie um registro novo e adicione;
* Se estiver, atualize os dados conforme o JSON.

### 10) Criar formulário

História de Usuário:
* Eu como Administrador
* Quero escolher criar um formulário para os docentes ou os dicentes de uma turma
* A fim de avaliar o desempenho de uma matéria

Regras de negócio:
* Apenas Administradores podem criar formulários;
* Deve ser criado a partir de um Template existente;
* Deve ser vinculado a uma turma e direcionado a um público alvo específico (somente docentes ou discentes);
* É obrigatório definir uma data de início e de expiração.


### 11) Visualizar formulários

História de Usuário:
* Eu como Participante de uma turma
* Quero visualizar os formulários não respondidos das turmas em que estou matriculado
* A fim de poder escolher qual irei responder

Regras de negócio:
* O participante só visualiza formulários que estão vinculados às suas turmas e destinados ao seu papel (docente ou discente);
* Apenas formulários dentro da data de validade ficam disponíveis;
* Formulários já respondidos deixam de aparecer na lista de pendentes.

# Story Points:

| Funcionalidade | Responsável | Story Points |
| :--- | :--- | :---: |
| Login | Pedro | 3 |
| Cadastro | Pedro | 2 |
| Cadastrar Senha | Rafael | 3 |
| Redefinir Senha | Rafael | 5 |
| Criar template | Gustavo | 3 |
| Visualizar template | Gustavo | 2 |
| Editar/deletar template | Gustavo | 3 |
| Importar dados do SIGAA | Elvis | 3 |
| Atualizar com dados do SIGAA | Elvis | 8 |
| Criar formulário | Leonardo | 5 |
| Visualizar formulários | Leonardo | 3 |


# Política de Branching: 

O grupo utiliza o modelo **Trunk-Based**. 

* **`main`:** Branch principal do repositório upstream (`EngSwCIC/CAMAAR`), que contém o código estável.
* **`sprint-x`:** Branch criada no fork do grupo especificamente para agrupar as entregas da etapa "x". 
* **Regras de Integração:** 
  1. Cada integrante do grupo faz os commits de suas próprias issues;
  2. Nenhum commit direto é feito na branch principal;
  3. A integração é feita a partir de Pull Requests de branches de curta-duração;
  4. A entrega da Sprint é consolidada através de um único Pull Request abrindo da branch `sprint-x` do fork para a `main` do repositório base, atrelando as Issues correspondentes.