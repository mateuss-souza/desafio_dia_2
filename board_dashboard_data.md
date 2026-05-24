# Dashboard Board — Autopeças Importadora
**Fonte:** dim_cliente_raw.csv · dim_produto_raw.csv · fato_vendas_raw.csv · fato_logistica_raw.csv  
**Período de análise:** Maio 2023 – Abril 2026  
**Gerado em:** 2026-05-24

---

## 1. KPIs Gerais

| Indicador | Valor |
|-----------|-------|
| Receita Líquida Total | R$ 586.524.470 |
| Receita Bruta Total | R$ 675.417.241 |
| Custo Total | R$ 428.027.483 |
| Margem Bruta Total | R$ 158.496.987 |
| Margem Bruta % | 27,0% |
| Desconto Médio | 7,5% |
| Total de Pedidos | 22.091 |
| Clientes Ativos | 200 |
| Total de Embarques | 684 |
| Custo Total de Importação | R$ 1.102.600.000 |
| Valor FOB Total (USD) | USD 160.600.000 |
| Câmbio Médio | R$ 5,21 |

---

## 2. Evolução Anual de Receita e Margem

| Ano | Receita Líquida (R$M) | Crescimento YoY | Margem Bruta % | Pedidos | Clientes |
|-----|----------------------|-----------------|----------------|---------|----------|
| 2023 (parcial – 8 meses) | 97,4 | — | 29,4% | 4.962 | 200 |
| 2024 | 140,5 | +44,2% | 29,9% | 7.165 | 200 |
| 2025 | 133,0 | -5,3% | 23,8% | 6.501 | 200 |
| 2026 (parcial – 4 meses) | 36,8 | — | 21,8% | 1.913 | 200 |

**Insight:** Pico em 2024 seguido de queda de receita e margem em 2025 e 2026. A margem perdeu 8,1pp em 2 anos.

---

## 3. Receita por Canal de Venda

| Canal | Receita Líquida (R$M) | % do Total | Pedidos | Desconto Médio |
|-------|-----------------------|------------|---------|----------------|
| Televendas | 256,1 | 43,7% | 9.866 | 7,4% |
| Site | 149,8 | 25,5% | 5.581 | 7,5% |
| Vendedor Externo | 110,1 | 18,8% | 4.032 | 7,5% |
| Marketplace | 70,5 | 12,0% | 2.612 | 7,5% |

---

## 4. Receita por Forma de Pagamento

| Forma de Pagamento | Receita Líquida (R$M) | % do Total |
|--------------------|----------------------|------------|
| Boleto 30/60/90 | 199,6 | 34,4% |
| Boleto 30 | 123,0 | 21,2% |
| PIX | 106,6 | 18,4% |
| Cartão | 71,2 | 12,3% |
| Boleto 14 | 49,8 | 8,6% |
| Antecipado | 29,6 | 5,1% |

**Insight:** 55,6% das vendas em boleto parcelado (30+ dias) — impacto relevante no capital de giro frente ao custo de importação.

---

## 5. Receita e Margem por Tipo de Cliente

| Tipo de Cliente | Receita (R$M) | % Total | Margem % | Clientes | Pedidos |
|-----------------|---------------|---------|----------|----------|---------|
| Atacadista | 401,6 | 68,5% | 24,5% | 19 | 2.206 |
| Varejo Peça | 58,1 | 9,9% | 33,3% | 49 | 5.618 |
| Oficina | 46,5 | 7,9% | 34,7% | 98 | 10.957 |
| Concessionária | 45,1 | 7,7% | 31,4% | 16 | 1.564 |
| Frotista | 35,3 | 6,0% | 29,8% | 18 | 1.746 |

**Insight:** Atacadistas geram 68,5% da receita mas têm a pior margem (24,5%). Oficinas têm a melhor margem (34,7%) com 98 clientes — segmento estratégico subexplorado.

---

## 6. Concentração de Receita por Cliente (Pareto)

| Grupo | Nº Clientes | % da Base | Receita (R$M) | % da Receita Total |
|-------|-------------|-----------|---------------|-------------------|
| Top 10 | 10 | 5% | 225,4 | 38,4% |
| Top 20 | 20 | 10% | 405,2 | 69,1% |
| Top 50 | 50 | 25% | 477,1 | 81,3% |
| Demais | 150 | 75% | 109,4 | 18,7% |

**Insight:** Risco crítico de concentração. Perder 2–3 atacadistas pode comprometer até 10% da receita total.

---

