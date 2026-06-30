![alt](url)![alt](url)![alt](url)# CAMAAR Wiki - Grupo 10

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
|---------|---------|-----------|-------------|----------|
| | | | | |
| | | | | |
| | | | | |

### Análise

*(Adicionar análise dos resultados.)*

---

## 2. Cobertura de Testes (SimpleCov)

A cobertura de testes foi analisada utilizando a ferramenta SimpleCov.

O objetivo estabelecido pela disciplina é obter cobertura superior a **90%** para os controllers e models implementados pelo grupo.

Controllers:
<img width="2560" height="1457" alt="1000280690" src="https://github.com/user-attachments/assets/30135287-4983-41f9-8630-03b9e86dbf27" />

Models:
<img width="2560" height="1455" alt="1000280691" src="https://github.com/user-attachments/assets/4b736188-2386-4593-bcbc-f85276ed3f0c" />

### Controllers

| Controller | Cobertura |
|------------|-----------|
| | |
| | |
| | |

### Models

| Model | Cobertura |
|-------|-----------|
| | |
| | |
| | |

### Cobertura Geral

| Métrica | Valor |
|---------|-------|
| Cobertura Total | |

### Análise

*(Adicionar comentários sobre os resultados.)*

---

## 3. Happy Path e Sad Path

Foram implementados testes contemplando tanto os fluxos de sucesso (Happy Path) quanto os fluxos de erro (Sad Path), garantindo o correto funcionamento das funcionalidades após as refatorações.

### Funcionalidades testadas

| Funcionalidade | Happy Path | Sad Path |
|---------------|------------|----------|
| Login | ✅ | ✅ |
| Cadastro | | |
| Cadastrar Senha | | |
| Redefinir Senha | | |
| Criar Template | | |
| Visualizar Template | | |
| Editar/Deletar Template | | |
| Importar Dados do SIGAA | | |
| Atualizar Dados do SIGAA | | |
| Criar Formulário | | |
| Visualizar Formulários | | |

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