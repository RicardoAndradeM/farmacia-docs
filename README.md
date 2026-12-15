# Sistema de Gestão Farmacêutica
## Planejamento do produto, tecnologias e roadmap

**Versão:** 1.2  
**Tipo:** Projeto de portfólio com potencial comercial  
**Público-alvo inicial:** Farmácias de pequeno porte

---

## 1. Visão geral do projeto

O objetivo é desenvolver um sistema de gestão para farmácias, inicialmente direcionado a estabelecimentos de pequeno porte.

A proposta é oferecer uma solução intuitiva, acessível e fácil de utilizar, que auxilie no gerenciamento de produtos, estoque, fornecedores e movimentações.

Um dos principais diferenciais será a capacidade de sugerir alternativas para medicamentos indisponíveis, considerando características farmacológicas e relações entre medicamentos previamente cadastradas e validadas.

O desenvolvimento será incremental, começando por um MVP focado na gestão de estoque. Funcionalidades mais complexas, como PDV, pagamentos e emissão fiscal, serão incorporadas posteriormente.

### Objetivos

- Facilitar o controle de estoque de pequenas farmácias.
- Reduzir perdas causadas por vencimentos.
- Melhorar a organização dos medicamentos e seus respectivos lotes.
- Facilitar a identificação de produtos indisponíveis.
- Sugerir alternativas adequadas para medicamentos em falta.
- Oferecer uma interface intuitiva, inclusive para usuários com pouca familiaridade tecnológica.
- Construir uma arquitetura que permita a evolução para um sistema comercial completo.

---

## 2. Público-alvo e proposta de valor

O público inicial será composto por farmácias independentes e pequenos estabelecimentos que precisam de uma solução simples para organizar sua operação.

### Principais problemas que o sistema pretende resolver

1. Dificuldade em acompanhar a quantidade de medicamentos disponíveis.
2. Falta de controle eficiente sobre lotes e datas de validade.
3. Perda de produtos por vencimento.
4. Dificuldade para identificar medicamentos em falta.
5. Ausência de informações organizadas sobre fornecedores e compras.
6. Dificuldade em encontrar alternativas para medicamentos indisponíveis.

### Diferenciais do produto

- Interface simples e intuitiva.
- Controle de estoque por lote.
- Alertas de validade e estoque baixo.
- Sugestões de medicamentos alternativos.
- Histórico completo de movimentações.
- Arquitetura preparada para expansão.

---

# 3. Tecnologias

A escolha das tecnologias considera três fatores: produtividade, facilidade de aprendizado e possibilidade de expansão.

## 3.1. Frontend

**React + Vite**

Responsável pela interface e experiência do usuário.

Tecnologias complementares:

- React: construção da interface.
- Vite: ambiente de desenvolvimento e build.
- React Router: gerenciamento de rotas.
- TanStack Query: gerenciamento de dados e requisições à API.
- React Hook Form: gerenciamento de formulários.
- Zod: validação de dados.
- Tailwind CSS: estilização.
- shadcn/ui: componentes reutilizáveis.

## 3.2. Backend — Pendente de decisão

Duas alternativas estão sendo consideradas para o desenvolvimento do backend.

### Alternativa A — Python + Django + Django REST Framework

- Django: framework principal.
- Django REST Framework: construção da API REST.
- ORM integrado.
- Sistema de autenticação e permissões.
- Django Admin para facilitar tarefas administrativas.

**Vantagens:**
- Alta produtividade.
- Estrutura bastante completa.
- Desenvolvimento rápido de funcionalidades.
- Curva de aprendizado relativamente acessível.

### Alternativa B — Java + Spring Boot

- Java: linguagem principal.
- Spring Boot: framework de desenvolvimento.
- Spring Data JPA: persistência de dados.
- Spring Security: autenticação e autorização.
- Hibernate: ORM.
- Springdoc OpenAPI: documentação da API.

**Vantagens:**
- Ecossistema robusto.
- Forte suporte a aplicações corporativas.
- Excelente organização de aplicações de médio e grande porte.
- Recursos consolidados de segurança e persistência.
- Boa capacidade de manutenção e evolução.

### Critério de decisão

