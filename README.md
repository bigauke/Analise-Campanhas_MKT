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

O conjunto de dados `dados_marketing.csv` contém as seguintes colunas:

- **ID**: Identificador único do cliente.
- **Ano Nascimento**: Ano de nascimento do cliente.
- **Escolaridade**: Nível de escolaridade do cliente.
- **Estado Civil**: Estado civil do cliente.
- **Salario Anual**: Renda anual do cliente.
- **Filhos em Casa**: Número de crianças pequenas em casa.
- **Adolescentes em Casa**: Número de adolescentes em casa.
- **Data Cadastro**: Data em que o cliente se cadastrou na empresa.
- **Dias Desde Ultima Compra**: Número de dias passados desde a última compra.
- **Gasto com [Categoria]**: Valor gasto com produtos de diferentes categorias (Eletrônicos, Brinquedos, Móveis, Utilidades, Alimentos, Vestuário).
- **Numero de Compras [Canal/Tipo]**: Quantidade de compras realizadas com desconto, na web, via catálogo ou na loja.
- **Numero Visitas WebSite Mes**: Número de visitas ao site da empresa no último mês.
- **Compra na Campanha [1-5]**: Indica se o cliente aceitou a oferta na respectiva campanha (1 = Sim, 0 = Não).
- **Comprou**: Indicador se o cliente realizou a compra alvo da análise (Target).
- **Pais**: País de residência do cliente.

## 🖥️ Tecnologias
- Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)

## 🖼️ Capturas de Tela
![Dashboard Visão do Cliente: Painel mostrando métricas principais como Total de Clientes (1999), Salário Anual Médio (51,98 Mil) e gráficos de distribuição por Escolaridade e Estado Civil.](https://github.com/user-attachments/assets/e72b8f21-cad5-4b4f-a5c1-0224b4b4ab6f)

![Dashboard Visão do Comportamento de Compra: Gráfico de dispersão relacionando Gastos x Salário Anual e gráficos de fluxo mostrando a relação entre Estado Civil, Escolaridade e Gastos.](https://github.com/user-attachments/assets/63bda6ed-e5f0-4887-8f87-e68715149049)

![Dashboard Visão de Performance das Campanhas: Gráficos analisando a aceitação das campanhas (Comprou: Sim/Não) baseado em número de filhos e média salarial.](https://github.com/user-attachments/assets/7ff4865c-ee55-4248-9490-a9faed290144)

![Dashboard Visão dos Padrões de Compra por País: Gráfico de colunas comparando gastos em diferentes categorias por país e gráfico de linhas mostrando evolução dos gastos por ano e país.](https://github.com/user-attachments/assets/fcb15981-a8e9-44b9-bc12-8ef96eb25ad8)
