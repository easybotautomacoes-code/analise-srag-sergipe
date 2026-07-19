# 🏥 Análise de Internações por SRAG em Sergipe (2024)

Análise exploratória de dados de **Síndrome Respiratória Aguda Grave (SRAG)** notificadas no estado de Sergipe, utilizando dados abertos do **SIVEP-Gripe / openDataSUS**.

> Projeto desenvolvido por **Vitória Menezes** — profissional de saúde pública em transição para a área de dados, com 5+ anos de experiência como referência técnica estadual na Secretaria de Estado da Saúde de Sergipe (e-SUS APS e monitoramento/avaliação).

---

## 🎯 Objetivo

Responder, com dados reais de vigilância epidemiológica, perguntas relevantes para a gestão em saúde:

1. Como evoluíram as notificações de SRAG ao longo de 2024 em Sergipe?
2. Qual o perfil demográfico dos casos (idade e sexo)?
3. Qual a taxa de letalidade e como ela varia por faixa etária?
4. Qual a proporção de casos que necessitaram de UTI?
5. Quais municípios concentram as notificações?

## 🛠️ Tecnologias

| Ferramenta | Uso |
|---|---|
| Python 3.11+ | Linguagem principal |
| pandas | Limpeza e manipulação de dados |
| matplotlib | Visualizações |
| Jupyter Notebook | Ambiente de análise |

## 📂 Estrutura do projeto

```
analise-srag-sergipe/
├── data/                # Dados brutos (não versionados — ver .gitignore)
├── notebooks/
│   └── analise_srag_sergipe.ipynb   # Notebook principal
├── img/                 # Gráficos exportados
├── requirements.txt
└── README.md
```

## 📥 Como obter os dados

Os dados são públicos e estão disponíveis no **openDataSUS**:

1. Acesse: https://opendatasus.saude.gov.br/dataset/srag-2021-a-2024
2. Baixe o arquivo CSV de **SRAG 2024** (INFLUD24-*.csv)
3. Salve o arquivo na pasta `data/` do projeto

> O arquivo não é versionado no repositório por conta do tamanho (>100 MB).

## ▶️ Como executar

```bash
# Clone o repositório
git clone https://github.com/easybotautomacoes-code/analise-srag-sergipe.git
cd analise-srag-sergipe

# Crie o ambiente virtual e instale as dependências
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Abra o notebook
jupyter notebook notebooks/analise_srag_sergipe.ipynb
```

## 📊 Resultados

> Os gráficos abaixo são gerados automaticamente pelo notebook e salvos na pasta `img/`.

### Evolução das notificações ao longo do ano
![Notificações de SRAG por mês em Sergipe, 2024](img/casos_por_mes.png)

### Perfil demográfico dos casos
![Distribuição por faixa etária e sexo](img/perfil_demografico.png)

### Letalidade por faixa etária
![Taxa de letalidade por faixa etária](img/letalidade_faixa.png)

### Necessidade de UTI por faixa etária
![Proporção de internação em UTI por faixa etária](img/uti_faixa.png)

### Municípios com mais notificações
![Top 10 municípios por número de notificações](img/top_municipios.png)

## 🔎 Principais achados

- **Sazonalidade marcada:** as notificações concentraram-se no primeiro semestre, com pico em **maio de 2024** (cerca de 670 casos), seguido de queda contínua no segundo semestre — padrão coerente com a circulação de vírus respiratórios no período de outono/inverno.

- **Idade é o principal fator de risco:** a letalidade sobe de forma acentuada com a faixa etária, indo de **0,3% entre 5-17 anos** para **17,6% nos maiores de 80 anos** — uma letalidade cerca de **59 vezes maior** nos idosos.

- **Pressão sobre leitos de UTI:** a proporção de casos que necessitaram de UTI cresce com a idade, chegando a **34,5% nos maiores de 80 anos**, contra ~14% na faixa de 18-39 anos — informação relevante para o dimensionamento de leitos.

- **Perfil dos casos:** maior volume de notificações na faixa de **0-4 anos** e leve predomínio do sexo **masculino (55,8%)**.

- **Concentração territorial:** **Aracaju** respondeu pela maioria das notificações (~1.940), seguida por Nossa Senhora do Socorro e Estância — reflexo da concentração populacional e da rede hospitalar na região metropolitana.

## 📚 Fonte dos dados

- **SIVEP-Gripe / openDataSUS** — Ministério da Saúde. Dados de vigilância de Síndrome Respiratória Aguda Grave.
- Dicionário de dados oficial disponível na página do dataset.

## 👩‍💻 Autora

**Vitória Menezes**
- Enfermeira sanitarista, especialista em Saúde Digital (UFG)
- Graduanda em Ciência de Dados
- [LinkedIn](https://www.linkedin.com/in/SEU-PERFIL) · [GitHub](https://github.com/easybotautomacoes-code)
