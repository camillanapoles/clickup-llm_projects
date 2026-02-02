# Documentação do Projeto LLM Projects

## Estrutura de Documentação

Este diretório contém a documentação do orquestrador multi-agente e seus conectores MCP.

### Documentos Principais

#### 📊 [Inventário de Pipelines CI/CD](ci-cd-pipeline-inventory.md)
Mapeamento completo dos pipelines de CI/CD relevantes para o orquestrador, incluindo:
- Lista de pipelines por repositório e plataforma
- Priorização MVP vs. Expansão Futura
- Requisitos do conector MCP de CI/CD
- Modelo de dados para memória compartilhada
- Eventos que geram tasks/atualizações no ClickUp

**Status**: 🔄 Em Construção - Aguardando contribuições do time

#### 📝 [Questionário de Mapeamento CI/CD](ci-cd-survey-template.md)
Template para que membros do time documentem pipelines sob sua responsabilidade.

**Como usar**:
1. Copie o template
2. Preencha para cada repositório relevante
3. Submeta via PR ou documento compartilhado

---

## Como Contribuir

### Para Mapear Pipelines CI/CD

1. **Identifique seus repositórios**: Quais repos estão sob sua responsabilidade?
2. **Use o questionário**: Abra `ci-cd-survey-template.md` e preencha as informações
3. **Submeta as informações**: 
   - Opção 1: Crie um PR adicionando `docs/surveys/ci-cd-survey-[seu-repo].md`
   - Opção 2: Edite diretamente o `ci-cd-pipeline-inventory.md`
   - Opção 3: Compartilhe por mensagem com o coordenador do projeto

### Priorização MVP

Use os seguintes critérios para classificar pipelines:

**✅ MVP (Prioridade Alta)**:
- Pipelines de produção críticos
- Repositórios com deploy frequente
- Serviços que precisam de monitoramento contínuo
- Aplicações voltadas para cliente final

**🔄 Expansão Futura (Prioridade Média)**:
- Pipelines de staging/desenvolvimento
- Repositórios de ferramentas internas
- Projetos em fase de experimentação
- Serviços com deploy menos frequente

**⏸️ Não Priorizado (Prioridade Baixa)**:
- Repositórios arquivados
- Projetos de estudo/POC
- Forks sem modificações ativas

---

## Status do Levantamento

**Última atualização**: 2026-02-02

### Estatísticas

- **Total de repositórios na organização**: 198
- **Repositórios analisados**: 1 (clickup-llm_projects)
- **Pipelines mapeados**: 0
- **Pipelines priorizados para MVP**: 0

### Próximas Ações

- [ ] Time revisar e preencher questionários
- [ ] Consolidar informações no inventário principal
- [ ] Validar priorização em reunião de alinhamento
- [ ] Definir credenciais e acessos para o orquestrador
- [ ] Iniciar desenvolvimento do conector MCP

---

## Referências

### Tasks Relacionadas (ClickUp)

- 🎯 [Tarefa atual: Mapear pipelines e ambientes](https://app.clickup.com/t/86aemkr74)
- 📋 [Tarefa mãe: Especificar conector MCP – CI/CD](https://app.clickup.com/t/86aemkpzk)
- 🏗️ [Projeto pai: Orquestrador multi-agente](https://app.clickup.com/t/86aekwj65)

### Conectores MCP Relacionados

- ClickUp (tasks e docs)
- Git / Repositórios e PRs
- Chat/Comunicação síncrona
- Integrações A2A com agentes externos

### Documentação Externa

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitLab CI/CD Documentation](https://docs.gitlab.com/ee/ci/)

---

## Contato

Para dúvidas sobre este levantamento:
- Comente na [task do ClickUp](https://app.clickup.com/t/86aemkr74)
- Entre em contato com o Orquestrador LLM Projects

