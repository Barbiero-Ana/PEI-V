# Documentação do Modolume

Este é o índice central da documentação. A estrutura preserva a organização numerada que já sustenta os PRDs, ADRs e a rastreabilidade gerada; novas categorias foram adicionadas apenas onde havia uma lacuna real.

## Comece por aqui

1. [Documento do projeto](01-produto/documento-do-projeto.md): propósito, escopo, arquitetura, perfis, riscos e estado atual.
2. [PRD do produto](01-produto/PRD%20%E2%80%94%20Modolume.md): problemas, objetivos, fases e critérios de sucesso.
3. [PRDs por módulo](02-modulos/README.md): requisitos, regras, histórias e critérios de aceite.
4. [Arquitetura e engenharia](08-engenharia/README.md): comportamento implementado e referências técnicas.
5. [Matriz de rastreabilidade](08-engenharia/matriz.md): requisito, implementação e evidência.
6. [Testes automatizados](10-testes/README.md): estratégia, cenários, execução e lacunas.

## Estrutura

| Pasta | Finalidade | Fonte canônica? |
| --- | --- | :---: |
| `00-modelos/` | Modelos de PRD e história de usuário. O modelo de ADR permanece em `03-decisoes/0000-modelo.md`. | Sim |
| `01-produto/` | Documento do projeto e PRD geral do produto. | Sim |
| `02-modulos/` | 17 PRDs, um por módulo ou conjunto transversal relacionado. | Sim |
| `03-decisoes/` | 28 ADRs, modelo e índice cronológico. | Sim |
| `04-ux/` | Diretrizes de usabilidade do painel. | Sim |
| `05-referencia/` | Modelo de dados e contexto histórico detalhado. | Parcial |
| `06-desenvolvimento/` | Guias de ambiente, execução e planos datados. | Conforme a data |
| `07-historico/` | Registro de correções anteriores. | Não; histórico |
| `08-engenharia/` | Arquitetura, auditorias, fichas por requisito e matriz gerada. | Sim |
| `09-historias-de-usuario/` | Índice das 107 histórias mantidas nos PRDs. | Índice |
| `10-testes/` | Estratégia, catálogo, resultados observados e lacunas de testes. | Sim |
| `client/` | Fontes de descoberta e reuniões do início do projeto. | Não; fonte histórica |
| `project/` | Entregáveis acadêmicos anteriores à estrutura atual. | Não; fonte histórica |
| `99-arquivo/` | Versões formalmente substituídas e materiais preservados. | Não; arquivo |

## Como encontrar uma informação

- “O que o produto precisa fazer?”: [PRDs de módulo](02-modulos/README.md).
- “Como o sistema funciona hoje?”: [fichas de engenharia](08-engenharia/README.md).
- “Por que essa solução técnica foi escolhida?”: [índice de ADRs](03-decisoes/%C3%8Dndice%20de%20ADRs.md).
- “Quem pode fazer o quê?”: [documento do projeto](01-produto/documento-do-projeto.md#perfis-de-acesso) e PRD-01 a PRD-03.
- “Onde está implementado e testado?”: [matriz de rastreabilidade](08-engenharia/matriz.md).
- “O que os testes realmente cobrem?”: [catálogo de cenários](10-testes/catalogo-de-cenarios.md).
- “O que ainda depende de validação?”: [cobertura e lacunas](10-testes/cobertura-e-lacunas.md) e campos `Pendente`/`A medir` dos PRDs.

## Cadeia de rastreabilidade

```text
necessidade → PRD → requisito MOD-* → história HU-* → critério CA-* → implementação → teste/evidência
                         ↘ ADR, quando há decisão técnica relevante
```

As fichas em `08-engenharia/prd-*` e a matriz são geradas a partir dos PRDs. Não as edite para mudar um requisito; altere o PRD e regenere.

## Padrões de identificação

- Requisito: `MOD-<SIGLA>-<NNN>`.
- História de usuário: `HU-<SIGLA>-<NN>`.
- Critério de aceite: `CA-NN`, dentro da história correspondente.
- Regra de negócio: `RN-NN`, única no conjunto de PRDs.
- ADR: quatro algarismos e nome em kebab-case, por exemplo `0028-retencao-do-expo-gl-no-r8.md`.
- Teste documentado: `T-<ÁREA>-<NNN>`; lacuna: `LAC-TEST-<NNN>`.

Situações aceitas: `Implementado`, `Parcial`, `Pendente` e `A medir`. Use “pendente de validação” quando a informação não puder ser confirmada, sem preencher a lacuna por inferência.

## Como manter a documentação

1. Atualize a fonte canônica: PRD para comportamento esperado, ADR para decisão técnica ou guia para procedimento.
2. Use links relativos e preserve identificadores existentes.
3. Diferencie implementação observada, comportamento esperado, evidência histórica e plano futuro.
4. Não registre segredos, tokens, URLs privadas ou dados pessoais.
5. Regenere e valide a rastreabilidade:

```powershell
node scripts/gerar-rastreabilidade.mjs
node scripts/verificar-documentacao.mjs
```

6. Quando registrar testes, informe comando, data, resultado e limites. Não invente percentual de cobertura.

## Modelos

- [Modelo de PRD de módulo](00-modelos/Modelo%20%E2%80%94%20PRD%20de%20m%C3%B3dulo.md)
- [Modelo de história de usuário](00-modelos/Modelo%20%E2%80%94%20Hist%C3%B3ria%20de%20usu%C3%A1rio.md)
- [Modelo de ADR](03-decisoes/0000-modelo.md)
