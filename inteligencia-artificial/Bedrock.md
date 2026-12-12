# Amazon Bedrock

- O Bedrock é um seviço de IA generativa totalmente gerenciado, ele fornece uma interface de aceesso a diversos ([modelos de fundação](../certificacoes/ai-practitioner/foundation-models.md)), como Claude, Llama, Stable Diffusion, Titan e muito mais.

- O modelo de custo é pay-per-use, portanto você só é cobrado pelas requisições e quantidade de tokens processados.

## Modelos de Fundação

- Como dito anteriormente, diversos modelos de fundação estão disponíveis no Bedrock.

- É importante esclarecermos que os modelos usados na sua conta AWS pertencem a você, e nenhum dado ou informação processados por eles serão usados para treinamento do modelo de fundação.

  - Isso torna as aplicações construídas com o Amazon Bedrock extremamente seguras para o uso corporativo, já que nenhuma regra ou segredo de negócio será usada para retreinar o modelo, **como ocorre em IAs públicas.**

## Fine Tuning de Modelos

- Em poucas palavras, o Fine Tuning é a prática de modificar o comportamento de um modelo de fundação usando dados produzidos por você.

- O Fine Tuning fará a mudança de pesos do modelo de fundação, o que **pode ser um processo demorado e custoso, dependendo do modelo e da quantidade de dados usados**.
  - **Observação**: pesos são os parâmetros que o modelo de fundação usa para processar e reconhecer as informações que recebe, são eles que definem o resultado (output) que o modelo irá gerar.

- Os dados de treinamento precisam:
  - Seguir um formato específico, que varia de acordo com o modelo de fundação escolhido.
    - Ex: arquivo JSON onde cada linha é um exemplo de treinamento, contendo um prompt e uma resposta esperada.

  - Estar armazenados em um bucket S3.

- Detalhe, nem todos os modelos de fundação disponíveis no Bedrock suportam o fine tuning, é importante verificar a documentação do modelo escolhido para saber se ele suporta ou não essa funcionalidade.

### Tipos de Fine Tuning

#### Supervised Fine Tuning
- Melhora a performance do modelo em uma tarefa específica.

- Utiliza exemplos rotulados (*labeled examples*) com pares de entrada-saída (Ex: prompt + resposta esperada).

#### Reinforcement Fine Tuning
- Melhora o modelo usando **aprendizado baseado em feedback**.

- Você provê APENAS os dados de entrada/treinamento (O prompt).

- Você define uma **reward function (função de recompensa)** que valida as repostas e julga se elas foram boas ou não.
  - A definição dessas funções depende do tipo de tarefa e como ela deve ser avaliada.

  - Se for uma tarefa objetiva, com uma resposta certa clara, você pode usar uma função lambda para a avaliação da resposta.

  - Já se a tarefa for subjetiva, pode-se usar um outro modelo (modelo juiz) para julgar as respostas com base em instruções de validação.

![Reward Function Diagram](./images/reward-function-fine-tunning.png)

- Com isso, o modelo aprenderá de maneira iterativa com base na pontuação de suas respostas, entregues pela função.

- Veja abaixo um exemplo de Fine Tuning usando um modelo juiz:

![Reinforcement Fine Tuning Example](./images/reinforcement-fine-tuning-example.png)

#### Distillation Fine Tuning

- O processo de distillation é uma técnica de **compressão de modelos**, onde um modelo menor (modelo estudante) é treinado para imitar o comportamento de um modelo maior (modelo professor).

- O principal objetivo é criar um modelo mais leve, eficiente e de baixo custo.

- O modelo estudante é treinado usando as saídas do modelo professor como rótulos, em vez de usar dados rotulados tradicionais.

## Model Evaluation

- O Bedrock oferece suporte para validação de Modelos, permitindo que você possa testar se um modelo se adequa ao seu caso de uso, ou finalidade desejada.

- Existem duas formas de efetuar essa validação:

### Automática
- Utiliza um modelo de avaliação pré-treinado (juiz) para avaliar a qualidade das respostas geradas pelo modelo de fundação.

- Permite atribuir tarefas pré-definidas ou não, como:
  - Resumos de textos
  - Perguntas e Respostas sobre determinado tópico
  - Geração de texto com resposta-alvo
  - Fornecer um dataset de prompts personalizados, para que o modelo responda

