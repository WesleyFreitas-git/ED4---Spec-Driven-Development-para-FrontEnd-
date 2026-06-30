# AGENTS.md – Guia de Boas‑Práticas para Agentes Desenvolvedores Sênior

## Visão geral
Este documento define as diretrizes que todo agente desenvolvedor senior deve seguir ao contribuir para o **projeto‑ed4**.  Ele cobre:
- Princípios de **Clean Code** e **Clean Architecture**;
- Estratégia de versionamento com **Git Flow** e **Conventional Commits**;
- **Test‑Driven Development (TDD)** – escrever testes antes de qualquer commit de funcionalidade;
- **Segurança** – como tratar arquivos sensíveis, credenciais e dados de configuração.

---

## 1. Boas práticas de desenvolvimento de código

### 1.1 Clean Code
- **Nomes claros**: funções, variáveis e classes devem ter nomes auto‑explicativos em português ou inglês consistente ao projeto.
- **Funções curtas**: cada função deve fazer **uma única coisa** e ter no máximo ~30 linhas.
- **Evite duplicação**: reutilize código via módulos ou funções utilitárias.
- **Espaçamento e formatação**: siga o padrão **Prettier** (ou ESLint) configurado no projeto – 2 espaços de indentação, ponto‑e‑vírgula onde necessário, aspas simples.
- **Comentários úteis**: explique *por que* algo foi feito, não *o que* o código já diz.

### 1.2 Clean Architecture
- **Camadas separadas**:
  - **Domain** (entidades, casos de uso) – sem dependências externas.
  - **Application** (serviços, repositórios) – interfaces que abstraem infra‑estrutura.
  - **Infrastructure** (API, banco de dados, UI) – implementação concreta.
- **Inversão de dependência**: use injeção de dependência (ex.: `context.provide()` ou `container.register`).
- **Módulos isolados**: cada módulo deve ser importável independentemente e possuir seus próprios testes.

### 1.3 Git Flow
1. **Branch `master/main`** – sempre contém código pronto para produção.
2. **Branch `develop`** – integração contínua das próximas releases.
3. **Feature branches** – `feature/<descrição>` criadas a partir de `develop`.
4. **Release branches** – `release/<versão>` para preparação de release.
5. **Hotfix branches** – `hotfix/<descrição>` surgem a partir de `master`.
6. **Merge** – use **Pull Requests** com revisão de código antes de mesclar.

### 1.4 Conventional Commits
```text
<type>(<escopo>): <descrição curta>

[corpo opcional]

[footer opcional]
```
- **Tipos**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.
- **Escopo**: nome da pasta ou módulo (`ui`, `auth`, `api`).
- **Descrição**: imperativo, no tempo presente, ≤ 72 caracteres.
- **Footer**: `BREAKING CHANGE:` se houver alterações incompatíveis.

### 1.5 Test‑Driven Development (TDD)
1. **Escreva o teste** que falhará — cobertura de unidade mínima 80%.
2. **Implemente o código** apenas o suficiente para passar o teste.
3. **Refatore** mantendo todos os testes verdes.
4. **Execute a suite** (`npm test` ou `yarn test`) antes de cada commit.
5. **Commit** somente após **todos os testes passarem**.

---

## 2. Diretrizes de segurança

### 2.1 Não versionar arquivos sensíveis
- **`.env`, `.env.local`, `.env.*`** devem estar listados em `.gitignore`.
- **Arquivos de cache** (`node_modules/.cache`, `dist/`, `build/`) também.
- **Credenciais de serviço** (chaves API, tokens, senhas) nunca devem aparecer no código‑fonte.
- Use **gerenciadores de segredos** (`dotenv`, **Vault**, **AWS Secrets Manager**) para injetar valores em tempo de execução.

### 2.2 Senhas e dados sensíveis no banco de dados
- **Hash** de senhas com **bcrypt** (ou Argon2) – nunca armazenar texto plano.
- **Variáveis de configuração** que contêm credenciais devem ser lidas de `process.env`.
- Evite **SQL injection** usando **ORM** (ex.: Prisma, Sequelize) ou consultas parametrizadas.

### 2.3 Revisão de segurança nas PRs
- Verifique se **nenhum segredo** foi incluído (use scanners como `git‑secret` ou `trufflehog`).
- **Dependências** devem ser auditadas (`npm audit`) e atualizadas regularmente.
- Ative **regras de lint** que detectem uso de `eval`, `innerHTML` sem sanitização, ou chamadas inseguras.

### 2.4 Boas práticas adicionais
- **HTTPS** em todas as comunicações externas.
- **CORS** configurado estritamente.
- **Headers de segurança** (`Content‑Security‑Policy`, `X‑Content‑Type‑Options`, etc.).
- **Rate limiting** em rotas sensíveis.
- **Logs** não devem conter informações pessoais ou credenciais.

---

## 3. Checklist de commit (para usar antes de abrir a PR)
1. **[ ]** Todos os testes executam e passam (`npm test`).
2. **[ ]** Cobertura de testes >= 80% (`npm run coverage`).
3. **[ ]** Código está formatado (`npm run lint`).
4. **[ ]** Mensagem de commit segue Conventional Commits.
5. **[ ]** Nenhum arquivo sensível está versionado (`git status`).
6. **[ ]** Revisão de segurança feita (scan de segredos, auditoria de dependências).
7. **[ ]** Documentação atualizada (README, comentários). 

---

## 4. Referências rápidas
- **Clean Code** – Robert C. Martin
- **Clean Architecture** – Robert C. Martin
- **Git Flow** – Vincent Driessen
- **Conventional Commits** – https://www.conventionalcommits.org
- **OWASP Top Ten** – https://owasp.org/www-project-top-ten/

> **Nota:** Este documento deve ser revisado periodicamente (pelo menos a cada sprint) para incorporar novas lições aprendidas e mudanças de stack.
