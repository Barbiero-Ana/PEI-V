# Cobertura e lacunas

## O que está coberto

- regras centrais de missões, gamificação, aprendizagem, indicadores, progresso, publicação e validação;
- autorização por papel, instituição, vínculo, autoria, estado da turma e versão de sessão;
- ciclo de transferência, encerramento e reabertura do aluno;
- isolamento local entre alunos e ambientes, migração, concorrência e idempotência da fila;
- componentes móveis de entrada, avisos, jogos, atividades e monitoramento;
- contrato entre cálculo de aprendizagem e apresentação web;
- reprodutibilidade das fichas de requisito, links e datas dos ADRs.

## Limites da evidência atual

- Não há medição de cobertura de linhas, ramos ou funções.
- Os 73 testes da API usam banco simulado; não comprovam Prisma, PostgreSQL, migrações nem rollback real.
- Os testes mobile não comprovam gestos, vibração, fala, impressão, compartilhamento ou 3D em aparelho físico.
- Os testes de componente não comprovam acessibilidade com TalkBack/VoiceOver, contraste medido ou desempenho.
- O contrato web é específico; não há suíte de navegador cobrindo os painéis de professor, coordenação e administrador.
- Serviços externos de e-mail, Sentry, Railway, Google Play e EAS não são exercitados pelas suítes locais.
- Uma execução aprovada não significa que todos os critérios marcados `[x]` tenham um teste automatizado dedicado.

## Oportunidades críticas

| ID | Módulo | Cenário ausente ou incompleto | Tipo recomendado | Prioridade documental |
| --- | --- | --- | --- | --- |
| LAC-TEST-001 | Acesso e jornada completa | Entrar no app, sincronizar com API e refletir a jogada no painel usando banco real. | E2E | Alta |
| LAC-TEST-002 | Web | Fluxos de professor, coordenação e administrador em navegador, incluindo autorização e formulários. | E2E de navegador | Alta |
| LAC-TEST-003 | Sincronização | Dois aparelhos reais offline, reconexão em ordens diferentes, compras e respostas antigas. | Homologação/E2E | Alta |
| LAC-TEST-004 | Banco | Migrações desde base limpa e versão anterior, privilégios, concorrência e rollback. | Integração PostgreSQL | Alta |
| LAC-TEST-005 | Acessibilidade | TalkBack/VoiceOver, teclado, foco, texto ampliado, contraste e redução de movimento. | Automação + homologação | Alta |
| LAC-TEST-006 | Desempenho | Abertura do app, resposta a gestos, latência de API e painel com volume representativo. | Medição | Média |
| LAC-TEST-007 | Relatório | Geração, conteúdo, compartilhamento e privacidade do PDF em Android/iOS. | Integração em aparelho | Média |
| LAC-TEST-008 | Serviços externos | Recuperação de acesso por e-mail e monitoramento com configuração de homologação. | Integração controlada | Média |
| LAC-TEST-009 | Conteúdo pedagógico | Validade das missões, BNCC e interpretação dos indicadores com equipe pedagógica. | Validação humana | Alta |
| LAC-TEST-010 | Compatibilidade | Navegadores suportados e versões Android/iOS assumidas pelo Expo adotado. | Matriz de compatibilidade | Média |

## Inconsistências encontradas

- O inventário histórico em `docs/06-desenvolvimento/Testes e verificações.md` afirmava que não havia suítes próprias de mobile/web. O código atual possui 9 arquivos mobile e 1 contrato web; o documento histórico foi substituído por um apontamento para este diretório.
- Registros datados de 11/11/2026 mencionam 152 testes. Eles continuam válidos como evidência daquela execução, mas não representam o inventário de 24/11/2026, que executou 278 testes.
- O comando agregado `pnpm.cmd test` ficou bloqueado antes da execução por decisões pendentes em `allowBuilds`. As suítes diretas passaram; a configuração agregada ainda precisa ser normalizada pela equipe.

## Informações que exigem validação humana

- metas de sucesso e critérios de aprovação da validação institucional;
- interpretação pedagógica dos indicadores e conteúdo das missões;
- base legal, consentimento, retenção, exportação e exclusão de dados de menores;
- aceite visual e acessível em aparelhos e navegadores-alvo;
- comportamento dos ambientes publicados e dos serviços externos;
- prioridade e responsável por cada lacuna deste documento.