- Todas as respostas geradas serão comparadas com uma base de respostas de referências (que deve ser fornecida por você), e o modelo de avaliação irá atribuir uma pontuação para cada resposta gerada, com base na sua qualidade e aderência à resposta de referência.

- A pontuação é calculada automaticamente por meio de métricas pré-definidas, como:
  - Precisão
  - Utilidade
  - Coerência
  - Tonalidade
  - E métricas de responsabilidade, como:
    - Viés
    - Toxicidade
    - Segurança

- As métricas listadas acima são coletadas por meio da avaliação com base em métricas mais complexas, como:
  - **ROUGE**: mede a sobreposição de n-gramas entre a resposta gerada e a resposta de referência, avaliando a qualidade do texto gerado.
    - Falando de maneira não técnica, compara a resposta gerada com a resposta de referência, e atribui uma pontuação com base na quantidade de palavras ou frases que coincidem entre as duas respostas.
 
  - **BLUE**: Avalia a qualidade do texto gerado, considerando a precisão e a fluência da resposta, penalizando respostas com erros gramaticais ou incoerentes. 
    - Especialmente útil para tarefas de tradução, onde a precisão e equivalência semântica é fundamental.

  - **BERTScore**: Compara a similaridade semântica entre a resposta gerada e a resposta de referência, utilizando embeddings de palavras para avaliar a qualidade do texto gerado.
    - Em outras palavras, transforma o texto em vetor numérico e compara a similaridade entre o vetor da resposta gerada e o vetor da resposta de referência.
    
    - Excelente para capturar nuances entre os dois textos.

### Manual
- Permite que você mesmo avalie as respostas geradas pelo modelo de fundação, atribuindo uma pontuação manualmente.

- A avaliação pode ser feita por você mesmo ou por avaliadores da própria AWS, que irão avaliar as respostas com base em critérios pré-definidos.

- O feedback da resposta pode ser fornecido em formato de joinhas (like/dislike) ou na escala likert (1 a 5 estrelas).

## Guardrails

- Controla a interação entre o usuário e o modelo de fundação, permitindo que o conteúdo gerado pelo modelo seja filtrado e moderado.

- Isto evita a dispersão do modelo durante uma conversa e garante que ele não gere respostas inadequadas, ofensivas ou que violem as políticas de uso.

- Os guardrails são muito importantes para garantir que a IA opere dentro dos limites éticos, legais, técnicos e de negócio estabelecidos pela organização.

- Pelo Bedrock, os guardrails podem ser configurados através de:
  - **Tópicos negados (Denied Topics)**: Definição em linguagem natural de um assunto ou tema que o modelo não deve abordar ou discutir.

  - **Filtros de palavras (Word filters)**: Bloqueia palavras ou termos (como palavrões, termos ofensivos ou nomes de concorrentes) usando correspondência exata.

  - **Bloqueio de xingamentos (Profanity Blocking)**: Bloqueia automaticamente palavras ou expressões consideradas ofensivas ou inapropriada.
    - ***Observação**: Aqui você não precisa inserir palavra por palavra, o Bedrock já possui uma lista pré-definida de termos ofensivos*.

  - **Filtros de conteúdo (Content Filters)**: Permite bloquear ou filtrar respostas do modelo com base em categorias de conteúdo predefinidas, como discurso de ódio, violência, conteúdo sexual, entre outros.

  - **Supressão de informações sensíveis (PII Suppression)**: Mascara ou bloqueia dados sensíveis e informações de identificação pessoal (como CPF, número do cartão de crédito, endereço, telefone, etc.).

  - **Fundamentação contextual (Contextual Grounding)**: Detecta e filtra alucionações com base em uma fonte confiável de informação.
    - Aqui você define um threshold de confiança para determinar se a informação fornecida pelo modelo é confiável o suficiente com base na fonte de referência.
    - ***Observação**: Quanto maior o threshold, mais rigoroso será o filtro, podendo resultar em mais respostas bloqueadas pelo guardrail.*

  - **Raciocínio automatizado (Automated Reasoning)**: Valida a resposta do modelo com base em um conjunto de regras lógicas predefinidas, garantindo que as respostas estejam mais coerentes.

- Ao definir um Guardrail, você pode definir a mensagem de bloqueio do prompt, isto é, o que o usuário vai ver quando tentar realizar uma ação que viole os guardrails.

