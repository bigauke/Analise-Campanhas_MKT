# 📊 Projeto Power BI – Análise de Campanhas de Marketing

Este projeto foi desenvolvido com o objetivo de analisar campanhas de marketing por meio de relatórios interativos criados no **Power BI**.

## 🧠 Objetivo
Oferecer aos tomadores de decisão uma visão completa e estratégica sobre o perfil dos clientes, seus comportamentos de compra, a performance das campanhas de marketing e os padrões de compra por país.

## 🚀 Como Utilizar

Para explorar o dashboard interativo:
1. Tenha o **Microsoft Power BI Desktop** instalado.
2. Faça o download do arquivo `marketing.pbix` deste repositório.
3. Abra o arquivo no Power BI Desktop.
4. (Opcional) O arquivo `dados_marketing.csv` contém a fonte de dados original caso queira realizar análises separadas.

## 🗂️ Estrutura dos Dashboards

O projeto está dividido em **4 visões principais**:

1. **Visão do Cliente**  
   > Análise de perfis demográficos, idade, estado civil e outros dados relevantes dos clientes.

2. **Visão do Comportamento de Compra do Cliente**  
   > Frequência de compra, canais utilizados, ticket médio e preferências.

3. **Visão da Performance das Campanhas de Marketing**  
   > Análise da taxa de conversão, campanhas mais eficazes, canais com melhor retorno.

4. **Visão dos Padrões de Compra no Ponto de Venda (País)**  
   > Comparações geográficas com base no desempenho de vendas e engajamento por região.

## 📖 Dicionário de Dados

Abaixo estão as descrições das principais colunas disponíveis no conjunto de dados (`dados_marketing.csv`):

| Coluna | Descrição |
| :--- | :--- |
| `ID` | Identificador único do cliente |
| `Ano Nascimento` | Ano de nascimento do cliente |
| `Escolaridade` | Nível de escolaridade (ex: Mestrado, Doutorado) |
| `Estado Civil` | Estado civil do cliente |
| `Salario Anual` | Renda anual estimada do cliente |
| `Filhos em Casa` | Quantidade de filhos crianças vivendo na residência |
| `Adolescentes em Casa` | Quantidade de filhos adolescentes vivendo na residência |
| `Data Cadastro` | Data de cadastro do cliente na base |
| `Dias Desde Ultima Compra` | Recência da última compra em dias |
| `Gasto com ...` | Valor gasto em categorias (Eletrônicos, Brinquedos, Móveis, etc.) |
| `Numero de Compras ...` | Quantidade de compras por canal (Web, Catálogo, Loja) |
| `Compra na Campanha 1-5` | Indicador se o cliente comprou na campanha específica (1 = Sim, 0 = Não) |
| `Pais` | País de residência do cliente |

## 📌 Recursos Utilizados

- Mais de **10 elementos visuais**
- Diversas **customizações e formatações**
- **Correções e tratamentos nos dados**
- **Medidas DAX personalizadas**
- Criação de **gráficos interativos**
- **Slicer e segmentações** para facilitar a análise

## 🧾 Fonte dos Dados
Os dados foram **customizados exclusivamente para este projeto**, representando informações fictícias de clientes e campanhas de marketing de uma empresa.

## 🖥️ Tecnologias
- Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)

## 🖼️ Capturas de Tela

### Visão Geral do Cliente
![Painel mostrando dados demográficos dos clientes, incluindo gráficos de barras por escolaridade e estado civil](https://github.com/user-attachments/assets/e72b8f21-cad5-4b4f-a5c1-0224b4b4ab6f)

### Comportamento de Compra
![Painel detalhando hábitos de consumo, com gráficos de rosca e barras mostrando gastos por categoria e canal](https://github.com/user-attachments/assets/63bda6ed-e5f0-4887-8f87-e68715149049)

### Performance de Campanhas
![Painel analítico sobre as campanhas de marketing, destacando taxas de conversão e eficácia por campanha](https://github.com/user-attachments/assets/7ff4865c-ee55-4248-9490-a9faed290144)

### Análise Geográfica (Países)
![Mapa e gráficos comparativos mostrando o desempenho de vendas distribuído por diferentes países](https://github.com/user-attachments/assets/fcb15981-a8e9-44b9-bc12-8ef96eb25ad8)
