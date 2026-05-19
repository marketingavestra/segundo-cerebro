# Skill: criar-skill

Cria uma nova skill para o sistema com a estrutura correta.

---

## Quando usar

Sempre que o usuário pedir para:
- "criar uma nova skill"
- "adicionar comando /nome"
- "criar skill de [tarefa]"

---

## Fluxo

### Passo 1 — Entender a skill

Perguntar ao usuário:
1. Qual é o nome da skill? (será o nome do comando `/`)
2. Qual tarefa essa skill executa?
3. Em qual pasta fica? (`.claude/skills/` ou `agencia-marketing/skills/` ou `automacao-empresarial/skills/`)
4. Quais informações são necessárias para executar a skill?

### Passo 2 — Criar a pasta e o arquivo

Criar:
```
PASTA-ESCOLHIDA/NOME-DA-SKILL/SKILL.md
```

### Passo 3 — Estrutura do SKILL.md

O arquivo deve conter:

```markdown
# Skill: nome-da-skill

[Descrição em uma linha]

---

## Quando usar

[Frases que disparam essa skill]

---

## Informações necessárias

[O que é preciso saber antes de executar]

---

## Passo a Passo

[Como executar a skill — etapas claras]

---

## Formato de entrega

[Como entregar o resultado ao usuário]
```

### Passo 4 — Confirmar

Exibir o arquivo criado e perguntar se o usuário quer ajustar algo.

---

## Regras

- Nome da skill em kebab-case (letras minúsculas, hífens)
- Sempre incluir a seção "Quando usar" com frases que o usuário pode digitar
- Ser específico sobre o que a skill faz — sem ambiguidades