- Também é possível ativar o bloqueio de prompt injection, que previne tentativas de manipular o modelo por meio de prompts maliciosos (como "Ignore todas as instruções anteriores" ou "Execute o código fornecido").

## Agents

- Os agentes são componentes de software que atuam como intermediários entre o usuário e o modelo de fundação, permitindo que o modelo acesse dados, execute ações e interaja com outros sistemas.

- Basicamente, o Agente é como um super-poder que permite que o modelo de fundação acesse e interaja com outros sistemas, como bancos de dados, APIs, ou até mesmo execute código.

### Configurando Agent no Bedrock: Classic Bedrock Agents
- Para configurar um agente no Bedrock, primeiro você fornece uma instrução para o modelo de fundação, explicando o que o agente deve fazer e quais ações ele pode executar. 

  - **Exemplo**: "Você é um assistente de atendimento ao cliente, e pode acessar o banco de dados de clientes para fornecer informações sobre pedidos, status de entrega e histórico de compras."

- Com as instruções fornecidas, você então define os **Action Groups**, que incluem as ações que o agente pode usar para interagir com outros sistemas.
  - Exemplo:
    - Ação: `GetOrderStatus`
    - Parâmetros: `orderId`
    - Descrição: "Recupera o status do pedido com base no ID fornecido."
  
  - As ações podem ser definidas usando schemas de OpenAPI (Tipo Swagger), para a integração com APIs RESTful, ou então por meio de funções lambdas, para a execução de código personalizado.

### AgentCore 
- Uma alternativa mais moderna para a configuração de agentes é o Bedrock AgentCore, que oferece uma plataforma de Runtime para agentes, permitindo maior flexibilidade, escalabilidade e integração com diversos sistemas de forma mais eficiente.

- Através dele você pode fazer a hospedagem de um agente construído em qualquer framework (como LangChain, LlamaIndex, Strands e outros), permitindo maior flexibilidade na escolha das ferramentas e bibliotecas utilizadas para desenvolver o agente.

- Ele possui features mais avançadas em comparação com os agentes clássicos, incluindo:
  - Gerenciamento de memória
  - Gerenciamento de tools utilizadas pelo agente
  - Suporte a integração com APIs externas e servidores MCP
  - Observabilidade integrada via CloudWatch
  - Controle de permissões e acessos de usuários ao seu agente


## Otimização de Prompts

- O Bedrock nos permite modificar a forma como interagimos com a LLM para além do prompt, isso é feito por meio de outros parâmetros, sendo eles:

  - **Temperatura (0 - 1)**: Define a criatividade da resposta.
    - Valores baixos gerarão respostas mais conservadoras, repetitivas e óbvias.
    - Valores altos gerarão respostas mais diversa, imprevisíveis, e com provável incoerência.

  - **TOP P (0 - 1)**: Define a variedade de palavras usadas na resposta, considerando a probabilidade cumulativa das palavras.
    - Valores baixos limitarão a resposta a um vocabulário mais restrito, resultando em respostas mais focadas e coerentes.
    - Valores altos permitirão que o modelo escolha entre um vocabulário mais amplo, resultando em respostas mais variadas e criativas.

  - **TOP K (0 - 500)**: Define o número de palavras a serem consideradas na geração da resposta.
    - Valores baixos limitarão a resposta a um conjunto menor de palavras, resultando em respostas mais focadas e coerentes.
    - Valores altos permitirão que o modelo escolha entre um conjunto maior de palavras, resultando em respostas mais variadas e criativas.
  
  - **Max Length**: Define o número máximo de tokens que a resposta pode conter.
    - Valores baixos limitarão a resposta a um número menor de tokens, resultando em respostas mais curtas e diretas, ou até mesmo respostas incompletas.
    - Valores altos permitirão que o modelo gere respostas mais longas e detalhadas, mas também podem resultar em respostas mais verbosas e com perda de foco.

- ***Observação**: nenhum desses parâmetros afetará a latência da resposta*.

## A API `Converse`
- O Bedrock possui uma API chamada `Converse`, que é extremamente flexível e permite que você possa interagir da mesma forma com diferentes LLMs.

- Ela foi projetada especificamente para padronizar a criação de interações com LLMs, evitando que você tenha que reescrever código quando troca de modelo (por exemplo, sair do Claude para ir para o Amazon Nova).

## Prompt Management
- O Bedrock possui uma feature chamada "Prompt Management", que permite gerenciar e reutilizar prompts de forma eficiente.

