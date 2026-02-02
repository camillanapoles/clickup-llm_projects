# Questionário: Mapeamento de Pipelines CI/CD

## Instruções

Por favor, preencha este questionário para cada repositório sob sua responsabilidade que possua pipelines de CI/CD. Isso nos ajudará a construir um inventário completo para o conector MCP do orquestrador.

---

## Informações Básicas do Repositório

**Nome do Repositório**: ___________________________

**URL do Repositório**: ___________________________

**Sua função no projeto**: ☐ Dev Lead  ☐ DevOps  ☐ Contributor  ☐ Outro: _______

**Status do projeto**: ☐ Produção  ☐ Staging  ☐ Desenvolvimento  ☐ Arquivado

---

## Plataforma de CI/CD

Qual(is) plataforma(s) de CI/CD este repositório utiliza?

- ☐ GitHub Actions
- ☐ GitLab CI/CD
- ☐ Jenkins
- ☐ CircleCI
- ☐ Travis CI
- ☐ Azure Pipelines
- ☐ AWS CodePipeline
- ☐ Outra: _______________

---

## Pipelines Existentes

Para cada pipeline, preencha:

### Pipeline #1

**Nome do Pipeline**: ___________________________

**Arquivo de configuração**: ___________________________ (ex: `.github/workflows/deploy.yml`)

**Tipo de Pipeline** (marque todos que se aplicam):
- ☐ Build
- ☐ Testes automatizados
- ☐ Linting / Code Quality
- ☐ Security Scan
- ☐ Deploy
- ☐ Release / Publicação de artefatos
- ☐ Outro: _______________

**Quando é executado?**
- ☐ Push em branch específica(s): _______________
- ☐ Pull Request
- ☐ Manual (workflow_dispatch)
- ☐ Agendado (cron): _______________
- ☐ Tag/Release
- ☐ Outro: _______________

**Ambientes de destino** (se aplicável):
- ☐ Development
- ☐ Staging / QA
- ☐ Production
- ☐ Outro: _______________

**Artefatos gerados** (se aplicável):
- Exemplo: imagens Docker, pacotes npm, binários, relatórios de teste
- _______________________________________________

**Duração típica da execução**: _______ minutos

**Frequência de execução**: 
- ☐ Múltiplas vezes por dia
- ☐ Diariamente
- ☐ Semanalmente
- ☐ Sob demanda
- ☐ Outro: _______________

**Taxa de sucesso aproximada**: _______%

---

### Pipeline #2

_Copie a seção acima para cada pipeline adicional_

---

## Priorização para MVP do Orquestrador

Considerando o MVP do orquestrador multi-agente, como você classificaria este repositório e seus pipelines?

**Prioridade**:
- ☐ ✅ **ALTA (MVP)** - Essencial para o orquestrador funcionar no primeiro release
- ☐ 🔄 **MÉDIA (Expansão Futura)** - Importante mas pode ser integrado posteriormente
- ☐ ⏸️ **BAIXA (Não Priorizado)** - Não relevante para o orquestrador no momento

**Justificativa da priorização**:
_______________________________________________
_______________________________________________

---

## Requisitos e Integrações

**Quais operações o orquestrador deveria poder fazer com esses pipelines?** (marque todos que se aplicam)

- ☐ Consultar status da última execução
- ☐ Listar histórico de execuções
- ☐ Acionar nova execução (com parâmetros)
- ☐ Recuperar logs de execução
- ☐ Baixar artefatos gerados
- ☐ Obter resultados de testes
- ☐ Cancelar execução em andamento
- ☐ Receber notificações de mudança de status
- ☐ Promover build entre ambientes
- ☐ Fazer rollback de deploy
- ☐ Outro: _______________

**Essas operações requerem permissões especiais?**
- ☐ Sim, descreva: _______________________________________________
- ☐ Não

---

## Eventos e Notificações

**Quais eventos desses pipelines deveriam criar ou atualizar tasks no ClickUp?**

| Evento | Criar Task | Atualizar Task | Prioridade da Task | Assignee Sugerido |
|--------|------------|----------------|-------------------|-------------------|
| Build falhou | ☐ | ☐ | ☐ Urgente ☐ Alta ☐ Normal | ____________ |
| Deploy para produção | ☐ | ☐ | ☐ Urgente ☐ Alta ☐ Normal | ____________ |
| Testes falharam | ☐ | ☐ | ☐ Urgente ☐ Alta ☐ Normal | ____________ |
| Security scan encontrou vulnerabilidades | ☐ | ☐ | ☐ Urgente ☐ Alta ☐ Normal | ____________ |
| Pipeline executando há muito tempo | ☐ | ☐ | ☐ Urgente ☐ Alta ☐ Normal | ____________ |
| Outro: ____________ | ☐ | ☐ | ☐ Urgente ☐ Alta ☐ Normal | ____________ |

---

## Dependências e Contexto

**Este pipeline tem dependências críticas?** (ex: AWS credentials, database connections, external services)
_______________________________________________
_______________________________________________

**Existem problemas conhecidos ou limitações?**
_______________________________________________
_______________________________________________

**Documentação existente** (links):
- Pipeline: _______________________________________________
- Infraestrutura: _______________________________________________
- Runbooks: _______________________________________________

---

## Informações de Contato

**Pessoa responsável pelo pipeline**: ___________________________

**Email**: ___________________________

**Melhor forma de contato para dúvidas**: ___________________________

---

## Observações Adicionais

Qualquer informação adicional relevante sobre este repositório/pipeline que devemos saber?

_______________________________________________
_______________________________________________
_______________________________________________

---

**Data de preenchimento**: ___ / ___ / ______

**Obrigado pela colaboração! 🚀**

---

## Como Enviar

Após preencher:
1. Salve este arquivo como `ci-cd-survey-[nome-do-repo].md`
2. Faça um PR para o repositório `clickup-llm_projects` na pasta `docs/surveys/`
3. Ou envie por mensagem direta para o responsável pelo levantamento
4. Ou preencha diretamente no documento compartilhado (se disponível)

