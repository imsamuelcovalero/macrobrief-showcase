![Macrobrief · Do dado à revisão da tese](assets/pt-banner.gif)

[Estudo de caso ↗](https://imsamuelcovalero.vercel.app/projects/macrobrief) · [English](README.md)

## Como revisar uma tese depois que o mercado fecha?

O Macrobrief transforma divulgações econômicas dos EUA em briefings em Markdown. Antes de interpretar um número, o sistema reúne a publicação oficial, a expectativa e a leitura anterior. Depois, registra o que precisaria acontecer para a hipótese continuar de pé.

## Arquitetura de processamento

![Evento, conciliação, hipótese, revisão e calibração D+1](assets/pt-flow.gif)

O calendário abre um ciclo por evento. Scripts em Node.js e Bash preparam o contexto para a análise assistida pelo Codex. O projeto usa PostgreSQL para persistência e arquivos Markdown para que o autor possa revisar o texto sem uma interface dedicada.

**Reconciliação.** O valor divulgado e o consenso têm papéis diferentes. A leitura cruza a surpresa com juros, dólar e notícias para identificar explicações concorrentes.

**Geração do briefing.** O agente separa observações de inferências, explicita o cenário e indica o que o invalidaria. A revisão crítica procura evidências contrárias antes da validação humana.

## Vendas no varejo dos EUA

*Exemplo fictício · versão abreviada*

> **Fato.** As vendas subiram 0,5% no mês, ante consenso de 0,2%. A taxa dos títulos de dois anos avançou 6 pontos-base após a divulgação.
>
> **Hipótese.** A surpresa de 0,3 ponto percentual pode ter reduzido a expectativa de cortes de juros. Uma notícia simultânea sobre o Fed também explicaria o movimento.
>
> **Teste.** Se a taxa devolver toda a alta na sessão seguinte, a reação inicial deixa de sustentar a hipótese de uma mudança persistente.

<details>
<summary>D+1 · Ver o que aconteceu com a hipótese</summary>

**HOLD** · A taxa voltou ao nível anterior ao anúncio. A observação fica registrada, mas a interpretação anterior permanece na linha do tempo. A reversão enfraquece a tese de persistência sem provar a causa do movimento.

</details>

## Memória entre eventos

A revisão assistida registra a decisão e a justificativa. **HOLD** preserva a leitura vigente. **PROMOTE** incorpora uma nova leitura à linha do tempo. Na revisão semanal, falhas recorrentes viram propostas de melhoria para avaliação humana.

---

Código e relatórios operacionais privados. Diagrama conceitual e dados simulados.

Samuel Covalero · [Capa estática](assets/pt-banner.png) · [Diagrama estático](assets/pt-flow.png)