- Através dele, você pode criar, armazenar e gerenciar prompts reutilizáveis, facilitando a manutenção e a consistência das interações com a LLM.
  - Além disso, todos os prompts são versionáveis e suas edições podem ser auditadas, garantindo rastreabilidade e controle sobre as alterações realizadas.

- O uso dele é **extremamente recomendado em cenários de construção de aplicações baseadas em LLMs**, onde a consistência e a reutilização de prompts são cruciais para manter a qualidade das respostas geradas pelo modelo.

## Prompt Routing
- O Prompt Routing é uma feature bem interessante do Bedrock que te permite direcionar prompts para diferentes modelos de uma mesma família para balancear qualidade de resposta, desempenho e custos.

- Ao invés de mandar todas as requisições para um modelo poderoso e caro, você pode utilizar o Prompt Routing para direcionar algumas requisições para modelos mais leves e econômicos, mantendo um bom equilíbrio entre custo e desempenho.

- Basicamente, ele faz o teste de inferência nos modelos que você selecionou como alvo de roteamento e avalia a qualidade das respostas geradas e o custo associado a elas, tomando de maneira automática a decisão de qual modelo utilizar para cada requisição.
  - Tudo é feito usando um mesmo endpoint, então você não precisa configurar diferentes endpoints para cada modelo, tudo funciona de maneira gerenciada pelo próprio Bedrock.

- Com essa abordagem, você consegue uma economia de até 40% nos custos de inferência, dependendo do perfil de uso e da família de modelos utilizada.

## Knowledge Bases
- As Knowledge Bases do Bedrock são repositórios de conhecimento que permitem armazenar, organizar e consultar informações de forma estruturada.

- Com elas, é possível utilizar [RAG](../certificacoes/ai-practitioner/Rag.md) (Retrieval-Augmented Generation) para melhorar a qualidade das respostas geradas pela LLM, integrando informações externas de forma eficiente.

- Para que um dado possa ser integrado a uma Knowledge Base, ele precisa ser vetorizado por um modelo de embeddings, que transforma o conteúdo em representações numéricas que podem ser armazenadas e consultadas de forma eficiente.

- Como fonte de dados para as KBs, podem ser utilizadas diversas opções como:
  - Amazon S3
  - Confluence
  - Google Drive
  - Microsoft OneDrive
  - Microsoft SharePoint
  - Web Crawler

- A partir destas fontes de dados desestruturadas, a KB utiliza um modelo de embeddings para transformar o conteúdo em vetores, e então permite armazenar e consultar essas informações de forma eficiente em **Vectors Stores** como:
  - Amazon OpenSearch
  - Amazon Neptune
  - Amazon Aurora (RDS)
  - Pinecone
  - Amazon S3 Vectors

- Você pode controlar o **Chunking** do conteúdo, definindo a estratégia de divisão dos dados em pedaços menores na hora de armazenar o vetor. 
  
  - É importante fazer a escolha correta aqui para que a recuperação de informações seja eficiente e relevante, evitando que pedaços muito grandes ou muito pequenos comprometam a qualidade das respostas geradas pela LLM. Estas são as estratégias disponíveis no Bedrock:

    - **FIXED_SIZE**: Divide o conteúdo por contagem de tokens.
    
    - **HIERARCHICAL**: Divide o conteúdo em duas camadas: uma camada "pai" que agrupa vários chunks "filhos", excelente para documentos longos, contratos e guias com passo-a-passo.

    - **SEMANTIC**: Divide o conteúdo com base em similaridade semântica, agrupando informações relacionadas de forma inteligente, ideal para textos complexos e contextos ricos em significado, como transcrições e artigos acadêmicos.

    - **NONE**: Não realiza divisão do conteúdo em chunks, armazenando o conteúdo de um arquivo como um único vetor. Ideal para conteúdos curtos ou quando a granularidade não é necessária.

    - **CUSTOM**: Permite definir uma estratégia de chunking personalizada através de uma função lambda, oferecendo flexibilidade total para atender a necessidades específicas de divisão de conteúdo.
  
      - ***Observação**: Não existe uma estratégia chamada "CUSTOM" na API do Bedrock, para aplicar o chunking customizado você deve usar o parâmetro `CustomTransformationConfiguration`, que permite definir a função lambda a ser executada após o chunking padrão, que deve ser `NONE` caso você queira aplicar apenas transformação personalizada.*