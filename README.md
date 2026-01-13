# 📊 Projeto Power BI – Análise de Campanhas de Marketing

Este projeto foi desenvolvido com o objetivo de analisar campanhas de marketing por meio de relatórios interativos criados no **Power BI**.

## 🧠 Objetivo
Oferecer aos tomadores de decisão uma visão completa e estratégica sobre o perfil dos clientes, seus comportamentos de compra, a performance das campanhas de marketing e os padrões de compra por país.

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

Abaixo estão as descrições das colunas encontradas no arquivo `dados_marketing.csv`, facilitando o entendimento para análise de dados:

| Coluna | Descrição |
| :--- | :--- |
| **ID** | Identificador único do cliente |
| **Ano Nascimento** | Ano de nascimento do cliente |
| **Escolaridade** | Nível acadêmico do cliente (e.g., Doutorado, Mestrado) |
| **Estado Civil** | Estado civil do cliente (e.g., Solteiro, Casado) |
| **Salario Anual** | Renda anual do cliente |
| **Filhos em Casa** | Quantidade de crianças na residência |
| **Adolescentes em Casa** | Quantidade de adolescentes na residência |
| **Data Cadastro** | Data de inscrição do cliente na empresa |
| **Dias Desde Ultima Compra** | Número de dias desde a última transação |
| **Gasto com [...]** | Valor gasto em categorias específicas (Eletrônicos, Brinquedos, Móveis, etc.) |
| **Numero de Compras [...]** | Quantidade de compras por canal (Web, Catálogo, Loja) ou com desconto |
| **Numero Visitas WebSite Mes** | Número de visitas ao site da empresa no último mês |
| **Compra na Campanha 1-5** | Indicador se o cliente comprou na respectiva campanha (1 = Sim, 0 = Não) |
| **Comprou** | Indicador geral de conversão |
| **Pais** | País de residência do cliente |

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
![Dashboard Visão do Cliente: Exibe KPIs como Total de Clientes (1999) e Salário Anual Médio, além de gráficos de barras mostrando a distribuição de clientes por escolaridade e estado civil.](https://github.com/user-attachments/assets/e72b8f21-cad5-4b4f-a5c1-0224b4b4ab6f)

![Dashboard Comportamento de Compra: Apresenta um gráfico de dispersão relacionando Total de Gastos com Salário Anual, e um gráfico de fluxo (Sankey) conectando Estado Civil e Escolaridade ao comportamento de gasto.](https://github.com/user-attachments/assets/63bda6ed-e5f0-4887-8f87-e68715149049)

![Dashboard Performance das Campanhas: Mostra gráficos de pizza e barras analisando a aceitação das campanhas de marketing, incluindo o total de compras por número de filhos em casa.](https://github.com/user-attachments/assets/7ff4865c-ee55-4248-9490-a9faed290144)

![Dashboard Padrões de Compra: Exibe um gráfico de Pareto dos gastos por país e um gráfico de linhas mostrando a evolução temporal dos gastos por ano e país.](https://github.com/user-attachments/assets/fcb15981-a8e9-44b9-bc12-8ef96eb25ad8)
