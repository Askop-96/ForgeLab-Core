# GUIA USO DO PROJETO (SIMPLES)

Este arquivo mostra a melhor forma de usar o projeto completo
(.codex + .specify), do pequeno ao grande, com exemplos e o que acontece.

## Mapa rapido (o que e cada pasta)
- `.claude/commands/` ou `.codex/prompts/` = comandos do Codex (ex: /speckit.specify, /speckit.plan)
- `.specify/` = templates, scripts e memoria (constitution)
- `specs/` = onde cada feature fica (criado pelo create-new-feature)

## Use isto para isto (comandos principais)
### Comandos /speckit (Codex)
- /speckit.specify -> cria branch + spec.md e preenche a especificacao
- /speckit.clarify -> faz perguntas e melhora a spec
- /speckit.plan -> cria plan.md + pesquisa + data model + contracts + quickstart
- /speckit.wbs -> cria wbs.md (decomposicao hierarquica)
- /speckit.tasks -> cria tasks.md
- /speckit.microtasks -> cria micro-tasks.md (mais detalhado)
- /speckit.atomicmicrotasks -> cria atomic-micro-tasks.md (mais detalhado)
- /speckit.minimumatomicmicrotasks -> cria minimum-atomic-micro-tasks.md (maximo detalhe)
- /speckit.analyze -> verifica consistencia (spec/plan/tasks)
- /speckit.checklist -> cria checklist de qualidade de requisitos
- /speckit.implement -> executa tasks.md (implementacao)
- /speckit.taskstoissues -> cria issues no GitHub a partir de tasks.md
- /speckit.constitution -> preenche/atualiza constitution.md

### Scripts PowerShell (equivalentes)
- create-new-feature.ps1 -> cria branch + spec.md
- setup-plan.ps1 -> cria plan.md
- check-prerequisites.ps1 -> valida estrutura e lista docs
- update-agent-context.ps1 -> atualiza arquivos de agente

## Sequencias recomendadas
### Projeto pequeno (1 feature)
1) /speckit.specify "Minha feature"
2) /speckit.clarify (opcional, se tiver duvidas)
3) /speckit.plan
4) /speckit.wbs (opcional, para decompor)
5) /speckit.tasks
6) /speckit.microtasks (opcional, para detalhar)
7) /speckit.atomicmicrotasks (opcional, zoom profundo)
8) /speckit.minimumatomicmicrotasks (opcional, zoom maximo)
9) /speckit.analyze (opcional, para checar)
10) /speckit.implement

### Projeto medio (2 a 5 features)
Repita o fluxo pequeno para cada feature.
Cada feature vira uma pasta em `specs/<branch>/`.

### Projeto grande (muitas features em paralelo)
- Mesmo fluxo.
- Para trocar de feature: mude o branch ou defina SPECIFY_FEATURE.

## O que acontece em cada passo (tosco e direto)
- specify: cria o branch e escreve a spec.md
- clarify: faz perguntas e atualiza a spec.md
- plan: cria plan.md e gera docs de design
- wbs: cria wbs.md (camadas Produto > App > Dominio > Feature > etc)
- tasks: cria tasks.md em formato de checklist
- microtasks: cria micro-tasks.md (quebra cada task em passos menores)
- atomicmicrotasks: cria atomic-micro-tasks.md (passos atomicos)
- minimumatomicmicrotasks: cria minimum-atomic-micro-tasks.md (menor passo)
- analyze: mostra erros e faltas entre spec/plan/tasks
- checklist: cria um checklist de qualidade de requisitos
- implement: executa o arquivo mais granular (minimum > atomic > micro > tasks)
- implement: salva evidencias em `specs/<feature>/changes/` e marca [X] so depois do diff/registro
- taskstoissues: cria issues no GitHub (so se o remote for GitHub)

## Exemplos rapidos
```text
/speckit.specify "Login simples"
/speckit.plan
/speckit.wbs
/speckit.tasks
/speckit.microtasks
/speckit.atomicmicrotasks
/speckit.minimumatomicmicrotasks
/speckit.implement
```

```text
create-new-feature.ps1 "Login simples" -ShortName "login"
setup-plan.ps1
check-prerequisites.ps1 -IncludeTasks
update-agent-context.ps1 -AgentType codex
```

## O que pode apagar ou mudar (simples)
### constitution.md
- Scripts PowerShell: NAO usam.
- Prompts /speckit: usam sim (plan, analyze, constitution).
Se voce nao usa /speckit, pode remover.
Se usa /speckit, mantenha ou ajuste os caminhos nos prompts.

### templates (.specify/templates)
- spec-template.md: se faltar, create-new-feature cria spec.md vazio.
- plan-template.md: se faltar, setup-plan cria plan.md vazio.
- tasks-template.md: tasks precisa dele para estrutura.
- micro-tasks-template.md: microtasks usa, mas tem fallback simples.
- atomic-micro-tasks-template.md: atomicmicrotasks usa, mas tem fallback simples.
- minimum-atomic-micro-tasks-template.md: minimumatomicmicrotasks usa, mas tem fallback simples.
- wbs-template.md: wbs usa, mas tem fallback simples.
- checklist-template.md: checklist usa, mas tem fallback simples.
- agent-file-template.md: update-agent-context falha sem ele.

### mudar pastas/nomes
Pode, mas ajuste referencias em:
- .specify/scripts/powershell/*.ps1
- .claude/commands/*.md (ou .codex/prompts/*.md)
- qualquer doc que cite esses caminhos

Se nao ajustar, os comandos falham ou geram arquivos vazios.

## Regra simples de ouro
Se voce mudou nome de pasta ou arquivo, procure esse nome em:
- `.specify/scripts/powershell/`
- `.claude/commands/` (ou `.codex/prompts/`)
E atualize tudo.

## Separacao do projeto real
- Nada de codigo do projeto real dentro de `spec-kit/`.
- O caminho real do projeto deve estar em **Project Root Path** no plan.md.