## 7. Top 10 Clientes

| Ranking | Cliente | Tipo | UF | Receita (R$M) | % Total | Pedidos | Margem % |
|---------|---------|------|----|---------------|---------|---------|----------|
| 1 | Distribuidora Peças 3 | Atacadista | MG | 25,12 | 4,3% | 140 | 25,0% |
| 2 | Real Importadora 2 | Atacadista | MG | 23,53 | 4,0% | 128 | 24,4% |
| 3 | Express Autopeças 94 | Atacadista | PA | 22,87 | 3,9% | 133 | 24,3% |
| 4 | Casa Atacado 35 | Atacadista | SC | 22,72 | 3,9% | 128 | 25,1% |
| 5 | Prime Motors 43 | Atacadista | SC | 22,30 | 3,8% | 121 | 24,3% |
| 6 | Universal Autopeças 82 | Atacadista | RS | 22,29 | 3,8% | 114 | 23,5% |
| 7 | Star Motors 22 | Atacadista | RJ | 22,04 | 3,8% | 120 | 24,8% |
| 8 | Prime Distribuidor 56 | Atacadista | PR | 21,71 | 3,7% | 119 | 24,6% |
| 9 | São Truck 17 | Atacadista | MG | 21,65 | 3,7% | 113 | 24,7% |
| 10 | Real Atacado 7 | Atacadista | RS | 21,18 | 3,6% | 110 | 24,3% |

---

## 8. Receita e Margem por Categoria de Produto

| Categoria | Receita (R$M) | % Total | Margem % | Volume (un) |
|-----------|---------------|---------|----------|-------------|
| Embreagem | 178,1 | 30,4% | 24,1% | 85.473 |
| Bateria | 128,8 | 22,0% | 12,0% | 85.725 |
| Amortecedor | 118,0 | 20,1% | 33,2% | 86.262 |
| Sensores | 72,7 | 12,4% | 38,1% | 81.152 |
| Iluminação | 42,5 | 7,2% | 40,3% | 85.893 |
| Pastilhas Freio | 28,6 | 4,9% | 30,7% | 83.076 |
| Velas | 10,4 | 1,8% | 44,2% | 83.101 |
| Filtros | 7,4 | 1,3% | 35,8% | 83.040 |

**Insight:** Bateria é o 2º maior produto em receita mas tem a pior margem (12%). Velas e Iluminação têm as melhores margens (44% e 40%) com volumes comparáveis — oportunidade de mix.

---

## 9. Evolução de Margem por Categoria (2024 vs 2025)

| Categoria | Margem 2024 | Margem 2025 | Variação (pp) | Receita 2024 (R$M) | Receita 2025 (R$M) | Var. Receita |
|-----------|------------|------------|---------------|--------------------|--------------------|--------------|
| Bateria | 15,2% | 7,8% | **-7,4pp** | 29,8 | 28,0 | -6,0% |
| Embreagem | 27,2% | 20,4% | **-6,8pp** | 42,6 | 41,5 | -2,6% |
| Amortecedor | 35,6% | 30,1% | **-5,5pp** | 28,9 | 27,0 | -6,6% |
| Pastilhas Freio | 33,1% | 27,5% | **-5,6pp** | 7,1 | 5,8 | -18,2% |
| Filtros | 38,2% | 32,9% | -5,3pp | 1,7 | 1,6 | -6,1% |
| Sensores | 40,5% | 35,3% | -5,2pp | 18,1 | 16,7 | -7,6% |
| Amortecedor | 35,6% | 30,1% | -5,5pp | 28,9 | 27,0 | -6,6% |
| Iluminação | 42,5% | 37,8% | -4,7pp | 9,8 | 9,9 | +1,1% |
| Velas | 46,4% | 41,9% | -4,6pp | 2,4 | 2,4 | +1,3% |

**Insight:** Compressão de margem generalizada — nenhuma categoria foi poupada. Causa sistêmica (custos de importação / câmbio / Ormuz), não pontual.

---

## 10. Receita por Estado (Top 10)

| Estado | Receita (R$M) | % Total | Margem % |
|--------|---------------|---------|----------|
| Minas Gerais | 138,9 | 23,7% | 26,5% |
| São Paulo | 102,4 | 17,5% | 29,2% |
| Rio Grande do Sul | 75,1 | 12,8% | 25,4% |
| Santa Catarina | 71,2 | 12,1% | 25,4% |
| Rio de Janeiro | 61,4 | 10,5% | 27,1% |
| Paraná | 36,4 | 6,2% | 27,9% |
| Goiás | 27,6 | 4,7% | 26,4% |
| Pará | 23,8 | 4,1% | 24,7% |
| Ceará | 21,5 | 3,7% | 25,4% |
| Espírito Santo | 9,4 | 1,6% | 33,1% |

