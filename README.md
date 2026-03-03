# Case Técnico — Personalização de Mensagens para Recuperação de Crédito

## 🎯 Objetivo

Desenvolver uma política de decisão personalizada para escolha da melhor mensagem de cobrança por consumidor, maximizando a probabilidade de clique.

A abordagem substitui uma política estática por uma política dinâmica baseada em modelo preditivo.

---

## 🧠 Estratégia

O modelo aprende:

P(clique = 1 | perfil do consumidor, mensagem)

No momento da decisão:

1. Para cada consumidor elegível
2. Simulamos todas as mensagens disponíveis
3. O modelo estima a probabilidade de clique para cada uma
4. Selecionamos a mensagem com maior score (Top-1)

---

## 📊 Principais Resultados

### Baseline

- CTR histórico: ~0.24%
- PR-AUC do modelo: ~0.055 (≈ 27x melhor que aleatório)

### Métricas de Ranking

- Recall@1: 13.9%
- Recall@2: 36.9%
- Recall@3: 49.4%

O modelo aprende heterogeneidade real entre perfil e mensagem.

### Avaliação Offline com IPS

- CTR histórico (test): 0.24%
- IPS estimado (Top-1): 2.55%
- IC95%: (1.78% – 3.42%)

Isso sugere forte potencial de uplift, condicionado às limitações de avaliação offline.

---

## ⚠️ Limitações

- Avaliação offline não é causal.
- Política histórica completa não está disponível (propensão estimada por credor).
- Probabilidades não calibradas inicialmente.

Por isso, recomenda-se validação via experimento controlado A/B antes de rollout.

---

## 🚀 Próximos Passos Recomendados

1. Experimento A/B estratificado por credor.
2. Monitoramento de CTR, conversão e receita incremental.
3. Evolução para contextual bandits (exploração controlada).
4. Monitoramento contínuo de drift.

---

## 🛠 Tecnologias Utilizadas

- Python 3.10+
- Pandas
- NumPy
- Scikit-learn
- CatBoost

---

## ▶️ Como Executar

1. Instale dependências:
   pip install -r requirements.txt

2. Abra o notebook:
   jupyter notebook

---

## 🧩 Solução Final

A solução proposta não é “uma mensagem melhor”.

É uma política de decisão personalizada baseada em modelo, que seleciona dinamicamente a mensagem com maior probabilidade estimada de engajamento para cada consumidor.
