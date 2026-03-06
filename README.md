# Dashboard Rio de Janeiro - Censo 2022

Dashboard interativo para visualização de dados demográficos e de renda do município do Rio de Janeiro, baseado no Censo 2022 do IBGE.

## 📊 Funcionalidades

- **Visualização dual**: População e Renda Mediana
- **Duas escalas**: Áreas de Planejamento (5 APs) e Bairros (165 bairros)
- **Dados demográficos**: Distribuição por sexo e pirâmides etárias
- **Mapa interativo**: Visualização geográfica com gradientes de cor
- **Design responsivo**: Funciona em desktop e dispositivos móveis

## 🚀 Como usar

1. Clone este repositório
2. Abra o arquivo `index.html` em um navegador
3. Ou hospede em qualquer servidor web (GitHub Pages, Netlify, etc.)

## 📁 Estrutura dos arquivos

- `index.html` - Página principal do dashboard
- `ap_populacao_completo.geojson` - Dados das 5 Áreas de Planejamento
- `bairros_populacao.geojson` - Dados dos 165 bairros
- `CSF_logo.png` - Logo do projeto

## 📈 Dados

- **Fonte**: IBGE (Censo 2022)
- **Obtido em**: [Data.Rio](https://www.data.rio)
- **Cobertura**: Município do Rio de Janeiro
  - 5 Áreas de Planejamento
  - 165 Bairros
  - População total: 6.171.823 habitantes

## 🛠️ Tecnologias

- HTML5, CSS3, JavaScript
- [Leaflet.js](https://leafletjs.com/) - Mapas interativos
- [Chart.js](https://www.chartjs.org/) - Gráficos e visualizações
- [Font Awesome](https://fontawesome.com/) - Ícones

## 📝 Licença

Dados públicos do IBGE. Dashboard desenvolvido por CSF Clean Air.

## 🌐 Deploy

Para hospedar no GitHub Pages:
1. Faça upload dos arquivos para o repositório
2. Vá em Settings > Pages
3. Selecione a branch principal
4. O site estará disponível em: `https://[seu-usuario].github.io/[nome-do-repo]`
