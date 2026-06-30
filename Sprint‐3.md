# CAMAAR Wiki - Grupo 10

# Integrantes

| Nome | Matrícula |
| :--- | :--- |
| Élvis Corrêa Miranda Júnior | 241038700 |
| Gustavo Alves Dias | 241020779 |
| Pedro Marcinoni Varão Ribeiro Vieira da Rosa | 241002396 |
| Rafael Medeiros de Alencar | 241020760 |
| Leonardo Mileo Moreira Krauss Guimarães | 241032690 |

---

# Sprint 3

**Scrum Master:** *Pedro Marcinoni*

**Product Owner:** *Leonardo Mileo*

---

# Objetivo da Sprint

O foco desta sprint foi a melhoria da qualidade interna do sistema por meio de refatorações, ampliação da cobertura de testes, documentação do código e adequação às métricas de qualidade estabelecidas pela disciplina.

As funcionalidades desenvolvidas nas sprints anteriores permaneceram inalteradas em comportamento, sendo realizadas apenas modificações estruturais para facilitar manutenção, legibilidade e confiabilidade do código.

---

# Refatorações Realizadas

Descreva brevemente quais partes do sistema sofreram refatoração.

| Componente | Problema identificado | Refatoração realizada | Benefício obtido |
|------------|----------------------|-----------------------|------------------|
| | | | |
| | | | |
| | | | |

---

# Métricas de Qualidade

## 1. ABC Score (RubyCritic)

Nesta seção serão apresentados os resultados obtidos através da ferramenta RubyCritic, utilizada para medir o ABC Score dos métodos implementados pelo grupo.

Antes das refatorações:

<img width="2560" height="450" alt="1000280671" src="https://github.com/user-attachments/assets/75718e64-e9c8-42ad-8372-c71c31b883a9" />

<img width="2560" height="450" alt="1000280672" src="https://github.com/user-attachments/assets/52f03724-452f-41e9-90d6-c384c24fb2fb" />

Depois das refatorações:

<img width="2560" height="450" alt="1000280673" src="https://github.com/user-attachments/assets/8a7c1473-d4a3-4bd2-9e00-f131c37b6270" />

<img width="2560" height="450" alt="1000280674" src="https://github.com/user-attachments/assets/d2b80e94-918f-46aa-86b8-be043fd92041" />

### Tabela

| Classe | Método | ABC Antes | ABC Depois | Situação |
|--------|--------|----------:|-----------:|----------|
| `SigaaImporter` | Classe | F (326.93) | D (204.80) | **Melhorou** |
| `UsuariosController` | Classe | F (164.61) | F (164.61) | Manteve |
| `AdminController` | Classe | D (192.56) | C (136.93) | **Melhorou** |
| `TemplatesController` | Classe | D (92.36) | C (81.47) | **Melhorou** |
| `RedefinicaoSenhasController` | Classe | D (58.39) | B (58.39) | **Melhorou** |
| `CampoFormsController` | Classe | F (53.58) | F (53.58) | Manteve |
| `CamposController` | Classe | F (53.58) | F (53.58) | Manteve |
| `CursosController` | Classe | F (53.58) | F (53.58) | Manteve |
| `DepartamentosController` | Classe | F (53.58) | F (53.58) | Manteve |
| `DiscentesController` | Classe | F (53.58) | F (53.58) | Manteve |
| `DisciplinasController` | Classe | F (53.58) | F (53.58) | Manteve |
| `DocentesController` | Classe | F (53.58) | F (53.58) | Manteve |

> **Observação:** Embora fosse possível reduzir ainda mais a complexidade dos controllers por meio da extração de lógica para novos serviços, concerns ou classes auxiliares, essa abordagem não foi adotada. Essa refatoração resultaria em um aumento da fragmentação da lógica da aplicação, introduzindo outro tipo de débito técnico relacionado à sobreengenharia e ao excesso de indireções. Dessa forma, optou-se por manter a lógica coesa nos controllers, realizando apenas as refatorações necessárias para eliminar os code smells identificados sem comprometer a manutenibilidade do projeto.