A escolha deverá considerar:
- Experiência prévia da equipe.
- Facilidade de desenvolvimento e manutenção.
- Curva de aprendizado.
- Produtividade.
- Organização da arquitetura.
- Perspectiva de evolução comercial.

**Status: Pendente de decisão.**

## 3.3. Banco de dados — Pendente de decisão

Duas alternativas estão sendo consideradas:

### Alternativa A — PostgreSQL

Banco de dados relacional robusto, com recursos avançados, boa integridade de dados e excelente suporte a aplicações comerciais.

### Alternativa B — MySQL

Banco de dados relacional amplamente utilizado, com boa documentação, ecossistema consolidado e ampla compatibilidade com diferentes tecnologias.

### Critério de decisão

A escolha deverá considerar:
- Compatibilidade com o backend escolhido.
- Facilidade de administração.
- Desempenho.
- Integridade e consistência dos dados.
- Facilidade de implantação.
- Custos de hospedagem e manutenção.

**Status: Pendente de decisão.**

## 3.4. Outras tecnologias

- Git e GitHub: versionamento e colaboração.
- Docker: padronização do ambiente de desenvolvimento e implantação.
- Vitest e React Testing Library: testes do frontend.
- Swagger/OpenAPI: documentação da API.
- GitHub Actions: automação de testes e integração contínua.

## 3.5. Evolução para outras plataformas

A arquitetura deverá permitir a reutilização da API e das regras de negócio.

**Web:** React, inicialmente como aplicação responsiva e com possibilidade de instalação como PWA.

**Desktop:** Tauri ou Electron, utilizando a aplicação React existente dentro de uma aplicação desktop.

**Mobile:** React Native com Expo, aproveitando conhecimentos de React, validações, modelos e integração com a API.

Não é necessário implementar essas versões no MVP. A prioridade será consolidar a aplicação web.

---

# 4. Escopo do MVP

O MVP será focado na gestão de estoque, sem funcionalidades de venda, pagamento ou emissão fiscal.

## 4.1. Autenticação e usuários

- Login e logout.
- Cadastro de usuários.
- Recuperação de acesso.
- Controle de permissões.
- Identificação do usuário responsável por cada movimentação.

Perfis iniciais:
- Administrador.
- Gerente.
- Atendente.

## 4.2. Cadastro de medicamentos e produtos

Cadastro de produtos com os seguintes atributos:

- Nome comercial.
- Nome do princípio ativo.
- Concentração.
- Forma farmacêutica.
- Fabricante.
- Marca.
- Código de barras.
- Categoria.
- Tipo de medicamento (referência, genérico ou similar).
- Registro na ANVISA, quando aplicável.
- Status ativo/inativo.

Também será possível pesquisar, editar e consultar produtos cadastrados.

## 4.3. Controle de estoque

- Consulta da quantidade disponível.
- Entrada de produtos.
- Saída de produtos.
- Ajustes manuais.
- Identificação de produtos com estoque baixo.
- Histórico de movimentações.
- Registro do responsável pela operação.

As alterações de estoque deverão gerar registros de movimentação, evitando alterações silenciosas na quantidade disponível.

## 4.4. Controle de lotes e validade

Cada lote deverá possuir:

- Produto relacionado.
- Número do lote.
- Quantidade disponível.
- Data de fabricação, quando aplicável.
- Data de validade.
- Fornecedor de origem.

Funcionalidades:

- Consulta de lotes.
- Alertas de vencimento.
- Identificação de produtos vencidos.
- Controle de quantidades por lote.
- Histórico de movimentações por lote.
- Priorização de saída pelo método FEFO (First Expired, First Out).

## 4.5. Fornecedores

- Cadastro de fornecedores.
- Nome e razão social.
- CNPJ.
- Informações de contato.
- Endereço.
- Histórico de fornecimento.

## 4.6. Dashboard

A tela inicial deverá apresentar informações relevantes para o funcionamento diário da farmácia:

- Quantidade de produtos cadastrados.
- Produtos com estoque baixo.
- Produtos sem estoque.
- Lotes próximos do vencimento.
- Produtos vencidos.
- Movimentações recentes.

## 4.7. Sugestão de medicamentos alternativos

Será uma das principais funcionalidades diferenciais do projeto.

