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

## 📌 Recursos Utilizados

- Mais de **10 elementos visuais**
- Diversas **customizações e formatações**
- **Correções e tratamentos nos dados**
- **Medidas DAX personalizadas**
- Criação de **gráficos interativos**
- **Slicer e segmentações** para facilitar a análise

## 🧾 Fonte dos Dados
Os dados foram **customizados exclusivamente para este projeto**, representando informações fictícias de clientes e campanhas de marketing de uma empresa.

## 📚 Dicionário de Dados

Abaixo estão as descrições das principais colunas disponíveis no arquivo `dados_marketing.csv` (separador: `;`):

### 👤 Perfil do Cliente
- **ID**: Identificador único do cliente.
- **Ano Nascimento**: Ano de nascimento do cliente.
- **Escolaridade**: Nível de escolaridade (ex: Graduação, Pós-graduação).
- **Estado Civil**: Estado civil do cliente (ex: Solteiro, Casado, Divorciado).
- **Salario Anual**: Renda anual do cliente.
- **Filhos em Casa**: Número de crianças pequenas residindo com o cliente.
- **Adolescentes em Casa**: Número de adolescentes residindo com o cliente.
- **Pais**: País de residência do cliente.

### 📅 Comportamento e Navegação
- **Data Cadastro**: Data em que o cliente se cadastrou na empresa.
- **Dias Desde Ultima Compra**: Quantidade de dias desde a última transação realizada.
- **Numero Visitas WebSite Mes**: Número de visitas mensais ao site da empresa.

### 💰 Compras e Gastos
- **Gasto com ...**: Valor gasto em categorias específicas (Eletrônicos, Brinquedos, Móveis, Utilidades, Alimentos, Vestuário).
- **Numero de Compras ...**: Quantidade de compras realizadas por canal (Web, Catálogo, Loja) ou compras feitas com desconto.

### 🎯 Campanhas de Marketing
- **Compra na Campanha 1-5**: Indicador binário (1 = Sim, 0 = Não) se o cliente comprou durante a respectiva campanha.
- **Comprou**: Variável alvo (Target). Indica se o cliente comprou na última campanha de marketing (1 = Sim, 0 = Não).

## 🖥️ Tecnologias
- Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)

## 🖼️ Capturas de Tela
![Visão Cliente: Dashboard mostrando KPIs como Total de Clientes (1999), Salário Anual Médio (51,98 Mil), e gráficos de barras para Clientes por Escolaridade e Estado Civil.](https://github.com/user-attachments/assets/e72b8f21-cad5-4b4f-a5c1-0224b4b4ab6f)

![Visão Comportamento de Gasto: Dashboard com gráfico de dispersão de Gastos vs Salário, Árvore de decomposição de gastos por estado civil/escolaridade e barras de gastos por filhos.](https://github.com/user-attachments/assets/63bda6ed-e5f0-4887-8f87-e68715149049)

![Visão Performance de Campanhas: Dashboard com gráfico de barras empilhadas de 'Comprou' por filhos, gráfico de pizza com taxa de conversão (16.01% Sim) e tabela detalhada.](https://github.com/user-attachments/assets/7ff4865c-ee55-4248-9490-a9faed290144)

![Visão Padrões de Compra por País: Dashboard com gráfico combinado de barras e linha mostrando gastos por categoria e país, e gráfico de linha com evolução de gastos por ano.](https://github.com/user-attachments/assets/fcb15981-a8e9-44b9-bc12-8ef96eb25ad8)
