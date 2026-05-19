# Skill: novo-cliente

Conduz o processo de onboarding de um novo cliente para a agência.

---

## Quando usar

Sempre que o usuário pedir para:
- "adicionar novo cliente"
- "onboarding do cliente"
- "cadastrar cliente"

---

## Fluxo de onboarding

Execute os passos na ordem abaixo:

### Passo 1 — Coletar informações básicas

Pergunte ao usuário:
1. Nome do cliente / marca
2. Handle do Instagram (ou nome para usar como ID da pasta)
3. Nicho / segmento de mercado
4. Serviços contratados com a agência
5. Responsável da agência para esse cliente

### Passo 2 — Criar estrutura de pastas

Criar em `agencia-marketing/clientes/NOME-DO-CLIENTE/`:
```
├── CLIENTE.md
├── PALETA.md
├── 01-site/
├── 02-instagram/
│   └── carrosseis/
├── 03-google/
└── 04-trafego/
```

### Passo 3 — Preencher CLIENTE.md

Com base nas informações coletadas, criar o `CLIENTE.md` com:
- Perfil básico (nome, Instagram, nicho, status)
- Posicionamento (o que vende, para quem, diferencial)
- Tom de voz (adjetivos que definem a comunicação)
- Serviços contratados

### Passo 4 — Preencher PALETA.md

Perguntar ao usuário ou solicitar que envie:
- Cor primária (hex)
- Cor secundária (hex)
- Cor de fundo (hex)
- Fontes (se souber)
- Referências visuais (perfis similares, marcas que admira)

### Passo 5 — Confirmar

Exibir resumo do que foi criado e confirmar com o usuário que está correto.

---

## Regras

- Nunca criar pasta de cliente sem `CLIENTE.md` preenchido
- Usar apenas letras minúsculas e hífens no nome da pasta
- Sempre confirmar com o usuário antes de finalizar