### Mudanças realizadas
Novo arquivo: app/controllers/concerns/admin_autenticavel.rb
- Extrai o método set_admin duplicado entre AdminController e TemplatesController para um concern compartilhado — corrige o smell DuplicateCode
app/controllers/admin_controller.rb
- DuplicateCode com TemplatesController: usa include AdminAutenticavel e remove set_admin local
- ControlParameter em processar_sincronizacao: substitui case acao when "importar"/"atualizar" por SINCRONIZACAO_HANDLERS (hash de lambdas), eliminando o controle por parâmetro
- ControlParameter em processar_resultado (3 ocorrências): substitui os 3 if acao == "importar" por MENSAGENS_SINCRONIZACAO (hash de mensagens indexado pela ação)
- DuplicateMethodCall em processar_resultado: atribui admin_gerenciamento_path(@admin) à variável gerenciamento usada em todos os branches
- VeryHighComplexity/NestedIterators/TooManyStatements em enviar_formularios: extrai processar_envio_formularios, criar_formulario_para_turma e copiar_elemento — o iterador duplo elementos.each { campos.each } some do método público
- DuplicateMethodCall em exportar_csv: atribui @formulario.turma à variável local turma e extrai definir_headers_csv
app/controllers/templates_controller.rb
- DuplicateCode com AdminController: usa include AdminAutenticavel e remove set_admin duplicado
app/services/sigaa_importer.rb
- UncommunicativeVariableName (6 ocorrências): renomeia d → departamento/dep/discente, c → curso, t → turma, dct → docente
- DuplicateCode (padrão docente/discente): extrai add_membro_to_turma(membro, turma, counters) que unifica os dois padrões if already_in_turma? ... counters[:ignored]... else ... << turma ... counters[:created]; remove docente_already_in_turma? e discente_already_in_turma?
- RepeatedConditional (nome.blank? + nome.parameterize.upcase.first 3 vezes): extrai codigo_de_nome(nome, max_length)
- DataClump (member_hash, turma passados a 4 métodos): introduz MemberEntry = Struct.new(:member_hash, :turma) — os 4 métodos agora recebem um único entry
- DuplicateMethodCall em build_import_result: atribui counters[:created] à variável created
- Merge de parse_classes_json/parse_members_json: fundem-se em parse_json(path) — elimina método duplicado idêntico

### Análise

*## Análise Final

As refatorações realizadas tiveram como principal objetivo reduzir os *code smells* identificados pela ferramenta de análise estática, preservando o comportamento funcional da aplicação e aumentando sua manutenibilidade. De modo geral, os resultados demonstram uma melhora significativa na qualidade estrutural dos principais componentes do sistema.

O **SigaaImporter** apresentou a evolução mais expressiva, passando da classificação **F** para **D**. Essa melhora foi obtida principalmente pela eliminação de código duplicado, padronização da lógica de importação de membros, substituição de variáveis com nomes pouco descritivos, remoção de *data clumps* e unificação de métodos equivalentes. Apesar de ainda possuir alta complexidade, o serviço tornou-se mais modular, legível e de manutenção mais simples.

Nos **controllers** refatorados também foram observadas melhorias importantes. O **AdminController** evoluiu de **D** para **C**, enquanto o **TemplatesController** passou de **D** para **C** e o **RedefinicaoSenhasController** de **D** para **B**. Essas melhorias foram consequência da remoção de código duplicado, eliminação de *control parameters*, redução de chamadas duplicadas de métodos e extração de trechos complexos para métodos auxiliares, diminuindo a complexidade dos métodos públicos.

Além disso, a cobertura de testes foi mantida ou ampliada durante todo o processo de refatoração. Destaca-se que o **Template** passou de **83,33%** para **100%** de cobertura entre as *models*, enquanto diversos *controllers* anteriormente com cobertura parcial passaram a atingir **100%**, garantindo maior confiabilidade para as alterações realizadas.

Embora alguns componentes permaneçam classificados como **F**, isso não significa necessariamente baixa qualidade do código produzido nesta etapa. Em diversos casos, essas classes pertencem a partes da aplicação que extrapolam o escopo das refatorações realizadas ou exigiriam alterações arquiteturais significativamente maiores para reduzir sua complexidade.

Por fim, optou-se por **não desacoplar ainda mais os controllers** em novos serviços, *concerns* ou classes auxiliares apenas para reduzir métricas de complexidade. Apesar de essa abordagem melhorar determinados indicadores da ferramenta, ela introduziria outro tipo de débito técnico, aumentando a fragmentação da lógica de negócio, a quantidade de indireções e a sobreengenharia da solução. Dessa forma, buscou-se um equilíbrio entre redução dos *code smells*, legibilidade e facilidade de manutenção, priorizando refatorações que efetivamente agregassem valor ao projeto sem comprometer sua arquitetura.*

---

## 2. Cobertura de Testes (SimpleCov)

A cobertura de testes foi analisada utilizando a ferramenta SimpleCov.

O objetivo estabelecido pela disciplina é obter cobertura superior a **90%** para os controllers e models implementados pelo grupo.

Controllers:
<img width="2560" height="450" alt="1000280690" src="https://github.com/user-attachments/assets/30135287-4983-41f9-8630-03b9e86dbf27" />

Models:
<img width="2560" height="450" alt="1000280691" src="https://github.com/user-attachments/assets/4b736188-2386-4593-bcbc-f85276ed3f0c" />


Cobertura RSPEC

## Cobertura dos testes – Models

