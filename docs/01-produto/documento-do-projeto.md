# Documento do projeto — Modolume

Atualizado em 24/11/2026. Este documento consolida a visão vigente do projeto. Requisitos detalhados ficam nos [PRDs de módulo](../02-modulos/README.md), decisões técnicas nos [ADRs](../03-decisoes/%C3%8Dndice%20de%20ADRs.md) e o vínculo com código e testes na [matriz de rastreabilidade](../08-engenharia/matriz.md).

## Contexto e problema

O Modolume conecta a prática do aluno às decisões pedagógicas do professor. O aluno resolve atividades de Matemática em formatos diferentes no aplicativo móvel; o sistema registra como ele interage com essas atividades e transforma as jogadas em indicadores para o professor.

O projeto procura reduzir três dificuldades observadas na documentação de origem: a pouca visibilidade sobre os formatos em que cada aluno encontra dificuldade, o planejamento pedagógico sem evidências contínuas da turma e as barreiras de atividades exclusivamente textuais. O produto não pretende rotular o aluno, substituir o professor nem transformar seus indicadores em nota oficial.

## Justificativa e proposta de valor

Uma nota final mostra o resultado, mas não explica se o formato da atividade contribuiu para a dificuldade. O Modolume preserva dados como acerto de primeira, tentativas, uso de dica, tempo e formato da atividade para apoiar uma leitura pedagógica mais específica.

A proposta de valor é fechar o ciclo entre prática e intervenção: o aluno pratica, o sistema organiza evidências, o professor identifica necessidades, planeja uma ação e pode devolver uma nova atividade ao aplicativo.

## Objetivos

### Objetivo geral

Apoiar professores na adaptação de aulas e atividades a partir de evidências produzidas durante a prática do aluno, mantendo uma experiência acessível e não punitiva.

### Objetivos específicos

- oferecer missões de Matemática com manipulação direta e diferentes formatos de atividade;
- registrar progresso e jogadas mesmo quando o aparelho está sem conexão;
- consolidar indicadores por aluno e turma sem criar ranking entre estudantes;
- permitir que o professor planeje aulas, publique atividades e registre avaliações;
- preservar consistência entre aplicativo, API, painel e núcleo compartilhado;
- oferecer recursos de acessibilidade e uma apresentação compreensível sem depender apenas de cor.

## Público, stakeholders e responsabilidades

| Parte interessada | Relação com o projeto | Responsabilidade ou interesse confirmado |
| --- | --- | --- |
| Aluno | Usuário do aplicativo | Realiza missões, acompanha o próprio progresso e recebe atividades e devolutivas. |
| Professor | Usuário do painel | Acompanha alunos e turmas, planeja aulas, publica atividades e avalia entregas. |
| Coordenação | Usuária do portal da equipe | Acompanha a escola e administra vínculos entre professores e turmas. |
| Administrador | Usuário do portal da equipe | Administra usuários, turmas, alunos, papéis e registros. |
| Família | Destinatária de relatório | Acompanha a evolução compartilhada pelo aluno ou pela escola. |
| Escola parceira | Ambiente de validação | Participa da validação institucional. Turmas, séries e participantes ainda precisam de confirmação formal. |
| Equipe do projeto e orientação acadêmica | Desenvolvimento e validação | Mantêm o produto, a documentação e as decisões acadêmicas e técnicas. |

## Escopo

### Dentro do escopo atual

- aplicativo Android e iOS para o aluno, com 8 mapas e 28 missões de Matemática;
- gamificação por pontos de luz, estrelas, constelações, desafios e itens de personalização;
- progresso local, fila offline, sincronização e isolamento por aluno e ambiente;
- autenticação individual do aluno por código e PIN;
- portal web para professor, coordenação e administrador;
- gestão de usuários, turmas, vínculos, planos de aula, atividades, avaliações e avisos;
- indicadores de aprendizagem e indicadores SMART compartilhados pelo núcleo;
- API NestJS com persistência PostgreSQL por Prisma;
- relatório compartilhável para a família e recursos de acessibilidade.