**Insight:** Sudeste concentra 79,3% da receita (MG + SP + RJ). Espírito Santo tem a melhor margem regional (33,1%) apesar do menor volume.

---

## 11. Logística — Status de Entregas

| Status | Embarques | % |
|--------|-----------|---|
| No Prazo | 426 | 62,3% |
| Atraso Leve | 111 | 16,2% |
| Atraso Crítico | 103 | 15,1% |
| Em Trânsito | 35 | 5,1% |
| **Total com atraso** | **214** | **31,3%** |

---

## 12. Logística — Impacto da Crise do Estreito de Ormuz

| Período | Embarques | Atraso Médio (dias) | Custo Médio (R$K) | % Pontual |
|---------|-----------|---------------------|-------------------|-----------|
| Normal | 482 | -0,5 (adiantado) | 1.509 | 88,4% |
| Recuperação | 67 | 5,8 | 1.784 | 0%* |
| Crise 2 | 58 | 12,6 | 1.775 | 0% |
| Crise 1 | 77 | 17,7 | 1.984 | 0% |

*Classificação de status "No Prazo" ausente nas fases de crise e recuperação.

---

## 13. Evolução Logística Anual

| Ano | Embarques | Custo Total (R$M) | FOB (USD M) | Atraso Médio (dias) |
|-----|-----------|-------------------|-------------|---------------------|
| 2023 | 96 | 143,4 | 22,5 | -0,6 (adiantado) |
| 2024 | 169 | 236,0 | 37,2 | -0,5 (adiantado) |
| 2025 | 170 | 315,7 | 43,1 | **6,9** |
| 2026 (parcial) | 56 | 92,4 | 11,7 | **9,7** |

---

## 14. Insights Estratégicos para o Board

### 🔴 Pontos Críticos (Negativos)

1. **Margem em queda livre:** -8,1pp em 2 anos (29,9% → 21,8%). Tendência sem reversão.
2. **Receita retraindo após pico em 2024:** -5,3% em 2025, com ritmo 2026 abaixo do esperado.
3. **Crise de Ormuz como choque estrutural de custo:** atraso médio 0 → 9,7 dias; custo médio por embarque subiu ~31% vs período normal.
4. **Bateria destrói valor:** 22% da receita com apenas 12% de margem — pior relação receita/margem do portfólio.
5. **Concentração de clientes:** top 20 clientes = 69% da receita. Risco sistêmico elevado.
6. **Mix comercial desfavorável:** Atacadistas (margem 24,5%) dominam 68,5% da receita; segmentos mais rentáveis são minoritários.
7. **Exposição cambial:** câmbio médio de R$5,21 com custo de importação de R$1,1B — variações do USD impactam diretamente a margem.

### 🟢 Pontos Positivos

1. **Zero churn:** 200 clientes ativos durante todo o período — base fidelizada.
2. **2024 provou o potencial:** crescimento de +44,2% demonstra que a estrutura comercial e operacional suporta escala.
3. **Televendas eficiente:** canal líder (43,7%) com menor desconto médio (7,4%).
4. **Categorias de alta margem com crescimento:** Iluminação (+1,1%) e Velas (+1,3%) em 2025 — sinais de demanda resiliente no mix premium.
5. **Sensores e Iluminação:** margem >38% e volumes similares às demais categorias — alavanca de mix a explorar.
6. **Base geográfica consolidada no Sudeste:** MG e SP com boa margem e infraestrutura logística favorável.

---

## 15. Métricas-Chave para Monitoramento Contínuo

| Métrica | Frequência Sugerida | Alerta |
|---------|---------------------|--------|
| Margem Bruta % | Mensal | Abaixo de 22% |
| Receita Líquida vs Meta | Mensal | Desvio > 10% |
| % Embarques com Atraso | Mensal | Acima de 30% |
| Atraso Médio (dias) | Mensal | Acima de 5 dias |
| Câmbio USD/BRL | Semanal | Acima de R$ 5,80 |
| Concentração Top 10 Clientes | Trimestral | Acima de 40% |
| Mix Atacadista vs Outros | Trimestral | Atacadista > 70% |
| Margem Bateria | Mensal | Abaixo de 10% |
