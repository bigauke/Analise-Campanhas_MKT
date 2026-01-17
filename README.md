# 📊 Projeto Power BI – Análise de Campanhas de Marketing

Este projeto foi desenvolvido com o objetivo de analisar campanhas de marketing por meio de relatórios interativos criados no **Power BI**.

## 🧠 Objetivo
Oferecer aos tomadores de decisão uma visão completa e estratégica sobre o perfil dos clientes, seus comportamentos de compra, a performance das campanhas de marketing e os padrões de compra por país.

## 🚀 Como Executar

Para visualizar e interagir com os relatórios deste projeto, você precisará do **Power BI Desktop** instalado em sua máquina.

1. **Baixe o arquivo** `marketing.pbix` deste repositório.
2. **Abra o Power BI Desktop**.
3. **Carregue o arquivo** clicando em `Arquivo` > `Abrir` e selecionando o arquivo baixado.
4. **Atualize os dados** (caso necessário) apontando para o arquivo `dados_marketing.csv` se o caminho local for diferente.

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

O conjunto de dados (`dados_marketing.csv`) contém as seguintes informações principais:

| Campo | Descrição |
|-------|-----------|
| `ID` | Identificador único do cliente |
| `Ano Nascimento` | Ano de nascimento do cliente |
| `Escolaridade` | Nível acadêmico (ex: Mestrado, Doutorado) |
| `Estado Civil` | Estado civil (ex: Solteiro, Casado) |
| `Salario Anual` | Renda anual do cliente |
| `Filhos/Adolescentes em Casa` | Composição familiar |
| `Data Cadastro` | Data de registro do cliente na base |
| `Dias Desde Ultima Compra` | Recência da última transação |
| `Gasto com [Categoria]` | Valor gasto em Eletrônicos, Brinquedos, Móveis, etc. |
| `Numero de Compras [Canal]` | Compras via Web, Catálogo ou Loja Física |
| `Compra na Campanha 1-5` | Indicador de adesão às campanhas de marketing específicas |
| `Pais` | Localização geográfica do cliente |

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

### 1. Visão do Cliente
![Dashboard mostrando a visão do cliente com gráficos de perfil demográfico, faixa etária e estado civil](https://github.com/user-attachments/assets/e72b8f21-cad5-4b4f-a5c1-0224b4b4ab6f)

### 2. Comportamento de Compra
![Dashboard de comportamento de compra detalhando canais utilizados e gastos por categoria](https://github.com/user-attachments/assets/63bda6ed-e5f0-4887-8f87-e68715149049)

### 3. Performance das Campanhas
![Dashboard de performance das campanhas de marketing comparando taxas de conversão](https://github.com/user-attachments/assets/7ff4865c-ee55-4248-9490-a9faed290144)

### 4. Padrões de Compra (País)
![Dashboard geográfico mostrando padrões de vendas e clientes por país](https://github.com/user-attachments/assets/fcb15981-a8e9-44b9-bc12-8ef96eb25ad8)
