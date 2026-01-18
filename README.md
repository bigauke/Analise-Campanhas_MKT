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
Abaixo estão descritas as principais variáveis contidas no arquivo `dados_marketing.csv`:

| Coluna | Descrição |
| :--- | :--- |
| `ID` | Identificador único do cliente |
| `Ano Nascimento` | Ano de nascimento do cliente |
| `Escolaridade` | Nível educacional (ex: Mestrado, Doutorado) |
| `Estado Civil` | Estado civil do cliente (ex: Solteiro, Casado) |
| `Salario Anual` | Renda anual do cliente |
| `Filhos em Casa` | Quantidade de filhos crianças na residência |
| `Adolescentes em Casa` | Quantidade de filhos adolescentes na residência |
| `Data Cadastro` | Data de cadastro do cliente na base |
| `Dias Desde Ultima Compra` | Número de dias desde a última transação |
| `Gasto com [Categoria]` | Valor gasto nas categorias (Eletrônicos, Brinquedos, Móveis, Utilidades, Alimentos, Vestuário) |
| `Numero de Compras [Canal]` | Quantidade de compras por canal (Desconto, Web, Catálogo, Loja) |
| `Numero Visitas WebSite Mes` | Número de visitas ao site no último mês |
| `Compra na Campanha [1-5]` | Indicador binário (1=Sim, 0=Não) de adesão às campanhas específicas |
| `Comprou` | Indicador geral se o cliente comprou (Target) |
| `Pais` | País de residência do cliente |

## 🖥️ Tecnologias
- Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)

## 🖼️ Capturas de Tela
![Dashboard Visão Cliente: Exibe métricas principais como Total de Clientes, Salário Anual Médio e gráficos de distribuição por Escolaridade e Estado Civil](https://github.com/user-attachments/assets/e72b8f21-cad5-4b4f-a5c1-0224b4b4ab6f)

![Dashboard Visão Comportamento de Gasto: Gráficos de dispersão relacionando Gastos com Salário Anual e árvores de decomposição por Estado Civil e Escolaridade](https://github.com/user-attachments/assets/63bda6ed-e5f0-4887-8f87-e68715149049)

![Dashboard Performance das Campanhas: Análise de conversão com gráficos de pizza e matriz detalhada por perfil demográfico](https://github.com/user-attachments/assets/7ff4865c-ee55-4248-9490-a9faed290144)

![Dashboard Padrões de Compra por País: Comparativo de gastos por categoria em diferentes países e evolução temporal dos gastos](https://github.com/user-attachments/assets/fcb15981-a8e9-44b9-bc12-8ef96eb25ad8)




