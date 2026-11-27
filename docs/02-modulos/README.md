# PRDs e funcionalidades por módulo

Esta pasta contém a fonte canônica dos requisitos do produto. Cada PRD agrupa funcionalidades diretamente relacionadas e registra contexto, requisitos, regras de negócio, histórias de usuário, critérios de aceite, fases, riscos, dependências e situação atual.

As descrições do comportamento implementado, com referências a código e evidências, ficam nas [fichas de engenharia por módulo](../08-engenharia/README.md). As 107 histórias de usuário podem ser navegadas pelo [índice de histórias](../09-historias-de-usuario/README.md).

| PRD | Módulo | Sigla | Componente |
| --- | --- | :---: | --- |
| [PRD-01](PRD-01%20%E2%80%94%20Autentica%C3%A7%C3%A3o%20e%20controle%20de%20acesso.md) | Autenticação e controle de acesso | AUT | App, API e web |
| [PRD-02](PRD-02%20%E2%80%94%20Administra%C3%A7%C3%A3o%20de%20usu%C3%A1rios.md) | Administração de usuários | ADM | Web e API |
| [PRD-03](PRD-03%20%E2%80%94%20Gest%C3%A3o%20de%20turmas.md) | Gestão de turmas | TUR | Web e API |
| [PRD-04](PRD-04%20%E2%80%94%20Miss%C3%B5es%20do%20aluno.md) | Missões do aluno | MIS | App e núcleo |
| [PRD-05](PRD-05%20%E2%80%94%20Gamifica%C3%A7%C3%A3o.md) | Gamificação | GAM | App, API e núcleo |
| [PRD-06](PRD-06%20%E2%80%94%20Experi%C3%AAncia%20do%20aluno.md) | Experiência do aluno | ALU | App |
| [PRD-07](PRD-07%20%E2%80%94%20Perfil%20e%20personaliza%C3%A7%C3%A3o.md) | Perfil e personalização | PER | App e API |
| [PRD-08](PRD-08%20%E2%80%94%20Acessibilidade.md) | Acessibilidade | ACE | App e web |
| [PRD-09](PRD-09%20%E2%80%94%20Relat%C3%B3rio%20para%20a%20fam%C3%ADlia.md) | Relatório para a família | REL | App |
| [PRD-10](PRD-10%20%E2%80%94%20Hist%C3%B3rico%20e%20sincroniza%C3%A7%C3%A3o.md) | Histórico e sincronização | HIS | App e API |
| [PRD-11](PRD-11%20%E2%80%94%20An%C3%A1lise%20de%20aprendizagem.md) | Análise de aprendizagem | APR | Núcleo, app e web |
| [PRD-12](PRD-12%20%E2%80%94%20Painel%20do%20professor.md) | Painel do professor | PRF | Web e API |
| [PRD-13](PRD-13%20%E2%80%94%20Planejamento%20de%20aulas.md) | Planejamento de aulas | PLA | Web e API |
| [PRD-14](PRD-14%20%E2%80%94%20Atividades%20do%20professor.md) | Atividades do professor | ATI | Web, API e app |
| [PRD-15](PRD-15%20%E2%80%94%20Avalia%C3%A7%C3%A3o%20e%20feedback.md) | Avaliação e feedback | AVA | Web, API e app |
| [PRD-16](PRD-16%20%E2%80%94%20Notifica%C3%A7%C3%B5es.md) | Notificações | NOT | App, API e web |
| [PRD-17](PRD-17%20%E2%80%94%20Qualidade%2C%20seguran%C3%A7a%20e%20restri%C3%A7%C3%B5es.md) | Qualidade, segurança e restrições | Várias | Todo o sistema |

## Padrão de manutenção

- Requisito: `MOD-<SIGLA>-<NNN>`.
- História: `HU-<SIGLA>-<NN>`.
- Critério: `CA-NN`, numerado dentro da história no PRD.
- Regra de negócio: `RN-NN`, única no conjunto de PRDs.
- Situação: `Implementado`, `Parcial`, `Pendente` ou `A medir`.

Ao mudar comportamento esperado, atualize primeiro o PRD e depois a implementação. Quando a mudança alterar uma decisão técnica relevante, registre um novo ADR. Depois, execute `node scripts/gerar-rastreabilidade.mjs` e `node scripts/verificar-documentacao.mjs`.
