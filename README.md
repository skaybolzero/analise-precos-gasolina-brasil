## Base de Dados

A análise utiliza dados públicos da **Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP)**, referentes aos preços de combustíveis no Brasil.

- **Fonte:** ANP – Levantamento de Preços de Combustíveis
- **Período:** 2004 a 2021
- **Granularidade:** preços médios semanais por estado e região
- **Variáveis principais:**
  - `PRODUTO` – tipo de combustível (ex.: Gasolina Comum, Etanol, Diesel)
  - `REGIÃO` – região geográfica
  - `ESTADO` – unidade federativa
  - `DATA INICIAL` – início da semana de coleta
  - `PREÇO MÉDIO REVENDA` – preço médio ao consumidor (R$/litro)

> Os dados são públicos e podem ser acessados diretamente no [site da ANP](https://www.gov.br/anp/pt-br/assuntos/precos-e-abastecimento/precos).
