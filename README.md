# 📊 Projeto Power BI – Análise de Campanhas de Marketing

Este projeto foi desenvolvido com o objetivo de analisar campanhas de marketing por meio de relatórios interativos criados no **Power BI**.

## 🧠 Objetivo
Oferecer aos tomadores de decisão uma visão completa e estratégica sobre o perfil dos clientes, seus comportamentos de compra, a performance das campanhas de marketing e os padrões de compra por país.

## 🚀 Como Executar
1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Faça o clone deste repositório ou baixe os arquivos.
3. Abra o arquivo `marketing.pbix` no Power BI.
4. Caso necessário, atualize o caminho da fonte de dados para apontar para o arquivo `dados_marketing.csv` localmente.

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

## 📚 Dicionário de Dados

O arquivo `dados_marketing.csv` contém as seguintes informações:

| Coluna | Descrição |
|--------|-----------|
| **ID** | Identificador único do cliente |
| **Ano Nascimento** | Ano de nascimento do cliente |
| **Escolaridade** | Nível de escolaridade (ex: Mestrado, Doutorado) |
| **Estado Civil** | Estado civil (ex: Solteiro, Casado) |
| **Salario Anual** | Renda anual do cliente |
| **Filhos/Adolescentes em Casa** | Quantidade de filhos crianças ou adolescentes residindo com o cliente |
| **Data Cadastro** | Data em que o cliente se cadastrou |
| **Dias Desde Ultima Compra** | Número de dias desde a última transação |
| **Gasto com [Categoria]** | Valor gasto em categorias como Eletrônicos, Brinquedos, Móveis, etc. |
| **Numero de Compras [Canal]** | Quantidade de compras via Web, Catálogo, Loja ou com Desconto |
| **Numero Visitas WebSite Mes** | Quantidade de visitas ao site no último mês |
| **Compra na Campanha [1-5]** | Indicador binário (0/1) se comprou na respectiva campanha |
| **Comprou** | Indicador se houve conversão final |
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
![Dashboard Visão do Cliente: Análise demográfica com gráficos de idade, estado civil e escolaridade](https://github.com/user-attachments/assets/e72b8f21-cad5-4b4f-a5c1-0224b4b4ab6f)

![Dashboard Comportamento de Compra: Gráficos de dispersão e barras mostrando gastos por categoria e canal](https://github.com/user-attachments/assets/63bda6ed-e5f0-4887-8f87-e68715149049)

![Dashboard Performance de Campanhas: Funil de conversão e eficácia por tipo de campanha](https://github.com/user-attachments/assets/7ff4865c-ee55-4248-9490-a9faed290144)

![Dashboard Padrões de Compra por País: Mapa e gráficos comparativos de vendas por região](https://github.com/user-attachments/assets/fcb15981-a8e9-44b9-bc12-8ef96eb25ad8)