O sistema deverá permitir relacionar medicamentos, identificando alternativas previamente cadastradas.

Exemplo:

Medicamento solicitado: Medicamento de referência X.

Situação: Sem estoque.

Alternativa encontrada: Medicamento genérico Y.

O sistema deverá considerar características como:

- Princípio ativo.
- Concentração.
- Forma farmacêutica.
- Via de administração.
- Categoria e classificação do medicamento.
- Relação de intercambialidade validada.

As sugestões deverão ser classificadas conforme o nível de correspondência e a relação farmacêutica cadastrada.

**Importante:** o sistema apenas apresentará sugestões. Não deverá autorizar automaticamente substituições. A intercambialidade e as condições de dispensação precisam respeitar as normas sanitárias aplicáveis e ser verificadas por profissional habilitado.

---

# 5. Funcionalidades posteriores ao MVP

As funcionalidades abaixo fazem parte da visão de evolução do produto, mas não serão implementadas inicialmente.

## Fase 2 — Compras e reposição

- Cadastro de pedidos de compra.
- Solicitação de reposição de estoque.
- Histórico de compras.
- Recebimento de mercadorias.
- Conferência de produtos e lotes.
- Sugestões de reposição com base no estoque mínimo.

## Fase 3 — Relatórios e inteligência

- Relatórios de movimentação.
- Histórico de consumo.
- Produtos com maior saída.
- Produtos com baixa rotatividade.
- Análise de perdas por vencimento.
- Relatórios de estoque e compras.
- Indicadores gerenciais.

## Fase 4 — PDV e vendas

- Registro de vendas.
- Carrinho de produtos.
- Consulta de disponibilidade.
- Baixa automática de estoque.
- Cancelamento e devolução de vendas.
- Histórico de vendas.
- Integração com meios de pagamento.

## Fase 5 — Integrações fiscais e regulatórias

- Emissão de documentos fiscais.
- Integração com serviços fiscais.
- Adequação às exigências sanitárias aplicáveis.
- Integrações regulatórias pertinentes, incluindo as relacionadas ao SNGPC, conforme o escopo da operação.

## Fase 6 — Expansão de plataformas

- Aplicação desktop.
- Aplicação mobile.
- Melhorias para operação em ambientes com conectividade limitada.
- Possibilidade de múltiplas unidades.
- Sincronização entre estabelecimentos.

---

# 6. Arquitetura do sistema

A aplicação será construída utilizando uma arquitetura cliente-servidor.

O frontend será responsável pela interface e interação com o usuário.

O backend centralizará as regras de negócio e disponibilizará uma API REST.

O PostgreSQL será utilizado para persistência dos dados.

### Organização sugerida

**Frontend**
- Pages
- Components
- Hooks
- Services
- Types
- Schemas
- Context

**Backend**
- Authentication
- Users
- Products
- Inventory
- Batches
- Suppliers
- Stock Movements
- Alternative Products
- Reports

A organização por módulos deverá facilitar a manutenção e a implementação de novas funcionalidades.

### Modelo de dados inicial

Entidades principais:

- User
- Pharmacy
- Product
- ProductCategory
- ProductRelation
- Supplier
- Batch
- StockMovement

A entidade Pharmacy permitirá preparar o sistema para múltiplas farmácias e uma futura operação comercial no modelo SaaS.

As movimentações deverão possuir rastreabilidade, com identificação do usuário, data, quantidade, motivo e lote relacionado.

O saldo do estoque deverá ser consistente com as movimentações registradas.

---

# 7. Roadmap de desenvolvimento

O desenvolvimento será dividido em entregas incrementais.

### Etapa 1 — Planejamento e estruturação

- [ ] Validar requisitos.
- [ ] Levantamento das funcionalidades.
- [ ] Modelagem inicial do banco de dados.
- [ ] Definição da identidade visual.
- [ ] Configuração dos repositórios.
- [ ] Configuração do ambiente de desenvolvimento.

### Etapa 2 — Fundação da aplicação

- Criação do projeto React.
- Configuração do Django ou Spring-Boot.
- Configuração do PostgreSQL ou MySQL.
- Integração entre frontend e backend.
- Implementação da autenticação.

### Etapa 3 — Gestão de produtos

