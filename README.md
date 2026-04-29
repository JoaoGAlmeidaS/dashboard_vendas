# 🎮 Dashboard Analítico - Vendas de Assinaturas Xbox

## 📌 Sobre o Projeto
Este projeto consiste em uma análise exploratória e na construção de um dashboard utilizando Tabelas Dinâmicas (Pivot Tables) para responder a perguntas de negócio estratégicas sobre as vendas do ecossistema de assinaturas do Xbox. 

O foco da análise é entender o faturamento segmentado por tipo de assinatura (como *Core*, *Standard* e *Ultimate*), formato de pagamento (ex: *Annual*) e o desempenho de vendas de passes de temporada (Season Passes) de franquias específicas integradas ao serviço, como EA Play e Minecraft.

## 🎯 Perguntas de Negócio Respondidas
O dashboard foi estruturado para responder às seguintes perguntas (filtradas por assinaturas anuais):
1. **Perguntas 1 e 2:** Qual o faturamento total de vendas segmentado por adesão a serviços/recursos específicos (Sim/Não)?
2. **Pergunta 3:** Qual o total de vendas de assinaturas do *EA Play Season Pass* por nível de assinatura Xbox?
3. **Pergunta 4:** Qual o faturamento total do *Minecraft Season Pass* por nível de assinatura Xbox?

## 📊 Dados Utilizados
A base de dados (dataset) utilizada contém registros de vendas de assinaturas, composta pelas seguintes colunas principais (inferidas com base no dashboard):
* **Subscription Type:** O tipo de ciclo de faturamento (Ex: *Annual*).
* **Tier / Categoria de Assinatura:** O nível do plano do Xbox (Ex: *Core*, *Standard*, *Ultimate*).
* **Atributo Booleano (Yes/No):** Uma variável condicional de adesão (ex: renovação automática ou pacote adicional).
* **Total Value:** O valor financeiro total (em R$) gerado pela venda.
* **EA Play Season Pass:** O valor ou quantidade de passes vendidos para o ecossistema EA.
* **Minecraft Season Pass Price:** O valor financeiro (em R$) gerado pelas vendas do passe do Minecraft.

## 🛠️ Ferramentas
* **Microsoft Excel** (ou ferramenta similar de planilhas como Google Sheets).
* **Recursos:** Tabelas Dinâmicas (Pivot Tables) e Filtros de Relatório.

## 🚀 Instruções para Reprodução

Para reproduzir este dashboard utilizando a base de dados bruta, siga os passos abaixo:

### Passo 1: Preparação dos Dados
1. Certifique-se de que sua base de dados está formatada como uma "Tabela" no Excel (`Ctrl + T`).
2. Garanta que as colunas de valores financeiros (`Total Value`, `Minecraft Season Pass Price`, etc.) estejam com o formato de Moeda (R$).

### Passo 2: Construção das Tabelas Dinâmicas
Para cada pergunta de negócio, insira uma nova Tabela Dinâmica (`Inserir > Tabela Dinâmica`).

**Para o Faturamento Total (Perguntas 1 e 2):**
* **Filtros:** Arraste `Subscription Type` e defina como *Annual*.
* **Linhas:** Arraste a coluna que contém os valores *Yes/No*.
* **Valores:** Arraste `Total Value` e configure como **Soma** (Soma de Total Value).

**Para o EA Play Season Pass (Pergunta 3):**
* **Filtros:** Arraste `Subscription Type` e defina como *Annual*.
* **Linhas:** Arraste a coluna de Nível de Assinatura (*Core, Standard, Ultimate*).
* **Valores:** Arraste `EA Play Season Pass` e configure como **Soma**.

**Para o Minecraft Season Pass (Pergunta 4):**
* **Filtros:** Arraste `Subscription Type` e defina como *Annual*.
* **Linhas:** Arraste a coluna de Nível de Assinatura (*Core, Standard, Ultimate*).
* **Valores:** Arraste `Minecraft Season Pass Price` e configure como **Soma** (garanta a formatação em R$).

### Passo 3: Finalização
* Ajuste o design das tabelas e renomeie os cabeçalhos das colunas (Ex: alterando "Rótulos de Linha" para os nomes reais das categorias).
* Se desejar, adicione *Segmentações de Dados (Slicers)* conectadas a todas as tabelas dinâmicas para filtrar o "Subscription Type" de forma global.

---
*Desenvolvido como parte de um estudo de análise de dados e inteligência de negócios.*
