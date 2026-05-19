# Segundo Cérebro Empresarial

Sistema de automação com IA para agências de marketing e empresas, construído sobre o Claude Code.

## O que é este sistema?

Em vez de explicar ao Claude quem são seus clientes e como sua empresa opera toda vez que você abre uma conversa, aqui você define isso **uma vez** — e o Claude sempre trabalha dentro desse contexto.

O sistema é dividido em dois módulos:
- **`agencia-marketing/`** — gestão de clientes, criação de conteúdo, social media
- **`automacao-empresarial/`** — processos internos, times, relatórios, onboarding

---

## Instalação

### Pré-requisitos

- [Claude Code](https://claude.ai/code) instalado
- Git instalado

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/SEU-USUARIO/segundo-cerebro-empresarial
cd segundo-cerebro-empresarial

# 2. Abra no Claude Code
claude .
```

Pronto. O Claude já carrega o `CLAUDE.md` automaticamente e entende como o sistema funciona.

---

## Configuração inicial

### 1. Defina sua empresa

Edite os arquivos `COMPANY.md` de cada módulo com os dados do seu negócio:

- `agencia-marketing/COMPANY.md` — nome da agência, nicho, serviços
- `automacao-empresarial/COMPANY.md` — nome da empresa, estrutura de times

### 2. Adicione seu primeiro cliente

Copie a pasta de exemplo e preencha com dados reais:

```
agencia-marketing/clientes/_EXEMPLO/   ← copie esta pasta
agencia-marketing/clientes/nome-do-cliente/   ← renomeie e preencha
```

Preencha:
- `CLIENTE.md` — perfil, posicionamento, tom de voz
- `PALETA.md` — cores, fontes, identidade visual

### 3. Use os comandos slash

```
/carrossel        → cria roteiro de carrossel para Instagram
/novo-cliente     → onboarding de novo cliente
/conteudo-instagram → gera pauta de conteúdo
/social-post      → cria post para redes sociais
/blog-post        → cria post de blog
/landing-page     → cria estrutura de landing page
/google-review    → responde avaliações do Google
/rastreio-utm     → gera links com UTM
/dashboard-update → atualiza painel de métricas
```

---

## Estrutura do sistema

```
segundo-cerebro-empresarial/
├── .claude/
│   ├── settings.json          # Permissões do Claude Code
│   └── skills/                # Comandos slash globais
│       ├── carrossel/
│       ├── novo-cliente/
│       └── ...
├── agencia-marketing/
│   ├── COMPANY.md             # Dados da sua agência
│   ├── agents/                # Agentes especializados
│   │   ├── gerente-cliente/
│   │   ├── social-media/
│   │   └── ...
│   ├── clientes/              # Um subfolder por cliente
│   │   └── _EXEMPLO/          # Cliente fictício de referência
│   ├── skills/                # Skills específicas da agência
│   └── teams/                 # Times e responsabilidades
├── automacao-empresarial/
│   ├── COMPANY.md             # Dados da sua empresa
│   ├── agents/                # Agentes de gestão
│   ├── tasks/                 # Processos recorrentes
│   └── teams/                 # Times internos
├── CLAUDE.md                  # Instruções centrais (lidas pelo Claude)
└── .gitignore                 # Protege dados sensíveis
```

---

## Como personalizar

### Criar uma nova skill

```
/criar-skill nome-da-nova-skill
```

O Claude vai criar o arquivo `SKILL.md` com a estrutura correta.

### Adicionar um agente

Crie um arquivo `AGENTS.md` dentro de `agencia-marketing/agents/novo-agente/` e descreva o papel, responsabilidades e como o Claude deve se comportar ao assumir esse papel.

### Adicionar um cliente

1. Duplique `agencia-marketing/clientes/_EXEMPLO/`
2. Renomeie para o handle do cliente (ex: `joaosilva`)
3. Preencha `CLIENTE.md` e `PALETA.md`
4. Crie subpastas conforme os canais: `01-site/`, `02-instagram/`, `03-google/`

---

## Segurança

Nunca faça commit de tokens, senhas ou credenciais. O `.gitignore` já protege os padrões mais comuns. Se precisar armazenar uma credencial localmente, crie um arquivo `credenciais.md` em qualquer pasta — ele já está no `.gitignore`.

---

## Licença

MIT — use, modifique e redistribua livremente.
