# Estratégia de testes

## Objetivo

A estratégia privilegia regras puras no núcleo, contratos HTTP e autorização na API, persistência e concorrência do estado local no mobile e testes de componentes para os fluxos mais sensíveis da interface do aluno. Verificações de banco real e homologação complementam as suítes, mas não são equivalentes a elas.

## Camadas

| Camada | Tipo predominante | O que isola | O que não comprova |
| --- | --- | --- | --- |
| `packages/core` | Unitário | Funções de domínio sem interface ou banco. | Integração HTTP, persistência e renderização. |
| `apps/api/src` | Integração de componente | Controllers e guardas NestJS com banco substituído por objetos de teste. | Prisma/PostgreSQL real, migrações, rede externa e ambiente publicado. |
| `apps/mobile/tests/*.test.ts` | Unitário e integração local | Estado, armazenamento, migração, fila, concorrência e configuração. | Renderização nativa em aparelho e servidor real. |
| `apps/mobile/tests/ui` | Componente | Telas e componentes com dependências controladas. | Gestos, desempenho e acessibilidade de um aparelho real. |
| `scripts` | Contrato | Coerência entre cálculo do núcleo e adaptação web. | Navegação completa no navegador. |
| `apps/api/scripts` | Integração com banco | Migrações e invariantes em PostgreSQL descartável, quando executados. | Produção e serviços externos. |

## Ferramentas

- Vitest para o núcleo compartilhado.
- `node:test` executado por tsx para API, mobile unitário e contratos.
- Jest e Testing Library para componentes React Native.
- Objetos em memória e aplicações NestJS temporárias para substituir o banco nas suítes HTTP.
- PostgreSQL descartável nos scripts de verificação de banco, fora da suíte executada nesta revisão.
- Verificadores próprios para documentação, serviços, web e homologação.

## Ambiente e pré-condições

- Node compatível com o campo `engines` do `package.json` raiz.
- pnpm 11.17.0 e dependências instaladas a partir do lockfile.
- Para testes HTTP, permissão para abrir portas locais temporárias em `127.0.0.1`.
- Para testes de banco, ambiente local descartável e binário `embedded-postgres` aprovado para o sistema atual.
- Nenhum segredo de produção deve ser usado nas suítes.

## Comandos

Execução agregada pretendida:

```powershell
pnpm.cmd test
```

Execução por área:

```powershell
pnpm.cmd --filter @modolume/core test
pnpm.cmd --filter @modolume/api test
pnpm.cmd --filter @modolume/mobile test:unidade
pnpm.cmd --filter @modolume/mobile test:ui
pnpm.cmd test:web
```

Verificações adicionais, executadas separadamente porque possuem pré-condições próprias:

```powershell
node scripts/verificar-documentacao.mjs
pnpm.cmd --filter @modolume/api test:banco
pnpm.cmd lint
pnpm.cmd typecheck
pnpm.cmd build
```

`test:banco` cria e altera uma base descartável. Confirme o ambiente antes de executar. Lint, tipagem e build são verificações de qualidade, não testes funcionais.

## Mocks, fixtures e dados de teste

- As suítes HTTP usam controllers e guardas reais, mas injetam um substituto de `Banco`; não dependem de `.env` nem de uma instância persistente.
- Os cenários de acesso usam tokens, usuários, turmas e vínculos criados para o teste. Não reutilizam credenciais reais.
- O mobile usa adaptadores de armazenamento em memória para exercitar migração, troca de conta, fila e concorrência.
- Os testes de UI substituem integrações nativas ou de rede para verificar estados observáveis dos componentes.
- Os catálogos de missões e constelações do núcleo são dados reais do produto, verificados por consistência interna.

## Tratamento de falhas

Os testes cobrem recusas de papel, vínculo, autoria, instituição, turma encerrada, sessão obsoleta, código inválido, dados contraditórios, respostas antigas de sincronização, compra recusada, snapshot inválido e configuração insegura de build. O [catálogo](catalogo-de-cenarios.md) indica onde cada grupo está localizado.

## Registro de uma execução

Registre data, commit, versões de Node e pnpm, comando, pasta de execução, código de saída, quantidade aprovada/falha/ignorada e limitações. Em homologações, registre ambiente e resultado observado sem incluir URLs privadas, tokens, respostas de autenticação ou dados pessoais.
