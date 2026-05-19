# Skill: atualizar-painel

Registra métricas mensais do cliente e gera resumo de performance.

---

## Fluxo

1. Identificar o cliente
2. Solicitar dados do período (Instagram, Google, tráfego)
3. Gerar resumo comparativo (se tiver dados do mês anterior)
4. Salvar relatório em `agencia-marketing/clientes/NOME/`
   Nome: `relatorio-AAAA-MM.md`

## Formato do relatório

```markdown
## Relatório de Performance — [Cliente] — [Mês/Ano]

### Instagram
| Métrica | Resultado |
|---------|-----------|
| Seguidores (início → fim) | X → Y (+Z%) |
| Alcance total | X pessoas |
| Engajamento médio | X% |
| Posts publicados | X |

### Google Meu Negócio
| Métrica | Resultado |
|---------|-----------|
| Visualizações | X |
| Cliques para ligar | X |
| Avaliações novas | X |
| Nota atual | X.X ⭐ |

### Destaques do mês
- [O que funcionou melhor]

### Pontos de atenção
- [O que precisa melhorar]

### Próximos passos
- [ ] [Ação sugerida]
```