### Fora do escopo confirmado

- ranking entre alunos;
- substituição da avaliação formal ou decisão automática sobre o estudante;
- chat, videoaulas, diário escolar ou boletim;
- outras disciplinas além da Matemática do Ensino Fundamental nesta entrega;
- comparação entre escolas ou professores;
- publicação para iOS como compromisso da entrega inicial.

## Premissas e restrições

- O aluno pode usar o aplicativo com conectividade intermitente; a sincronização não pode apagar progresso local válido.
- Os dados de menores exigem tratamento compatível com LGPD e ECA. A base legal e o procedimento de consentimento ainda dependem de validação institucional.
- O conteúdo pedagógico e o alinhamento à BNCC precisam de revisão da equipe pedagógica; a presença de referências no catálogo não substitui essa validação.
- O aplicativo é o canal do aluno; o site público não oferece os jogos como produto web.
- O núcleo compartilhado é a fonte das regras que precisam produzir o mesmo resultado no app, API e painel.
- Metas de desempenho e usabilidade marcadas como “A medir” não podem ser tratadas como alcançadas.

## Módulos

| Grupo | Módulos | Situação documental |
| --- | --- | --- |
| Acesso e gestão | Autenticação, administração de usuários e gestão de turmas | PRD-01 a PRD-03, com implementação e pendências rastreadas. |
| Jornada do aluno | Missões, gamificação, experiência, perfil, acessibilidade, relatório e sincronização | PRD-04 a PRD-10. |
| Acompanhamento pedagógico | Análise de aprendizagem, painel, planejamento, atividades e avaliação | PRD-11 a PRD-15. |
| Transversal | Notificações; qualidade, segurança e restrições | PRD-16 e PRD-17. |

O índice completo, as siglas e os componentes relacionados estão em [PRDs de módulo](../02-modulos/README.md). O comportamento implementado de cada módulo está nas [fichas de engenharia](../08-engenharia/README.md).

## Tecnologias e finalidade

| Camada | Tecnologias confirmadas | Finalidade |
| --- | --- | --- |
| Monorepo | pnpm, Turborepo e TypeScript | Organizar aplicativos e pacote compartilhado, com tarefas coordenadas. |
| Aplicativo | React Native 0.88.1, Expo SDK 58 e Expo Router | Experiência nativa do aluno em Android e iOS. |
| Interface web | Next.js 15, React 19 e Tailwind CSS 4 | Site, autenticação e painéis da equipe. |
| API | NestJS 11, Zod, JWT e bcryptjs | Contratos HTTP, validação, autenticação e autorização. |
| Persistência | PostgreSQL e Prisma 6 | Dados institucionais, progresso sincronizado e migrações. |
| Núcleo | TypeScript e Zod | Catálogos, regras de negócio, validações e cálculos compartilhados. |
| Testes | Vitest, `node:test`, tsx, Jest e Testing Library | Testes de domínio, API, estado móvel e componentes. |
| Entrega | Railway/Railpack e fluxo Android do Expo/EAS | Implantação da API e geração de artefatos móveis. |

## Arquitetura

```mermaid
flowchart LR
    A[Aplicativo do aluno] -->|HTTPS e fila sincronizada| B[API NestJS]
    C[Painel web] -->|HTTPS| B
    B --> D[(PostgreSQL)]
    A --> E[Pacote core]
    B --> E
    C --> E
    A --> F[(Armazenamento local e cofre nativo)]
```

O pacote `packages/core` não depende das interfaces. O aplicativo mantém estado local por identidade e ambiente, enquanto a API confirma operações e persiste o estado institucional. A descrição de camadas, limites e fluxos está em [Arquitetura e convenções](../08-engenharia/arquitetura.md).

## Perfis de acesso

