# 📊 Projeto Power BI – Análise de Campanhas de Marketing

Este projeto foi desenvolvido com o objetivo de analisar campanhas de marketing por meio de relatórios interativos criados no **Power BI**.

## 🧠 Objetivo
Oferecer aos tomadores de decisão uma visão completa e estratégica sobre o perfil dos clientes, seus comportamentos de compra, a performance das campanhas de marketing e os padrões de compra por país.

## 🚀 Como Executar
Para visualizar e interagir com o relatório:
1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Baixe o arquivo `marketing.pbix` deste repositório.
3. Abra o arquivo no Power BI Desktop.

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
Os dados foram **customizados exclusivamente para este projeto**, representando informações fictícias de clientes e campanhas de marketing de uma empresa. O arquivo `dados_marketing.csv` contém as seguintes colunas:

### Dicionário de Dados

| Coluna | Descrição |
| :--- | :--- |
| `ID` | Identificador único do cliente |
| `Ano Nascimento` | Ano de nascimento do cliente |
| `Escolaridade` | Nível de escolaridade (ex: Mestrado, Doutorado) |
| `Estado Civil` | Estado civil (ex: Solteiro, Casado) |
| `Salario Anual` | Renda anual do cliente |
| `Filhos em Casa` | Quantidade de crianças pequenas em casa |
| `Adolescentes em Casa` | Quantidade de adolescentes em casa |
| `Data Cadastro` | Data de cadastro do cliente na empresa |
| `Dias Desde Ultima Compra` | Quantidade de dias desde a última transação |
| `Gasto com ...` | Valor gasto em categorias (Eletrônicos, Brinquedos, etc.) |
| `Numero de Compras ...` | Quantidade de compras por canal (Web, Loja, etc.) |
| `Numero Visitas WebSite Mes` | Visitas ao site no último mês |
| `Compra na Campanha 1-5` | Aceitou a oferta na respectiva campanha (1 = Sim, 0 = Não) |
| `Comprou` | Indicador se o cliente comprou na última campanha |
| `Pais` | País de residência do cliente |

## 🖥️ Tecnologias
- Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)

## 🖼️ Capturas de Tela
![Visão do Cliente: KPIs de total de clientes, salário médio e gráficos por escolaridade e estado civil](https://github.com/user-attachments/assets/e72b8f21-cad5-4b4f-a5c1-0224b4b4ab6f)

![Visão do Comportamento de Compra: Gráfico de dispersão de gastos vs salário e árvore de decomposição](https://github.com/user-attachments/assets/63bda6ed-e5f0-4887-8f87-e68715149049)

![Visão de Performance das Campanhas: Gráficos de pizza e barras mostrando taxas de conversão](https://github.com/user-attachments/assets/7ff4865c-ee55-4248-9490-a9faed290144)

![Visão dos Padrões de Compra por País: Gráficos de barras e linhas comparando gastos por região](https://github.com/user-attachments/assets/fcb15981-a8e9-44b9-bc12-8ef96eb25ad8)
