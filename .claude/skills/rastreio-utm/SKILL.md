# Skill: rastreio-utm

Gera links com parâmetros UTM para rastreamento de campanhas de marketing.

---

## Quando usar

Sempre que o usuário pedir para:
- "criar link com UTM"
- "gerar link rastreado"
- "UTM para a campanha"

---

## Informações necessárias

1. **URL de destino** — qual página o link vai abrir?
2. **Fonte (utm_source)** — de onde vem o tráfego? (instagram, facebook, google, email)
3. **Mídia (utm_medium)** — qual o formato? (cpc, organic, social, email, stories)
4. **Campanha (utm_campaign)** — nome da campanha ou ação
5. **Conteúdo (utm_content)** — opcional, para diferenciar criativos
6. **Termo (utm_term)** — opcional, para palavras-chave pagas

---

## Padrões de nomenclatura

Use letras minúsculas e hífens. Nunca espaços ou caracteres especiais.

| Parâmetro | Exemplos |
|-----------|---------|
| source | instagram, facebook, google, email, whatsapp |
| medium | cpc, social, organic, stories, bio, email |
| campaign | lancamento-julho, black-friday, remarketing |
| content | criativo-video-1, post-carrossel, story-swipe |

---

## Formato de entrega

Entregar o link completo e uma tabela com os parâmetros separados:

```
Link final:
https://exemplo.com.br/pagina?utm_source=instagram&utm_medium=bio&utm_campaign=lancamento-julho

Parâmetros:
- source: instagram
- medium: bio
- campaign: lancamento-julho
```

---

## Múltiplos links

Se o usuário precisar de vários links para a mesma campanha (diferentes fontes ou criativos), gerar todos em sequência com explicação de onde cada um deve ser usado.