| Perfil | Canal | Permissões principais | Restrições principais |
| --- | --- | --- | --- |
| Aluno | Aplicativo | Acessar a própria conta, jogar, sincronizar o próprio progresso, ver atividades, avisos e devolutivas. | Não acessa dados de outros alunos nem rotas da equipe. |
| Professor | Web | Consultar turmas vinculadas, planejar, publicar e avaliar conteúdos próprios. | O acesso depende de vínculo atual, instituição e autoria quando aplicável. |
| Coordenação | Web | Acompanhar a escola e manter vínculos docentes. | Não assume automaticamente as operações reservadas ao administrador. |
| Administrador | Web | Gerenciar equipe, alunos, turmas, papéis e registros da própria instituição. | Não pode atuar sobre outra instituição; há proteções para autorrebaixamento e último administrador. |
| Família | Relatório | Ler o material compartilhado. | Não possui perfil autenticado próprio confirmado no sistema atual. |

## Integrações

- aplicativo e painel consomem a API por HTTPS;
- Prisma conecta a API ao PostgreSQL;
- o fluxo de recuperação pode enviar e-mail pelo provedor configurado; a entrega real depende de configuração externa;
- o mobile usa recursos nativos para armazenamento seguro, impressão/geração de PDF, compartilhamento, fala, vibração e renderização 3D;
- Sentry está preparado como monitoramento opcional, mas o envio depende da configuração do projeto externo;
- Railway/Railpack sustentam a implantação documentada da API.

## Riscos e limitações

| Risco ou limitação | Situação documentada |
| --- | --- |
| Conectividade escolar instável | Mitigada parcialmente por progresso e fila offline; aceite em múltiplos aparelhos permanece relevante. |
| Dados de menores | Requer validação institucional da base legal, consentimento e procedimentos de retenção/exclusão. |
| Indicadores com pouca amostra | O domínio sinaliza confiança; a interpretação pedagógica ainda precisa de validação. |
| Acessibilidade e desempenho | Há implementação, mas várias metas continuam “A medir” em aparelho e navegadores reais. |
| Serviços externos | E-mail, monitoramento, lojas e ambientes publicados dependem de contas e configurações fora do repositório. |
| Cobertura de ponta a ponta | Não há suíte E2E completa que percorra app, API, banco e painel reais. |

## Indicadores de sucesso

O [PRD do produto](PRD%20%E2%80%94%20Modolume.md) propõe metas para conclusão autônoma da primeira missão, regularidade de prática, tempo para o professor localizar alunos que pedem atenção, uso dos dados no planejamento e compartilhamento de relatórios. As metas são preliminares e precisam de aprovação antes da validação; por isso não são apresentadas como resultados alcançados.

## Estado atual

Na revisão documental de 24/11/2026, o repositório contém 17 PRDs, 233 requisitos rastreados, 107 histórias de usuário e 28 ADRs aceitos ou historicamente registrados. A matriz distingue requisitos implementados, parciais, pendentes e ainda não medidos.

Foram identificados 29 arquivos de teste automatizado. Na execução desta revisão, 278 testes passaram nas suítes do núcleo, API, mobile e contrato web. Isso não comprova cobertura percentual, homologação em aparelhos, PostgreSQL real ou o percurso completo em produção. Consulte [Testes automatizados](../10-testes/README.md) para comandos, resultados e lacunas.

## Pendências de validação humana

- confirmar escola, turmas, séries, participantes e período da validação;
- aprovar as metas do PRD do produto e o protocolo de coleta;
- definir e aprovar base legal, consentimento, retenção, exportação e exclusão de dados;
- validar conteúdo e interpretação dos indicadores com responsáveis pedagógicos;
- medir acessibilidade, desempenho e compatibilidade nos aparelhos e navegadores-alvo;
- homologar e-mail, monitoramento, APK/AAB e ambientes publicados sem registrar segredos na documentação.

## Fontes

- [PRD do produto](PRD%20%E2%80%94%20Modolume.md)
- [PRDs de módulo](../02-modulos/README.md)
- [Arquitetura e convenções](../08-engenharia/arquitetura.md)
- [Modelo de dados](../05-referencia/Modelo%20de%20dados.md)
- [Matriz de rastreabilidade](../08-engenharia/matriz.md)
- [Índice de ADRs](../03-decisoes/%C3%8Dndice%20de%20ADRs.md)
