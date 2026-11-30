<div align="center">

# 📊 Dashboard Mercado Santana

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-153E35?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-28765D?style=for-the-badge)

</div>

## 📥 Download do Dashboard

[Baixar Dashboard Power BI (.pbix)](Dashboard/DashBoardMS.pbix?raw=true)

O relatório utiliza uma conexão com MySQL. Para atualizar os dados, é necessário configurar o banco de dados correspondente no ambiente local.


## 📌 Sobre o projeto

Projeto de Business Intelligence desenvolvido para análise de vendas e gerenciamento de estoque do Mercado Santana.

O dashboard foi desenvolvido no Power BI, utilizando uma conexão direta com um banco de dados relacional MySQL, permitindo transformar dados operacionais em informações estratégicas para apoiar a tomada de decisões.

O projeto utiliza uma base de dados demonstrativa, simulando as operações comerciais de um mercado.

## 🎯 Objetivos

- Monitorar o desempenho das vendas.
- Identificar categorias com maior faturamento.
- Analisar indicadores comerciais.
- Monitorar a quantidade de produtos em estoque.
- Identificar produtos que necessitam de reposição.
- Acompanhar entradas e saídas de mercadorias.
- Facilitar a tomada de decisões baseada em dados.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Power BI | Desenvolvimento de dashboards |
| MySQL | Armazenamento de dados |
| SQL | Manipulação e consulta de dados |
| Power Query | Extração e transformação de dados |
| DAX | Criação de medidas e indicadores |
| MySQL Workbench | Gerenciamento do banco de dados |
| GitHub | Documentação e versionamento |

## 📈 Dashboard de Vendas

A página de vendas apresenta uma visão geral do desempenho comercial do mercado.

![Dashboard de Vendas](Imagens/Vendas.png)

### Principais indicadores

- Faturamento total.
- Ticket médio.
- Total de vendas.
- Quantidade de itens vendidos.
- Total de produtos cadastrados.

### Análises disponíveis

- Faturamento por categoria.
- Evolução do faturamento ao longo do tempo.
- Distribuição das formas de pagamento.
- Segmentação por período, categoria e forma de pagamento.

## 📦 Dashboard de Estoque

A página de estoque foi desenvolvida para auxiliar no acompanhamento das mercadorias e no planejamento de reposição.

![Dashboard de Estoque](Imagens/Estoque.png)

### Principais indicadores

- Total de produtos cadastrados.
- Quantidade de unidades em estoque.
- Valor potencial de venda do estoque.
- Produtos com estoque baixo.
- Produtos sem estoque.

### Análises disponíveis

- Estoque por categoria.
- Movimentações de entrada e saída.
- Controle individual dos produtos.
- Classificação automática da situação do estoque.
- Formatação condicional para identificação de produtos críticos.

## 🗄️ Modelagem de dados

O projeto utiliza um banco de dados relacional composto por oito tabelas:

- categoria
- produto
- fornecedor
- venda
- item_venda
- entrada
- item_entrada
- movimentacao_estoque

Os relacionamentos foram configurados no Power BI utilizando chaves primárias e estrangeiras, com cardinalidade de um para muitos (1:N).

![Modelo Relacional](Imagens/modelo-relacional.png)

## ⚙️ Etapas de desenvolvimento

1. Estruturação do banco de dados MySQL.
2. Conexão do banco de dados com o Power BI.
3. Extração e tratamento dos dados com Power Query.
4. Configuração dos relacionamentos entre tabelas.
5. Desenvolvimento de medidas e colunas calculadas em DAX.
6. Construção dos indicadores de desempenho.
7. Desenvolvimento dos dashboards.
8. Implementação de filtros e navegação entre páginas.

## 🧮 Exemplos de medidas DAX

### Total em estoque

```dax
Total em Estoque =
SUM(produto[quantidade_estoque])
```

### Valor potencial de venda do estoque

```dax
Valor do Estoque =
SUMX(
    produto,
    produto[quantidade_estoque] *
    produto[preco_venda]
)
```

### Produtos com estoque baixo

```dax
Estoque Baixo =
COUNTROWS(
    FILTER(
        produto,
        produto[quantidade_estoque] <=
        produto[estoque_minimo] &&
        produto[quantidade_estoque] > 0
    )
) + 0
```

## 📊 Resultados demonstrativos

| Indicador | Resultado |
|---|---:|
| Faturamento total | R$ 36,26 mil |
| Ticket médio | R$ 181,29 |
| Total de vendas | 200 |
| Produtos cadastrados | 52 |
| Unidades em estoque | 701 |
| Produtos com estoque baixo | 7 |
| Produtos sem estoque | 0 |

Os resultados são provenientes de uma base de dados demonstrativa e possuem finalidade educacional.

## 🚀 Como visualizar o projeto

1. Instale o Power BI Desktop.
2. Faça o download do arquivo [DashBoardMS.pbix](Dashboard/DashBoardMS.pbix?raw=true).
3. Abra o arquivo no Power BI Desktop.
4. Explore os indicadores, filtros e páginas interativas.

> O relatório utiliza dados demonstrativos importados de um banco de dados MySQL. A conexão com o banco é necessária apenas para a atualização dos dados.

## 🧠 Conhecimentos desenvolvidos

- Business Intelligence.
- Análise exploratória de dados.
- Processos de ETL.
- Modelagem relacional de dados.
- Linguagem SQL.
- Linguagem DAX.
- Desenvolvimento de KPIs.
- Visualização de dados.
- Data Storytelling.
- Análise de indicadores comerciais e operacionais.

## 🔮 Melhorias futuras

- Validação dos indicadores por meio de consultas SQL.
- Testes de consistência dos filtros.
- Implementação de uma tabela calendário.
- Dashboard de compras e fornecedores.
- Análise de lucro e margem de contribuição.
- Indicadores de giro de estoque.
- Automatização da atualização dos dados.
- Publicação no Power BI Service.

## 👩‍💻 Autora

**Millena Dias Santana**

Graduanda em Ciência da Computação, com interesse em Análise de Dados, Ciência de Dados, Business Intelligence e Inteligência Artificial.

[GitHub](https://github.com/MillenaSantana)

---

Projeto desenvolvido para fins educacionais e aprimoramento de competências em Business Intelligence e Análise de Dados.

