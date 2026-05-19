# Skill: resumir-call

Processa transcrição ou anotações de reunião e gera ata estruturada.

---

## Fluxo

1. Identificar o cliente da reunião
2. Receber o texto da call (transcrição, gravação resumida ou anotações)
3. Gerar ata no formato padrão
4. Salvar em `agencia-marketing/clientes/NOME/` com nome `call-AAAA-MM-DD.md`

## Formato de entrega

```markdown
## Ata de Reunião — [Cliente] — [Data]

### Participantes
- [Nome] ([papel])

### Pontos discutidos
- [Item 1]
- [Item 2]

### Decisões tomadas
- [Decisão 1]

### Próximos passos
- [ ] [Ação] — [Responsável] — Prazo: [data]

### Novas demandas
- [Item que surgiu e precisa de atenção]
```

## Regras

- Ser fiel ao que foi dito — não inventar decisões
- Próximos passos sempre com responsável (agência ou cliente)
- Se prazo não foi mencionado, deixar em branco — não assumir
