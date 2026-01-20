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
Os dados foram **customizados exclusivamente para este projeto**, representando informações fictícias de clientes e campanhas de marketing de uma empresa. O arquivo `dados_marketing.csv` é utilizado como fonte.

### 📖 Dicionário de Dados

| Coluna | Descrição |
| :--- | :--- |
| **ID** | Identificador único do cliente. |
| **Ano Nascimento** | Ano de nascimento do cliente. |
| **Escolaridade** | Nível de escolaridade do cliente (ex: Mestrado, Doutorado). |
| **Estado Civil** | Estado civil do cliente (ex: Solteiro, Casado). |
| **Salario Anual** | Renda anual do cliente. |
| **Filhos em Casa** | Número de crianças pequenas morando com o cliente. |
| **Adolescentes em Casa** | Número de adolescentes morando com o cliente. |
| **Data Cadastro** | Data em que o cliente se cadastrou na empresa. |
| **Dias Desde Ultima Compra** | Dias passados desde a última compra. |
| **Gasto com ...** | Valor gasto nas categorias: Eletrônicos, Brinquedos, Móveis, Utilidades, Alimentos, Vestuário. |
| **Numero de Compras ...** | Quantidade de compras por canal: Desconto, Web, Catálogo, Loja. |
| **Numero Visitas WebSite Mes** | Visitas mensais ao site. |
| **Compra na Campanha 1-5** | Se aceitou a oferta na campanha (1 = Sim, 0 = Não). |
| **Comprou** | Indicador se comprou na última campanha. |
| **Pais** | País de localização do cliente. |

## 🚀 Como Executar

1.  Certifique-se de ter o **Power BI Desktop** instalado.
2.  Clone este repositório ou baixe os arquivos.
3.  Abra o arquivo `marketing.pbix` no Power BI.
4.  Caso necessário, atualize o caminho da fonte de dados para apontar para o arquivo `dados_marketing.csv` localmente.

## 🖥️ Tecnologias
- Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)

## 🖼️ Capturas de Tela
![Dashboard Visão Cliente: Exibe KPIs como total de clientes, salário anual médio e número de compras por canal. Gráficos de barras mostram a distribuição de clientes por escolaridade e estado civil.](https://github.com/user-attachments/assets/e72b8f21-cad5-4b4f-a5c1-0224b4b4ab6f)

![Dashboard Visão Comportamento de Gasto: Gráfico de dispersão relacionando gastos e salário anual, funil de gastos por estado civil e escolaridade, e gráficos de barras sobre gastos considerando filhos e adolescentes em casa.](https://github.com/user-attachments/assets/63bda6ed-e5f0-4887-8f87-e68715149049)

![Dashboard Visão Performance das Campanhas: Gráficos analisando o impacto de filhos nas compras, gráfico de pizza com o resultado das campanhas, tabela detalhada por perfil demográfico e gráfico de barras comparando salário anual entre quem comprou e não comprou.](https://github.com/user-attachments/assets/7ff4865c-ee55-4248-9490-a9faed290144)

![Dashboard Visão Padrões de Compra por País: Gráfico combinado mostrando gastos em diferentes categorias por país e gráfico de linhas exibindo a evolução dos gastos por ano e país.](https://github.com/user-attachments/assets/fcb15981-a8e9-44b9-bc12-8ef96eb25ad8)