- Cadastro de produtos.
- Edição e exclusão lógica.
- Listagem e pesquisa.
- Filtros e paginação.
- Validação de formulários.

### Etapa 4 — Estoque e lotes

- Cadastro de lotes.
- Entrada de mercadorias.
- Saída de produtos.
- Ajustes de estoque.
- Histórico de movimentações.
- Controle de validade.

### Etapa 5 — Dashboard

- Indicadores de estoque.
- Alertas.
- Produtos próximos do vencimento.
- Produtos indisponíveis.
- Movimentações recentes.

### Etapa 6 — Sugestões de alternativas

- Cadastro de relações entre medicamentos.
- Implementação da lógica de correspondência.
- Consulta de alternativas disponíveis.
- Exibição das sugestões.
- Validação das regras farmacêuticas.

### Etapa 7 — Testes e refinamento

- Testes das regras de negócio.
- Testes de integração.
- Testes de usabilidade.
- Correção de problemas.
- Melhorias de desempenho.
- Documentação.

### Etapa 8 — Primeira implantação

- Configuração do ambiente de produção.
- Deploy do backend.
- Deploy do frontend.
- Configuração de domínio e HTTPS.
- Backup do banco de dados.
- Monitoramento e logs.

**Resultado esperado:** primeira versão funcional do sistema, utilizável para demonstração e testes com uma farmácia parceira.

---

# 8. Requisitos não funcionais

Mesmo sendo inicialmente um projeto de portfólio, algumas preocupações deverão estar presentes desde o início.

### Usabilidade

- Interface intuitiva.
- Navegação consistente.
- Feedback visual para operações.
- Mensagens de erro compreensíveis.
- Responsividade.
- Redução da quantidade de etapas para tarefas frequentes.

### Segurança

- Autenticação segura.
- Controle de permissões.
- Proteção das rotas e endpoints.
- HTTPS em produção.
- Proteção de credenciais.
- Registro de operações importantes.
- Política de backup.

### Integridade dos dados

- Transações no banco de dados.
- Validação de entradas.
- Prevenção de inconsistências no estoque.
- Rastreabilidade de movimentações.
- Restrições de integridade referencial.

### Escalabilidade

- Separação entre frontend e backend.
- API independente da plataforma.
- Estrutura preparada para múltiplas farmácias.
- Código modular.
- Possibilidade de evolução sem reescrever toda a aplicação.

### Conformidade

Caso o sistema seja comercializado, será necessário avaliar e implementar os requisitos aplicáveis de LGPD, ANVISA, vigilância sanitária e demais normas relacionadas à operação farmacêutica.

A inclusão de funcionalidades reguladas deverá ser precedida de análise específica. O MVP de estoque não deve ser apresentado como substituto de um sistema fiscal ou regulatório obrigatório.

---

# 9. Critérios de conclusão do MVP

O MVP será considerado concluído quando for possível:

1. Cadastrar e consultar medicamentos.
2. Registrar fornecedores.
3. Registrar entradas de mercadorias.
4. Controlar diferentes lotes de um mesmo medicamento.
5. Consultar quantidades disponíveis.
6. Registrar saídas e ajustes.
7. Consultar o histórico de movimentações.
8. Identificar produtos vencidos e próximos do vencimento.
9. Identificar produtos com estoque baixo ou zerado.
10. Consultar alternativas previamente cadastradas para medicamentos indisponíveis.
11. Utilizar o sistema com diferentes perfis de acesso.
12. Executar as operações sem inconsistências no estoque.

---

# 10. Considerações finais

O projeto deverá priorizar simplicidade, usabilidade e confiabilidade.

A estratégia de começar pela gestão de estoque permite entregar valor sem assumir imediatamente a complexidade de um PDV e das integrações fiscais.

A arquitetura deverá ser suficientemente organizada para receber novas funcionalidades sem exigir uma reestruturação completa.

O objetivo não é desenvolver todas as funcionalidades de um sistema comercial desde o primeiro momento, mas construir uma base sólida e evoluí-la a partir de necessidades reais dos usuários.

**Diretriz principal:** construir primeiro um excelente sistema de gestão de estoque para pequenas farmácias; depois, evoluí-lo para uma plataforma completa de gestão farmacêutica.
