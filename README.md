# 📊 Análise de Preços - Facebook Marketplace

Análise de dados e extração de preços de produtos de grupos do Facebook.

## 📁 Estrutura do Projeto

```
analise_marketplace/
├── analise.py                          # Script original de análise
├── preco_medio.py                      # Script para calcular preço médio
├── graficos.py                         # Script para gerar gráficos
└── graficos_precos.png                 # Imagem com gráficos gerados
```

## 🎯 Funcionalidades

### 1. **Preço Médio** (`preco_medio.py`)
Extrai e calcula estatísticas de preços:
- Preço médio
- Preço mínimo
- Preço máximo
- Total de preços encontrados

```bash
python analise_marketplace/preco_medio.py
```

### 2. **Gráficos** (`graficos.py`)
Gera 6 visualizações diferentes:
- 📊 Histograma de distribuição
- 📦 Boxplot para outliers
- 📈 Estatísticas em texto
- 🎯 Gráfico de dispersão
- 🎨 Faixas de preço
- 🔀 Comparação com/sem outliers

```bash
python analise_marketplace/graficos.py
```

## 📊 Resultados

**Última análise:**
- Total de preços: 8
- Preço médio: **R$ 68.754,62**
- Preço mínimo: R$ 55,00
- Preço máximo: R$ 320.000,00

## 🛠️ Requisitos

```
pandas
matplotlib
seaborn
```

### Instalação de dependências:
```bash
pip install pandas matplotlib seaborn
```

## 📝 Dados de Entrada

Arquivo JSON: `dataset_facebook-groups-scraper_2025-11-10_23-07-12-863 (1).json`

**Estrutura:**
- Posts de grupos do Facebook
- Campo `text`: Descrição do produto
- Automaticamente procura por preços no formato "R$ XXX,XX"

## 🚀 Como Usar

1. Coloque o arquivo JSON na pasta raiz
2. Execute o script desejado:

```bash
# Apenas estatísticas
python analise_marketplace/preco_medio.py

# Com gráficos
python analise_marketplace/graficos.py
```

## 📸 Exemplo de Saída

Os gráficos são salvos em `analise_marketplace/graficos_precos.png`

## 📄 Licença

MIT

## 👨‍💻 Autor

Desenvolvido para análise de marketplace
