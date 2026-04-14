# ⚽ Análise de Expected Goals (xG): Barcelona vs Manchester United (UCL 2010/2011)

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python Badge"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas Badge"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=python&logoColor=white" alt="Matplotlib Badge"/>
</p>

## 📖 Sobre o Projeto
Este projeto realiza uma análise de dados focada na métrica de **Expected Goals (xG)**, utilizando dados abertos da final da UEFA Champions League de 2010/2011. O objetivo é visualizar o progresso tático e a dominância ofensiva de ambas as equipes ao longo da partida através de um gráfico de soma acumulada (Step Plot).
---

## 📚 Créditos e Referências
* **Tutorial Base:** Este projeto foi desenvolvido seguindo o guia de [https://ichi.pro/pt/python-para-ciencia-de-dados-esportivos-como-criar-um-grafico-de-metas-esperadas-54250110076218#google_vignette] sobre visualização de xG com Python.
* **Fonte de Dados:** Os dados de eventos da Final da Champions League 2011 foram fornecidos gratuitamente pelo [StatsBomb](https://statsbomb.com/).
* **Inspiração:** Apresentação desenvolvida para o curso de Programação em python para Data Science no SENAI Valinhos.

### O que são Gols Esperados (xG)?
O modelo de xG avalia a probabilidade (em uma escala de 0 a 1) de um chute específico resultar em gol. Ele leva em consideração diversas variáveis matemáticas e geométricas, como:
* Posição do corpo do jogador.
* Localização e ângulo do chute.
* Tipo de passe que gerou a finalização.

No futebol moderno, analistas, treinadores e olheiros utilizam o xG para avaliar a eficácia real das equipes, mapear pontos fortes e fracos, e basear a contratação de jogadores em evidências estatísticas.

---

## 🚀 Tecnologias Utilizadas
* **Python**
* **Pandas:** Para manipulação, limpeza e transformação de DataFrames.
* **Statsbombpy:** API para extração dos dados reais dos eventos da partida.
* **Matplotlib & Seaborn:** Para a construção da visualização gráfica avançada.

---

## 🛠️ Etapas de Desenvolvimento

### 1. Importação e Preparação dos Dados
Utilizando a biblioteca `statsbombpy`, os dados da partida (Match ID: 18236) foram carregados e filtrados exclusivamente para eventos de finalização (`Shot`). 

```python
import pandas as pd
from statsbombpy import sb
import seaborn as sns
import matplotlib.pyplot as plt

# Extraindo eventos da partida específica
events = sb.events(match_id = 18236)
df = events[events.type == 'Shot']

# Filtrando colunas essenciais e renomeando para clareza
df = df[['period', 'minute', 'shot_statsbomb_xg', 'team', 'player', 'shot_outcome']]
df.rename(columns = {'shot_statsbomb_xg':'xG', 'shot_outcome':'result'}, inplace = True)
df.sort_values(by='team', inplace=True)
