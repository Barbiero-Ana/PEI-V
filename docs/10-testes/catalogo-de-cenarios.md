# Catálogo de cenários automatizados

Cada linha representa um arquivo de teste, não um único caso. O campo “critério relacionado” indica o vínculo principal; a [matriz](../08-engenharia/matriz.md) mantém a relação detalhada por requisito.

## Núcleo compartilhado

| ID | Funcionalidade e objetivo | Tipo | Critério relacionado | Localização | Status em 24/11/2026 |
| --- | --- | --- | --- | --- | --- |
| T-CORE-001 | Aprendizagem: domínio, autonomia, precisão, confiança, tendência e sugestão. | Unitário | PRD-11; MOD-APR | `packages/core/src/aprendizagem.test.ts` | 8 aprovados |
| T-CORE-002 | Adaptação para o painel: paridade, recência, prazo e devolutiva. | Unitário/contrato | PRD-11 e PRD-15 | `packages/core/src/aprendizagem-painel.test.ts` | 4 aprovados |
| T-CORE-003 | Constelações: pontos, desafio diário, limite de estrelas e conclusão. | Unitário | PRD-05; MOD-GAM | `packages/core/src/constelacoes.test.ts` | 9 aprovados |
| T-CORE-004 | Indicadores do professor: filtros, agregação, evolução e ordenação. | Unitário | PRD-12; MOD-PRF | `packages/core/src/indicador.test.ts` | 6 aprovados |
| T-CORE-005 | Indicadores SMART: janela, metas, ausência de dados e faixas. | Unitário | PRD-12; RN-13 | `packages/core/src/indicadores-smart.test.ts` | 6 aprovados |
| T-CORE-006 | Missões: integridade do catálogo, resultado, dicas e progressão entre mapas. | Unitário | PRD-04; MOD-MIS | `packages/core/src/missoes.test.ts` | 14 aprovados |
| T-CORE-007 | Progresso por eventos: ordem, bônus e compras idempotentes. | Unitário | PRD-05 e PRD-10 | `packages/core/src/progresso.test.ts` | 4 aprovados |
| T-CORE-008 | Publicação: imutabilidade do conteúdo e detecção de alterações pedagógicas. | Unitário | PRD-14; MOD-ATI | `packages/core/src/publicacao.test.ts` | 2 aprovados |
| T-CORE-009 | Validações: calendário, deslocamento, pesquisa e horário. | Unitário | Requisitos compartilhados | `packages/core/src/validacao.test.ts` | 4 aprovados |

## API

| ID | Funcionalidade e objetivo | Tipo | Critério relacionado | Localização | Status em 24/11/2026 |
| --- | --- | --- | --- | --- | --- |
| T-API-001 | Novas rotas: exigir sessão/papel e revogar acesso após mudança de identidade. | Integração de componente | PRD-01, PRD-10 e PRD-16 | `apps/api/src/autorizacao-consolidacao.test.ts` | 2 aprovados |
| T-API-002 | Avisos: preservar a data escolar da devolutiva. | Unitário | PRD-16 | `apps/api/src/avisos-aluno.test.ts` | 1 aprovado |
| T-API-003 | Ciclo do aluno: transferência, encerramento, reabertura, versão da sessão, instituição e papel. | Integração HTTP | PRD-01 e PRD-03 | `apps/api/src/ciclo-aluno.test.ts` | 18 aprovados |
| T-API-004 | Código de acesso: formato sem ambiguidade e normalização compatível. | Unitário | PRD-01; MOD-AUT-009 | `apps/api/src/codigo-acesso.test.ts` | 2 aprovados |
| T-API-005 | Escrita do professor: vínculo atual, autoria, turma e proteção contra contorno de autorização. | Integração HTTP | PRD-13 e PRD-14 | `apps/api/src/escrita-professor.test.ts` | 12 aprovados |
| T-API-006 | Jogada: rejeitar resultado contraditório, missão/formato incorreto e atividade alheia. | Unitário | PRD-04 e PRD-14 | `apps/api/src/jogada.test.ts` | 2 aprovados |
| T-API-007 | Leitura do professor: recorte por vínculo, turma, instituição, autoria e autenticação. | Integração HTTP | PRD-03 e PRD-12 | `apps/api/src/leitura-professor.test.ts` | 9 aprovados |
| T-API-008 | Observabilidade: prontidão, identificador de requisição e ausência de dados pessoais. | Integração HTTP | PRD-17; MOD-MAN-007 | `apps/api/src/observabilidade.test.ts` | 1 aprovado |
| T-API-009 | Papel da equipe: transação, vínculos, autorrebaixamento e último administrador. | Integração de componente | PRD-02 | `apps/api/src/papel-equipe.test.ts` | 12 aprovados |
| T-API-010 | Senha provisória: bloqueios, troca, sessão nova, papel, inatividade e JWT. | Integração HTTP | PRD-01 | `apps/api/src/senha-provisoria.test.ts` | 14 aprovados |