| Model | Antes | Depois |
|-------|------:|-------:|
| `app/models/template.rb` | 83.33% | **100.00%** |
| `app/models/usuario.rb` | 97.50% | 97.50% |
| `app/models/administrador.rb` | 100.00% | 100.00% |
| `app/models/application_record.rb` | 100.00% | 100.00% |
| `app/models/campo.rb` | 100.00% | 100.00% |
| `app/models/campo_form.rb` | 100.00% | 100.00% |
| `app/models/curso.rb` | 100.00% | 100.00% |
| `app/models/departamento.rb` | 100.00% | 100.00% |
| `app/models/discente.rb` | 100.00% | 100.00% |
| `app/models/disciplina.rb` | 100.00% | 100.00% |
| `app/models/docente.rb` | 100.00% | 100.00% |
| `app/models/elemento.rb` | 100.00% | 100.00% |
| `app/models/elemento_form.rb` | 100.00% | 100.00% |
| `app/models/formulario.rb` | 100.00% | 100.00% |
| `app/models/resposta_elem.rb` | 100.00% | 100.00% |
| `app/models/resposta_form.rb` | 100.00% | 100.00% |
| `app/models/turma.rb` | 100.00% | 100.00% |

## Cobertura dos testes – Controllers

| Controller | Antes | Depois |
|------------|------:|-------:|
| `app/controllers/formularios_controller.rb` | 58.82% | **100.00%** |
| `app/controllers/usuarios_controller.rb` | 72.60% | **95.89%** |
| `app/controllers/definicao_senhas_controller.rb` | 82.14% | **100.00%** |
| `app/controllers/redefinicao_senhas_controller.rb` | 87.50% | **100.00%** |
| `app/controllers/templates_controller.rb` | 92.00% | 92.00% |
| `app/controllers/admin_controller.rb` | 92.86% | 92.86% |
| `app/controllers/application_controller.rb` | 100.00% | 100.00% |
| `app/controllers/home_controller.rb` | 100.00% | 100.00% |
| `app/controllers/sessions_controller.rb` | 100.00% | 100.00% |



### Análise

*(Adicionar comentários sobre os resultados.)*

---

## 3. Happy Path e Sad Path

Foram implementados testes contemplando tanto os fluxos de sucesso (Happy Path) quanto os fluxos de erro (Sad Path), garantindo o correto funcionamento das funcionalidades após as refatorações.

### Funcionalidades testadas

| Funcionalidade | Happy Path | Sad Path |
|---------------|------------|----------|
| Login | ✅ | ✅ |
| Cadastro | ✅ | ✅ |
| Cadastrar Senha | ✅ | ✅ |
| Redefinir Senha | ✅ | ✅ |
| Criar Template | ✅ | ✅ |
| Visualizar Template | ✅ | ✅ |
| Editar/Deletar Template | ✅ | ✅ |
| Importar Dados do SIGAA | ✅ | ✅ |
| Atualizar Dados do SIGAA | ✅ | ✅ |
| Criar Formulário | ✅ | ✅ |
| Visualizar Formulários | ✅ | ✅ |

### Observações

*(Adicionar comentários caso necessário.)*

---

## 4. Documentação (RDoc)

Foi realizada a documentação dos métodos desenvolvidos pelo grupo utilizando o padrão RDoc.

Cada método documentado contém:

- Uma breve descrição do método;
- Os parâmetros recebidos (quando houver);
- O valor retornado;
- Os possíveis efeitos colaterais (alterações no banco de dados, redirecionamentos etc.).

Antes:

<img width="335" height="203" alt="1000280682 (1)" src="https://github.com/user-attachments/assets/6a77a35d-7709-4c64-892e-a8065425d5b5" />

Depois:

<img width="348" height="233" alt="1000280683 (1)" src="https://github.com/user-attachments/assets/e78bf332-403e-4af2-aa3b-a2ddbd1bc9b4" />


### Estatísticas

| Métrica | Valor |
|---------|-------|
| Métodos documentados | |
| Arquivos documentados | |

### Observações

*(Adicionar informações relevantes.)*

---

# Comparação Antes × Depois da Refatoração

| Métrica | Antes | Depois |
|---------|-------|---------|
| Maior ABC Score | | |
| Cobertura dos testes | | |
| Métodos documentados | | |

---

# Principais Melhorias Obtidas

- *(Adicionar item.)*
- *(Adicionar item.)*
- *(Adicionar item.)*

---

# Dificuldades Encontradas

Descrever os principais desafios enfrentados durante a sprint.

Exemplos:

- Refatorar o código sem alterar o comportamento esperado das funcionalidades;
- Aumentar a cobertura dos testes;
- Documentar todos os métodos utilizando RDoc;
- Compatibilidade das ferramentas de análise com a versão atual do Ruby.

---

# Observação

Conforme orientação da monitoria da disciplina, **a análise da Complexidade Ciclomática utilizando a gema Saikuro não foi realizada**, devido à incompatibilidade da ferramenta com a versão atual do Ruby utilizada pelo projeto. Dessa forma, o item correspondente foi desconsiderado nesta entrega.

---

# Conclusão

Descrever os principais resultados obtidos durante a sprint, destacando as melhorias na qualidade do código, na cobertura dos testes, na documentação e na manutenção do comportamento esperado do sistema após as refatorações.