# Arquitetura Multi-Agêntica

- A arquitetura multi-agêntica envolve a utilização de múltiplos agentes de IA que colaboram entre si para resolver problemas complexos, tomar decisões e executar tarefas de forma coordenada.

- Cada agente é responsável por uma parte específica do problema ou tarefa, e eles se comunicam entre si para compartilhar informações, coordenar ações e tomar decisões coletivas.

- Essa abordagem permite que sistemas complexos sejam divididos em componentes menores e mais gerenciáveis, aumentando a eficiência, a robustez e a capacidade de adaptação do sistema como um todo.

## Estrutura

- Uma **LLM orquestradora** coordena a interação entre os diferentes agentes (workers), distribuindo tarefas, agregando informações e garantindo que os objetivos do sistema sejam alcançados de forma eficiente.

- Os **agentes (workers)** são responsáveis por executar tarefas específicas atribuídas pela LLM orquestradora, processando informações, tomando decisões locais e reportando os resultados de volta para a orquestradora, que sintetiza essas informações para tomar decisões globais e coordenar o sistema de forma eficiente.

![Diagrama da arquitetura multi-agêntica](./images/diagrama-multi-agents.png)

## Quando Usar?
- A arquitetura multi-agêntica é indicada quando se lida com problemas complexos que podem ser divididos em sub-tarefas independentes, permitindo que diferentes agentes trabalhem de forma paralela e coordenada.

- É útil em cenários complexos onde um único agente fica com Tools demais e não consegue escolher corretamente qual usar quando uma tarefa é atribuída a ele.
  - Quando passamos para um contexto multi-agêntico, cada agente pode se especializar em um conjunto específico de tools, tornando a escolha mais eficiente e precisa.

- Também é adequada quando há necessidade de escalabilidade, adaptabilidade e resiliência, pois a falha de um agente não compromete todo o sistema, desde que a orquestração seja bem projetada.