## Mobile

| ID | Funcionalidade e objetivo | Tipo | Critério relacionado | Localização | Status em 24/11/2026 |
| --- | --- | --- | --- | --- | --- |
| T-MOB-001 | Build: recusar API ausente/local/insegura e exigir mapas de código quando monitoramento está ativo. | Unitário/configuração | PRD-17 | `apps/mobile/tests/build.test.ts` | 2 aprovados |
| T-MOB-002 | Diagnóstico: não incluir credenciais, respostas, contas ou valores locais. | Unitário | PRD-17; segurança | `apps/mobile/tests/diagnostico.test.ts` | 1 aprovado |
| T-MOB-003 | Isolamento: separar servidores, identidades, sessões, snapshots, filas e respostas concorrentes. | Integração local | PRD-01, PRD-07 e PRD-10 | `apps/mobile/tests/isolamento.test.ts` | 24 aprovados |
| T-MOB-004 | Progresso local: confirmação sem reaplicar, compra recusada e migração sem duplicação. | Unitário | PRD-05 e PRD-10 | `apps/mobile/tests/progresso-local.test.ts` | 3 aprovados |
| T-MOB-005 | Atividade incompleta: apresentar recuperação em vez de quebrar a tela. | Componente | PRD-14 | `apps/mobile/tests/ui/atividades-professor.test.tsx` | Parte dos 117 testes UI |
| T-MOB-006 | Avisos no início: mostrar prévia e abrir a lista completa. | Componente | PRD-16 | `apps/mobile/tests/ui/avisos-inicio.test.tsx` | Parte dos 117 testes UI |
| T-MOB-007 | Entrada: rejeitar código inválido, formatar código e enviar PIN uma vez. | Componente | PRD-01 | `apps/mobile/tests/ui/entrada.test.tsx` | Parte dos 117 testes UI |
| T-MOB-008 | Jogos: renderizar as fases reais do catálogo. | Componente parametrizado | PRD-04 | `apps/mobile/tests/ui/jogos.test.tsx` | Parte dos 117 testes UI |
| T-MOB-009 | Monitoramento: ausência de DSN não impede a abertura. | Componente | PRD-17; MOD-MAN-007 | `apps/mobile/tests/ui/monitoramento.test.tsx` | Parte dos 117 testes UI |

## Web e documentação

| ID | Funcionalidade e objetivo | Tipo | Critério relacionado | Localização | Status em 24/11/2026 |
| --- | --- | --- | --- | --- | --- |
| T-WEB-001 | Preservar a indicação principal do núcleo quando o arredondamento empata dois jeitos. | Contrato | PRD-11 | `scripts/aprendizagem-web.test.ts` | 1 aprovado |
| T-DOC-001 | Regenerar rastreabilidade, conferir 3.052 links e consistência de datas/aprovação dos ADRs. | Verificação documental | MOD-MAN-003 | `scripts/verificar-documentacao.mjs` | Aprovado |

## Resultado esperado comum

Os casos aprovados devem terminar sem exceção e com código zero. Recusas esperadas precisam acontecer antes de consultas ou escritas indevidas. Nos testes de sincronização, respostas antigas não podem contaminar a identidade ativa; nos testes de domínio, app e painel devem chegar ao mesmo resultado com os mesmos dados.
