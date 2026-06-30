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

## Refatorações Realizadas

| Componente | Problema identificado | Refatoração realizada | Benefício obtido |
|------------|----------------------|-----------------------|------------------|
| `DefinicaoSenhasController` | A action `update` concentrava toda a lógica de validação de token, validação de senhas, persistência e tratamento de erros em um único método, apresentando alta complexidade ciclomática e repetição de código. | Extração dos métodos `redirecionar_token_invalido`, `render_erro_senha`, `senhas_iguais?`, `senha_valida?` e `atribuir_nova_senha`; adoção de *guard clauses*; centralização do tratamento de erros em `render_erro_senha`, eliminando duplicações. | Redução da complexidade, eliminação de código duplicado, aumento da legibilidade e facilidade de manutenção, além de melhoria da avaliação no RubyCritic. |
| `SigaaImporter` | Classe excessivamente extensa, com métodos monolíticos, múltiplas responsabilidades, duplicação de lógica, variáveis pouco descritivas e baixa modularidade. | Conversão dos métodos de classe para métodos de instância; extração de métodos especializados (`find_or_create_departamento`, `find_or_create_curso`, `lookup_turma`, `import_classes_into`, `find_or_create_disciplina`, `find_or_create_turma`, `update_classes_from`, `import_members_into`, `find_or_create_docente`, `find_or_create_discente`, `update_members_from`, `update_docente` e `update_discentes`); criação das constantes `DEFAULT_DEP_CODIGO` e `DEFAULT_DEP_NOME`; extração de `build_import_result`; substituição de `find_or_create_by` por `find_or_create_by!`; renomeação de variáveis para nomes descritivos; criação do método `add_membro_to_turma`; extração de `codigo_de_nome`; criação da estrutura `MemberEntry`; unificação de `parse_classes_json` e `parse_members_json` em `parse_json`. | Redução significativa da complexidade, eliminação de duplicações, aumento da coesão, melhoria da modularidade, maior legibilidade e evolução da classificação de **F** para **D** no RubyCritic. |
| `AdminController` | Código duplicado em relação ao `TemplatesController`, presença de *control parameters*, chamadas repetidas de métodos e métodos públicos excessivamente longos. | Inclusão do concern `AdminAutenticavel`; substituição do `case` de sincronização por `SINCRONIZACAO_HANDLERS`; substituição de condicionais por `MENSAGENS_SINCRONIZACAO`; extração dos métodos `processar_envio_formularios`, `criar_formulario_para_turma`, `copiar_elemento` e `definir_headers_csv`; reutilização de variáveis locais para eliminar chamadas repetidas. | Redução da duplicação de código, simplificação do fluxo de execução, diminuição da complexidade dos métodos e melhoria da classificação de **D** para **C** no RubyCritic. |
| `TemplatesController` | Duplicação do método `set_admin` existente no `AdminController`. | Inclusão do concern `AdminAutenticavel` e remoção da implementação duplicada de `set_admin`. | Centralização da lógica de autenticação administrativa, eliminação de duplicação e melhoria da manutenção do código. |
| `AdminAutenticavel` (novo concern) | Lógica de autenticação administrativa repetida em diferentes controllers. | Criação de um concern compartilhado contendo a implementação do método `set_admin`, reutilizado pelos controllers administrativos. | Reutilização de código, redução de duplicação e maior facilidade para futuras manutenções. |
| `UsuariosController` | Apesar de permanecer com alta complexidade devido à quantidade de funcionalidades, havia necessidade de ampliar a confiabilidade do componente. | Ampliação da cobertura de testes automatizados sem alterações arquiteturais significativas no controller. | Cobertura de testes aumentada de **72,60%** para **95,89%**, mantendo estabilidade e comportamento funcional. |
| Models | A model `Template` apresentava cobertura de testes inferior à meta estabelecida pela disciplina. | Implementação de novos testes unitários cobrindo cenários anteriormente não testados. | Cobertura da model `Template` aumentada de **83,33%** para **100%**, fazendo com que praticamente todas as models do grupo atingissem cobertura máxima. |
| Testes (RSpec/SimpleCov) | Diversos controllers possuíam cobertura inferior ao mínimo exigido pela disciplina. | Implementação de novos testes de **Happy Path** e **Sad Path** para controllers e models, cobrindo cenários de sucesso e falha. | Todos os controllers desenvolvidos pelo grupo passaram a apresentar cobertura superior a **90%**, sendo a maioria com **100%** de cobertura. |
| Documentação (RDoc) | Grande quantidade de classes e métodos implementados pelo grupo não possuía documentação. | Documentação das classes e métodos utilizando o padrão RDoc, incluindo descrição, parâmetros, retorno e efeitos colaterais quando aplicável. | Cobertura da documentação aumentada de **42,23%** para **71,37%**, reduzindo significativamente a quantidade de elementos não documentados e facilitando futuras manutenções. |
```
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



## Análise das Métricas do RubyCritic

As refatorações realizadas tiveram como principal objetivo reduzir os *code smells* apontados pelo RubyCritic, melhorando a organização interna do código sem alterar seu comportamento funcional. A estratégia adotada priorizou a extração de responsabilidades, eliminação de duplicações, redução da complexidade dos métodos e aumento da legibilidade.

### Comparativo

| Classe | Rating Antes | Rating Depois | Situação |
|--------|:------------:|:-------------:|----------|
| `SigaaImporter` | **F (326.93)** | **D (204.80)** | **Melhorou** |
| `UsuariosController` | **F (164.61)** | **F (164.61)** | Manteve |
| `AdminController` | **D (192.56)** | **C (136.93)** | **Melhorou** |
| `TemplatesController` | **D (92.36)** | **C (81.47)** | **Melhorou** |
| `RedefinicaoSenhasController` | **D (58.39)** | **B (58.39)** | **Melhorou** |
| `CampoFormsController` | **F (53.58)** | **F (53.58)** | Manteve |
| `CamposController` | **F (53.58)** | **F (53.58)** | Manteve |
| `CursosController` | **F (53.58)** | **F (53.58)** | Manteve |
| `DepartamentosController` | **F (53.58)** | **F (53.58)** | Manteve |
| `DiscentesController` | **F (53.58)** | **F (53.58)** | Manteve |
| `DisciplinasController` | **F (53.58)** | **F (53.58)** | Manteve |
| `DocentesController` | **F (53.58)** | **F (53.58)** | Manteve |

### Principais melhorias realizadas

As mudanças implementadas atacaram diretamente os problemas de maior impacto identificados pelo RubyCritic.

#### `DefinicaoSenhasController`

A action `update`, anteriormente concentrando toda a lógica de validação de token, verificação de senha, persistência e tratamento de erros em um único método, foi completamente reorganizada.

As principais melhorias foram:

- Extração dos métodos privados:
  - `redirecionar_token_invalido`
  - `render_erro_senha`
  - `senhas_iguais?`
  - `senha_valida?`
  - `atribuir_nova_senha`
- Eliminação de código duplicado por meio da centralização da renderização de mensagens de erro em `render_erro_senha`.
- Substituição de diversos blocos `if/else` aninhados por **guard clauses**, tornando o fluxo principal linear e significativamente mais legível.
- Redução da complexidade ciclomática da action `update`, principal fator apontado pelo RubyCritic.

Essas alterações contribuíram diretamente para a melhora da avaliação do **RedefinicaoSenhasController**, que evoluiu da classificação **D** para **B**.

---

#### `SigaaImporter`

O `SigaaImporter` recebeu a refatoração mais extensa dentre os componentes analisados.

A classe deixou de utilizar métodos de classe monolíticos (`self.import_from_files` e `self.update_from_files`) para utilizar uma instância com estado próprio, permitindo separar responsabilidades e reduzir significativamente a complexidade dos métodos principais.

As principais mudanças incluem:

- Conversão dos métodos de classe em métodos de instância, permitindo encapsular estado e facilitar futuras extensões.
- Extração de diversas responsabilidades em métodos menores e especializados, como:
  - `find_or_create_departamento`
  - `find_or_create_curso`
  - `lookup_turma`
  - `import_classes_into`
  - `find_or_create_disciplina`
  - `find_or_create_turma`
  - `update_classes_from`
  - `import_members_into`
  - `find_or_create_docente`
  - `find_or_create_discente`
  - `update_members_from`
  - `update_docente`
  - `update_discentes`
- Remoção de lógica duplicada por meio dos métodos auxiliares:
  - `docente_already_in_turma?`
  - `discente_already_in_turma?`
  - `build_import_result`
- Substituição de literais espalhados pelo código por constantes nomeadas (`DEFAULT_DEP_CODIGO` e `DEFAULT_DEP_NOME`).
- Utilização de `find_or_create_by!`, tornando falhas explícitas e compatíveis com o tratamento de exceções já existente.
- Preservação completa das regras de negócio e das mensagens retornadas, caracterizando uma **refatoração pura**, sem alterações funcionais.

Como resultado, o `SigaaImporter` evoluiu da classificação **F** para **D**, apresentando uma redução expressiva na complexidade estrutural e maior modularização do código.

### Considerações finais

Além dessas refatorações, também foram aplicadas melhorias no `AdminController` e no `TemplatesController`, como a extração do concern `AdminAutenticavel`, eliminação de *Duplicate Code*, substituição de *Control Parameters* por estruturas de despacho (`Hash` de lambdas) e divisão de métodos excessivamente longos em responsabilidades menores.

Embora fosse possível reduzir ainda mais a complexidade dos controllers por meio da criação de novos serviços, *concerns* ou classes auxiliares, essa abordagem não foi adotada. Tal estratégia diminuiria algumas métricas do RubyCritic, porém aumentaria a fragmentação da lógica de negócio e introduziria outro tipo de débito técnico relacionado à sobreengenharia e ao excesso de indireções.

Dessa forma, buscou-se um equilíbrio entre melhoria das métricas, legibilidade, coesão e facilidade de manutenção, realizando apenas as refatorações que efetivamente agregaram qualidade ao código sem comprometer sua arquitetura.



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

*Como visto, o projeto se adequa as métricas previstas pela disciplina.*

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


## Análise das Métricas de Documentação

A documentação do projeto apresentou uma evolução significativa após as modificações realizadas. O percentual de elementos documentados passou de **42,23%** para **71,37%**, representando um aumento de aproximadamente **29 pontos percentuais** (crescimento relativo de cerca de **69%** na cobertura da documentação).

### Comparativo

| Métrica | Antes | Depois | Variação |
|---------|-------:|--------:|---------:|
| Arquivos | 3676 | 3706 | +30 |
| Classes | 64 (64 não documentadas) | 64 (26 não documentadas) | **38 classes documentadas** |
| Módulos | 18 (18 não documentados) | 18 (18 não documentados) | Sem alteração |
| Constantes | 3 (3 não documentadas) | 5 (5 não documentadas) | +2 constantes |
| Atributos | 2 (2 não documentados) | 2 (2 não documentados) | Sem alteração |
| Métodos | 164 (58 não documentados) | 166 (22 não documentados) | **36 métodos documentados** |
| Total de elementos | 251 | 255 | +4 |
| Elementos não documentados | 145 | 73 | **-72 elementos** |
| Cobertura da documentação | **42,23%** | **71,37%** | **+29,14 p.p.** |

### Considerações

Os resultados demonstram que houve um esforço consistente para documentar o código desenvolvido pelo grupo. O principal avanço ocorreu na documentação de **classes** e **métodos**, reduzindo pela metade a quantidade de elementos sem documentação (de **145** para **73**).

Apesar da melhoria expressiva, ainda existem oportunidades de evolução, especialmente na documentação dos **módulos**, **atributos** e **constantes**, que permanecem integralmente sem documentação. Entretanto, considerando o aumento substancial da cobertura geral, conclui-se que o projeto tornou-se significativamente mais compreensível e mais fácil de manter por futuros desenvolvedores.

---

# Comparação Antes × Depois da Refatoração

# Comparação Antes × Depois da Refatoração

| Métrica | Antes | Depois |
|---------|-------:|--------:|
| Maior complexidade (RubyCritic) | **326.93 (SigaaImporter)** | **204.80 (SigaaImporter)** |
| Cobertura dos testes (Controllers) | Até **92,86%** (alguns abaixo de 60%) | Todos acima de **90%**, maioria em **100%** |
| Cobertura dos testes (Models) | `Template`: **83,33%** | Todos os *models* em **100%** (exceto `Usuario`: 97,50%) |
| Cobertura da documentação | **42,23%** | **71,37%** |
| Métodos documentados | 106 de 164 | 144 de 166 |
---

# Principais Melhorias Obtidas

- Redução da complexidade e da quantidade de *code smells* identificados pelo RubyCritic por meio de refatorações estruturais.
- Ampliação da cobertura de testes dos *controllers* e *models*, garantindo conformidade com as métricas definidas pela disciplina.
- Aumento significativo da documentação do código utilizando RDoc, tornando o projeto mais compreensível e de manutenção mais simples.

---

# Dificuldades Encontradas

# Dificuldades Encontradas

Durante a sprint foram encontrados alguns desafios importantes:

- Refatorar classes e métodos extensos preservando integralmente o comportamento funcional do sistema.
- Encontrar um equilíbrio entre redução das métricas de complexidade e manutenção de uma arquitetura coesa, evitando introduzir sobreengenharia apenas para melhorar indicadores de ferramentas.
- Elaborar testes que cobrissem tanto os fluxos de sucesso (*Happy Path*) quanto os fluxos de erro (*Sad Path*), elevando a cobertura sem gerar testes redundantes.
- Documentar métodos legados e recém-refatorados seguindo o padrão RDoc, garantindo consistência na documentação do projeto.
---

# Observação

Conforme orientação da monitoria da disciplina, **a análise da Complexidade Ciclomática utilizando a gema Saikuro não foi realizada**, devido à incompatibilidade da ferramenta com a versão atual do Ruby utilizada pelo projeto. Dessa forma, o item correspondente foi desconsiderado nesta entrega.

---

# Conclusão

# Conclusão

A Sprint 3 atingiu seus objetivos de melhoria da qualidade interna do sistema. As refatorações reduziram significativamente a complexidade dos principais componentes, eliminaram diversos *code smells* e aumentaram a modularidade e a legibilidade do código, preservando o comportamento funcional da aplicação.

Também foram obtidos avanços expressivos na cobertura de testes e na documentação do projeto. Todos os *models* implementados pelo grupo passaram a atender às metas estabelecidas, enquanto os *controllers* alcançaram cobertura superior a 90%, proporcionando maior confiabilidade para futuras evoluções do sistema. Paralelamente, a cobertura da documentação aumentou de 42,23% para 71,37%, facilitando a compreensão e manutenção do código.

Dessa forma, a sprint contribuiu não apenas para atender às métricas propostas pela disciplina, mas também para tornar o projeto mais robusto, organizado e preparado para futuras manutenções e evoluções.