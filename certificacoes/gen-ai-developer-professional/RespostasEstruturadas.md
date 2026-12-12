# Forçando Estruturas de Dados em Respostas de Modelos de Linguagem

- Em muitas situações, é desejável que as respostas geradas por modelos de linguagem sigam uma estrutura de dados específica, como JSON, XML ou outros formatos estruturados.

- Uma das abordagens para garantir que as respostas sigam uma estrutura específica é **fornecer instruções claras no prompt**, especificando o formato desejado e os campos obrigatórios.
  - Apesar de simples, pode ser imprevísivel, e não garante expressamente que o modelo sempre vai retornar SOMENTE um JSON corretamente estruturado.

- Outra alternativa é através da configuração de uma **Tool que faça a validação e formatação das respostas do modelo**, garantindo que elas sigam a estrutura de dados desejada, como JSON corretamente estruturado.

  - Isso garante que o modelo sempre retorne respostas no formato correto, reduzindo a necessidade de pós-processamento e aumentando a confiabilidade das respostas estruturadas.

- No Bedrock, a opção mais recomendada pela AWS é através do uso do recurso nativo de **Structured Outputs**, que permite definir explicitamente o formato e a estrutura das respostas esperadas do modelo.

  - Isso é feito definio um **schema de saída** no parâmetro `outputConfig` da API de Converse, especificando os campos esperados e seus tipos, garantindo que o modelo retorne respostas estruturadas de acordo com o schema definido.

  - Essa funcionalidade já garante validação automática e correção de inconsistência, assegurando que as respostas do modelo estejam sempre em conformidade com o schema definido.

  - Um exemplo de implementaçõa pode ser visto no [post de anúncio no blog da AWS](https://aws.amazon.com/blogs/machine-learning/structured-outputs-on-amazon-bedrock-schema-compliant-ai-responses/).