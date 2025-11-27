Análise e Segmentação de Clientes E-commerce (Baseado no Ticket Médio) 📊🛒
Este projeto de Data Science se concentra na análise e segmentação do comportamento de clientes de uma plataforma de e-commerce, utilizando o conceito de Ticket Médio como métrica principal para agrupamento. O objetivo é classificar os usuários em clusters para permitir a criação de estratégias de marketing e retenção mais precisas e rentáveis.

🚀 Metodologia do Projeto
A análise foi conduzida seguindo uma decomposição metodológica em 4 etapas principais:

1. Configuração e Aquisição
Preparação do ambiente de desenvolvimento e carregamento inicial do conjunto de dados.

2. EDA e Pré-processamento
Limpeza de Dados: Tratamento de valores nulos, incluindo a substituição de product_name faltantes por 'Unknown' e a criação de novos customer_id sequenciais e únicos para as entradas sem ID.

Padronização: Conversão da coluna invoice_date para o formato datetime e padronização do nome das colunas.

Filtragem: Remoção de transações inválidas ou devoluções (quantity <= 0 e unit_price <= 0).

3. Segmentação
Criação de métricas de valor (preço total gasto por cliente - total_price e número de faturas - invoice_number).

Cálculo do Ticket Médio (avg_ticket) por cliente.

Segmentação dos clientes em três clusters (aproximadamente do mesmo tamanho) utilizando o método de quantis (pd.qcut) baseado no Ticket Médio:

Baixo Ticket

Médio Ticket

Alto Ticket

4. Análise e Conclusões
Avaliação dos perfis de gasto por segmento.

Geração de insights e realização de testes estatísticos de hipótese para validar as diferenças entre os grupos de clientes.

🔬 Resultados e Validação Estatística
Teste de Hipótese (ANOVA)
Para validar a segmentação, foi realizado um teste de Análise de Variância (ANOVA - f_oneway) com o objetivo de verificar se existe uma diferença estatisticamente significativa entre a variável de interesse (distribuição de valor/compras) nos três grupos de ticket.

Resultado do Teste ANOVA:

Estatística F = 201.559

P-valor (p) = 3.14334e-88

Conclusão: O p-valor é significativamente menor que 0.05, confirmando que há uma diferença estatisticamente significativa entre os grupos de clientes segmentados (Baixo, Médio e Alto Ticket).

Hipóteses Adicionais
O trabalho também explorou outras hipóteses relevantes para o negócio:

Existe correlação entre o preço unitário e o volume de produtos vendidos (preço versus quantidade)?

Há diferença de volume de compra entre os segmentos de cliente (Baixo, Médio, Alto Ticket)?

Existe diferença na taxa de crescimento das compras ao longo do tempo entre os segmentos?

💻 Tecnologias e Dependências
O projeto foi desenvolvido em Python utilizando as seguintes bibliotecas:

pandas (Manipulação e limpeza de dados)

numpy (Operações numéricas)

matplotlib.pyplot (Visualização de dados)

seaborn (Visualização de dados estatísticos)

scipy.stats (Testes estatísticos: f_oneway, ttest_ind)

🔗 Links Adicionais
Acesse o Dashboard interativo e a apresentação completa do projeto:

Dashboard (Tableau): https://public.tableau.com/app/profile/erick.fernandes1951/viz/VolumedevendasvsClienteUnicosDiarios/VolumedeVendasComprasvs_ClientesDirio?publish=yes

Apresentação (Slides): https://docs.google.com/presentation/d/1w4s4IsPmlaxZlkNBgPuF36mATXUNlul1xa0WOg2jTQo/edit?slide=id.p#slide=id.p