# 💬 Análise de Sentimento com Azure Language Studio

## 🎯 Descrição do Projeto
Este repositório contém a análise de sentimento realizada com o **Azure Language Studio**, parte do laboratório de Inteligência Artificial voltado para compreensão de linguagem natural.  
O objetivo foi explorar como o serviço de IA do Azure identifica **emoções, polaridade e aspectos específicos** de um texto, retornando uma análise detalhada em formato **JSON**.

---

## 🧠 Ferramentas Utilizadas
- [Azure Language Studio](https://language.cognitive.azure.com/)
- Recurso: **Text Analytics for Language**
- Linguagem: Inglês (análise multilíngue disponível)
- Formato de saída: JSON
- Repositório: GitHub (documentação e versionamento)

---

## 📂 Estrutura do Repositório
azure-language-sentiment-analysis/
│
├── README.md
├── data/
│ └── analysis_result.json
└── results/
└── sentiment_summary.md

---

## 🧩 Texto Analisado
> “Long waits... BUT FOR GOOD REASON. Some awesome Italian food and great vibes.  
> Contoso Bistro always has live music or events going on to keep you entertained.  
> The food is good enough to keep me entertained though!  
> The Contoso Bistro lasagna is a classic!  
> The outdoor back patio is such a vibe, especially in the summer.  
> Great service as well :) Love this place and will be back for more.”

---

## 📊 Resultado da Análise (Resumo)

| Nº | Trecho | Sentimento | Positivo | Neutro | Negativo |
|----|---------|-------------|-----------|---------|-----------|
| 1 | Long waits... | Neutro | 0.33 | 0.52 | 0.15 |
| 2 | BUT FOR GOOD REASON. | Positivo | 0.93 | 0.05 | 0.02 |
| 3 | Some awesome Italian food and great vibes. | Positivo | 1.00 | 0.00 | 0.00 |
| 4 | Contoso Bistro always has live music or events... | Positivo | 0.76 | 0.24 | 0.00 |
| 5 | The food is good enough to keep me entertained... | Positivo | 0.99 | 0.01 | 0.00 |
| 6 | The Contoso Bistro lasagna is a classic! | Positivo | 0.99 | 0.01 | 0.00 |
| 7 | The outdoor back patio is such a vibe... | Positivo | 0.60 | 0.39 | 0.01 |
| 8 | Great service as well :) Love this place... | Positivo | 1.00 | 0.00 | 0.00 |

---

## 🧩 Alvos e Avaliações Identificadas

| Aspecto | Sentimento | Termos Associados |
|----------|-------------|------------------|
| Italian food | Positivo | awesome |
| vibes | Positivo | great |
| food | Positivo | good |
| Contoso Bistro lasagna | Positivo | classic |
| outdoor back patio | Positivo | vibe |
| service | Positivo | great |
| place | Positivo | love |

---

## 🧠 Interpretação dos Resultados

- O modelo classificou **7 de 8 sentenças como positivas**, mostrando alto grau de satisfação geral no texto.  
- As palavras **"awesome"**, **"great"**, **"classic"** e **"love"** foram fortemente associadas a emoções positivas.  
- A única sentença neutra (“Long waits...”) demonstra que o modelo conseguiu reconhecer uma crítica leve sem atribuir negatividade excessiva.  
- O texto reflete uma **experiência positiva em um restaurante**, com ênfase na comida, ambiente e atendimento.

---

## 💡 Insights

- A análise de sentimento do **Azure Language Studio** não se limita a identificar positivo/negativo, mas também destaca **entidades específicas** (como *food*, *service*, *place*) e seus **termos avaliativos**.  
- Ideal para uso em **avaliações de clientes**, **monitoramento de redes sociais** e **feedbacks automáticos**.  
- A pontuação de confiança (confidence scores) permite medir a **certeza do modelo** em cada classificação.

---

## 🔬 Versão do Modelo
**Model Version:** `2025-01-01`

---

## 👨‍💻 Autor
Projeto desenvolvido por Guilherme Gabriel 
Laboratório: *Azure AI – Speech & Language Studio*  
Data: Outubro de 2025
