# Desafio 2 — Estatística com Python (Tema 04: Atendimento ao Cliente / SAC)

Análise estatística e exploratória aplicada às bases `clientes.csv` (10.400 registros) e `chamados.csv` (42.000 registros) para avaliar o desempenho operacional do SAC, o impacto do **FCR (First Contact Resolution)** na satisfação e no tempo de atendimento, o comportamento por segmento e motivo, e a aderência ao `canal_preferido`.

Apresentação interativa do projeto com identidade visual da **Oliveira BPO Soluções** e estética corporativa inspirada no LinkedIn (`oliveira_bpo_sac_apresentacao.html`), além da análise em Python (`pandas`, `numpy`, `matplotlib` e `seaborn`).

---

## Cenário de Negócio

A gerência de Experiência do Cliente (CX) busca reduzir o tempo médio de atendimento sem comprometer a `nota_satisfacao`, analisando:
* O impacto da resolução no primeiro contato (`resolvido_primeiro_contato`: `True` vs. `False`)
* A relação entre tempo de atendimento, dispersão e satisfação
* O desempenho por `segmento` (`pessoa_fisica`, `pequena_empresa`, `grande_empresa`) e por `motivo` (`reclamacao`, `cancelamento`, `solicitacao_tecnica`, `duvida`, `elogio`)
* A proporção de atendimentos realizados no `canal_preferido` do cliente

---

## Principais Resultados (Tema 04)

### 1. Qualidade dos Dados e Integridade
* **`clientes.csv`:** 10.400 linhas e 4 colunas (`0` valores nulos, `0` duplicatas em `cliente_id`)
* **`chamados.csv`:** 42.000 linhas e 8 colunas (`0` valores nulos)
* **Chave estrangeira (`cliente_id`):** `0` chamados órfãos (100% dos `cliente_id` em `chamados.csv` existem em `clientes.csv`; 98,48% dos clientes possuem ao menos 1 chamado)
* **Escala de `nota_satisfacao`:** De `1` a `5`

### 2. Estatísticas Gerais (`chamados.csv`)

| Métrica | `tempo_atendimento_min` | `nota_satisfacao` |
| :--- | :---: | :---: |
| **Média** | `15,60` min | `3,47` |
| **Mediana** | `13,00` min | `4,00` |
| **Moda** | `8` e `9` min | `4` |
| **Desvio Padrão (DP)** | `11,35` min | `1,14` |
| **Variância** | `128,90` min² | `1,29` |
| **Mínimo — Máximo** | `1` — `101` min | `1` — `5` |
| **Amplitude** | `100` min | `4` |

### 3. Impacto do FCR (`resolvido_primeiro_contato`)
Na base analisada, **53,08%** dos chamados (`22.295`) foram resolvidos no primeiro contato (`True`) e **46,92%** (`19.705`) não foram (`False`):

| Indicador | FCR = `True` (53,08%) | FCR = `False` (46,92%) | Diferença (`True` vs. `False`) |
| :--- | :---: | :---: | :---: |
| **Nota de Satisfação (Média / Mediana / DP)** | `4,24` / `4,0` / `0,74` | `2,60` / `3,0` / `0,84` | **`+1,64` ponto na média** |
| **Tempo de Atendimento (Média / Mediana / DP)** | `8,71` min / `9,0` min / `4,30` min | `23,40` min / `22,0` min / `11,80` min | **`-14,70` min na média** |

### 4. Segmentos, Motivos e Canal Preferido
* **Por `segmento`:** `pessoa_fisica` concentra **75,08%** dos chamados (31.533; média de tempo `15,61` min; nota média `3,48`), `pequena_empresa` soma **20,22%** (8.494; média de tempo `15,58` min; nota média `3,45`, mediana `3,0`) e `grande_empresa` representa **4,70%** (1.973; média de tempo `15,51` min; nota média `3,49`).
* **Por `motivo`:** `reclamacao` (25,20%; 10.585 chamados; nota média `3,48`) e `cancelamento` (9,84%; 4.134 chamados; nota média `3,51`) somam **35,04%** da demanda, enquanto `solicitacao_tecnica` apresenta o menor FCR (**52,30%**) e maior tempo médio (**`15,71` min**).
* **Aderência ao `canal_preferido`:** Apenas **28,76%** dos chamados (12.078 de 42.000) ocorreram no `canal_preferido` do cliente.

---

## Recomendações Práticas de Negócio

1. **Elevar o FCR via playbooks e autonomia no 1º nível:** Focar em `solicitacao_tecnica` (FCR `52,30%`) e `duvida` (`34,85%` do volume) para aumentar a taxa global de resolução no 1º contato (`53,08%`), ganhando satisfação (`4,24` vs. `2,60`) e reduzindo tempo médio (`8,71` min vs. `23,40` min).
2. **Controlar a cauda longa de atendimento:** Adotar alerta de escalonamento a partir de **15 minutos** sem resolução para reduzir chamados que chegam até `101` min (amplitude geral de `100` min e DP de `11,80` min no grupo `FCR = False`).
3. **Alinhar o roteamento ao `canal_preferido`:** Exibir o `canal_preferido` na tela de atendimento e priorizar o contato no canal preferido em casos de `cancelamento` e `reclamacao` (35,04% do volume total).
4. **Segmentar filas por porte de cliente:** Criar tratamento diferenciado para `grande_empresa` e acompanhar de perto `pequena_empresa` (onde a mediana da nota é `3,0`).

---

## Estrutura do Repositório

```text
├── clientes.csv
├── chamados.csv
├── analise_sac_fcr.py              # Script passo a passo de análise e gráfico
├── oliveira_bpo_sac_apresentacao.html  # Página executiva interativa (estilo LinkedIn)
├── fcr_nota_satisfacao.png         # Gráfico comparativo da nota de satisfação por FCR
└── README.md
```

---

## Como Executar

```bash
# 1. Instale as dependências
pip install pandas numpy matplotlib seaborn

# 2. Execute o script de análise estatística
python analise_sac_fcr.py
```

Para visualizar a apresentação, basta abrir o arquivo `oliveira_bpo_sac_apresentacao.html` no navegador.
