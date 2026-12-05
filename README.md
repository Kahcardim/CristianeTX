# Cristiane Teixeira | Advogada Previdenciária

Site institucional da Dra. Cristiane Teixeira de Souza, OAB/SP.

## Estrutura

- `docs/`: frontend estático publicado no GitHub Pages.
- `docs/assets/images/`: somente imagens efetivamente usadas pelo site.
- `scripts/validate-site.mjs`: QA estrutural executado antes de cada deploy.
- `backend/`: base Node.js reservada para futuras integrações. Não é utilizada pela V1.
- `.github/workflows/pages.yml`: valida, minifica CSS/JS e publica o site.

## Escopo atual

A V1 é institucional e não possui área de clientes, autenticação, banco de dados, upload de documentos ou formulário próprio.

## Desenvolvimento local

```bash
cd docs
python -m http.server 8080
```

Backend reservado:

```bash
cd backend
npm start
```

Health check:

```text
GET http://localhost:3000/health
```

## Qualidade

O projeto usa Quality Gates antes e depois do deploy.

Antes da publicação:

- validação estrutural de páginas, links, âncoras, imagens e assets;
- contratos de conteúdo e identidade;
- regressão Playwright;
- smoke cross-browser em Chromium, Firefox e WebKit;
- matriz responsiva;
- testes de menu, cookies, âncoras, scroll e carrossel;
- checks de acessibilidade adaptativa e alvos de toque;
- auditoria do bundle minificado.

A build é criada uma única vez. O artefato que passou pelos gates é exatamente o mesmo publicado no GitHub Pages.

Depois do deploy, o pipeline executa smoke na produção, incluindo o 404 customizado.

Documentação interna:

- `qa/QA-STRATEGY.md`
- `qa/TEST-MATRIX.md`
- `qa/INCIDENT-TO-REGRESSION.md`

Comandos locais:

```bash
npm install
npx playwright install chromium firefox webkit
npm run qa
```

O código-fonte permanece legível no repositório. CSS e JavaScript são minificados apenas no bundle publicado.

## Competências, ferramentas e uso de IA

Revisão documental: **05/12/2026**. Base técnica inspecionada: `49d55cf8c438d1f6012c6760a77da9a97a9906e4`.

| Dimensão | Participação / evidência |
| --- | --- |
| Ferramentas e conhecimentos aplicados | HTML/CSS/JavaScript, frontend estático, Playwright, regressão responsiva e entre navegadores, contratos de conteúdo, minificação e CI/CD. |
| Kauan Cardim (Haze) | Requisitos e identidade do site jurídico, revisão visual, identificação de regressões e definição de critérios de aceite; homologação depende de registro específico. |
| IA como assistente de desenvolvimento | Assistência à implementação, correções e preparação de testes e documentação, orientada pelo responsável. Não há divisão quantitativa confiável da autoria do código. |

### Rastreabilidade técnica

- [`docs/index.html`](docs/index.html)
- [`package.json`](package.json)
- [`qa/`](qa/)
- [`scripts/validate-content.mjs`](scripts/validate-content.mjs)
- [`.github/workflows/pages.yml`](.github/workflows/pages.yml)

### Evidência e limites da avaliação

Execução consultada: [GitHub Actions](https://github.com/Kahcardim/CristianeTX/actions/runs/37024554368), resultado `success` na revisão `49d55cf8c438`. Isso vale para os jobs dessa execução; não representa homologação humana ou todos os cenários possíveis.

Esta revisão conferiu documentação, estrutura e configurações; não reexecutou o produto nem atribui percentual humano/IA, horas de trabalho ou domínio autônomo de todas as bibliotecas. Autoria por arquivo, prompts, modelos e versões usados em cada sessão histórica não estão integralmente registrados. Uso de uma ferramenta com assistência não equivale a certificação nela.

**IMPLEMENTADO** requer código identificável; **TESTADO** requer execução identificada; **APROVADO** e **HOMOLOGADO** exigem aceite humano explícito para o escopo correspondente. CI verde não substitui esses aceites.
