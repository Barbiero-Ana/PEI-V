# Testes automatizados

Este diretório documenta o que as suítes verificam, como executá-las e quais conclusões podem ser tiradas dos resultados. O inventário foi conferido no código em 24/11/2026.

## Índice

- [Estratégia de testes](estrategia-de-testes.md): camadas, ferramentas, ambiente, mocks e comandos.
- [Catálogo de cenários](catalogo-de-cenarios.md): 29 arquivos de teste e os comportamentos cobertos.
- [Cobertura e lacunas](cobertura-e-lacunas.md): limites, cenários críticos ausentes e pendências de validação.
- [Matriz de rastreabilidade](../08-engenharia/matriz.md): relação entre requisito, implementação e evidência.

## Inventário

| Área | Arquivos | Ferramenta principal | Escopo |
| --- | ---: | --- | --- |
| Núcleo compartilhado | 9 | Vitest | Regras de negócio, catálogos, validações e indicadores. |
| API | 10 | `node:test` + tsx + aplicação NestJS de teste | Autenticação, autorização, ciclo do aluno, professor e observabilidade. |
| Mobile unitário | 4 | `node:test` + tsx | Build, diagnóstico, isolamento, fila e progresso local. |
| Mobile UI | 5 | Jest + Testing Library | Entrada, avisos, jogos, atividades e monitoramento. |
| Contrato web/núcleo | 1 | `node:test` + tsx | Consistência da indicação de aprendizagem no painel. |
| Total | 29 | — | 149 declarações estáticas; casos parametrizados expandem esse número na execução. |

## Execução observada em 24/11/2026

| Suíte | Resultado | Observação |
| --- | ---: | --- |
| Núcleo | 57/57 aprovados | 9 arquivos via Vitest. |
| API | 73/73 aprovados | Banco simulado; testes HTTP abriram portas locais temporárias. |
| Mobile unitário | 30/30 aprovados | Inclui build, diagnóstico, isolamento e progresso local. |
| Mobile UI | 117/117 aprovados | 5 arquivos via Jest, sem snapshots. |
| Contrato web/núcleo | 1/1 aprovado | Impede divergência por arredondamento no painel. |
| Total | 278/278 aprovados | Nenhum teste ignorado foi relatado nas saídas observadas. |

Também passou `node scripts/verificar-documentacao.mjs`, com 233 requisitos em 17 módulos, 3.052 referências locais válidas e datas de ADR consistentes.

O comando agregado `pnpm.cmd test` não chegou às suítes nesta revisão: a preparação do pnpm interrompeu a instalação por entradas `allowBuilds` ainda não decididas para variantes de `embedded-postgres` de outros sistemas. As suítes foram executadas diretamente com as ferramentas locais. Isso é uma limitação do comando agregado, não uma reprovação dos 278 casos acima.

Não foi executada medição de cobertura de linhas, ramos ou funções. Nenhum percentual deve ser inferido a partir da contagem de testes.

## Resultado esperado

Uma suíte aprovada termina com código de saída zero, sem casos falhos. A aprovação prova apenas os comportamentos exercitados no ambiente da suíte. Ela não substitui homologação em aparelho, teste com PostgreSQL real, medição de desempenho ou validação pedagógica.
