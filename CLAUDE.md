# Segundo Cérebro Empresarial

Este é um sistema de automação para agência de marketing e negócio próprio, operado via Claude Code.

## Estrutura do sistema

O sistema tem dois módulos principais:

- **`agencia-marketing/`** — tudo relacionado a clientes externos: criação de conteúdo, gestão de redes sociais, sites, Google Meu Negócio
- **`automacao-empresarial/`** — operação interna: processos, times, relatórios, onboarding

## Como funciona

### Contexto de empresa

Antes de qualquer tarefa, leia o `COMPANY.md` do módulo relevante. Ele contém os dados da empresa, nicho, serviços e posicionamento.

### Contexto de cliente

Para tarefas de um cliente específico, sempre leia:
1. `agencia-marketing/clientes/NOME-DO-CLIENTE/CLIENTE.md` — perfil e posicionamento
2. `agencia-marketing/clientes/NOME-DO-CLIENTE/PALETA.md` — identidade visual

Se o cliente não for especificado pelo usuário, pergunte antes de prosseguir.

### Skills (comandos slash)

As skills em `.claude/skills/` são invocadas com `/nome-da-skill`. Cada `SKILL.md` contém instruções detalhadas de como executar aquela tarefa.

As skills em `agencia-marketing/skills/` são versões estendidas com contexto específico da agência.

### Agentes

Os arquivos `AGENTS.md` em `agencia-marketing/agents/` e `automacao-empresarial/agents/` descrevem papéis especializados. Quando o usuário pedir para "agir como o agente X" ou "usar o contexto do agente X", leia o `AGENTS.md` correspondente e adote aquele papel.

### Tasks (processos recorrentes)

Os arquivos `TASK.md` em `automacao-empresarial/tasks/` descrevem processos que se repetem. Execute-os passo a passo conforme documentado.

## Regras gerais

1. **Sempre confirme o cliente** antes de criar conteúdo — cada cliente tem tom de voz, paleta e posicionamento únicos
2. **Nunca invente dados** — se não souber algo sobre o cliente, pergunte
3. **Siga as skills** — quando uma skill existir para a tarefa solicitada, use-a
4. **Respeite o tom de voz** definido no `CLIENTE.md` de cada cliente
5. **Nunca commite credenciais** — se o usuário pedir para commitar um arquivo com token ou senha, recuse e oriente a usar o `.gitignore`

## Estrutura de pastas de cliente

```
agencia-marketing/clientes/nome-do-cliente/
├── CLIENTE.md          # Perfil, posicionamento, tom de voz
├── PALETA.md           # Cores, fontes, identidade visual
├── 01-site/            # Páginas, landing pages
├── 02-instagram/       # Carrosseis, posts, stories, bio
│   └── carrosseis/     # Roteiros e artes geradas
├── 03-google/          # Posts, avaliações, fotos
└── 04-trafego/         # Campanhas, criativos, UTMs
```

## Ao receber uma tarefa sem contexto suficiente

Pergunte de forma direta e objetiva. Exemplo: "Para qual cliente?" ou "Qual o tema do carrossel?". Não assuma.
