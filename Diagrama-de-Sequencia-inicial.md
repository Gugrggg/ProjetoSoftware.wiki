# **Diagrama de Sequencia inicial**

 

![Imagem do WhatsApp de 2024-05-04 à(s) 23 15 04_bf703ee2](https://github.com/Gugrggg/ProjetoSoftware/assets/125098691/59c07e69-52b9-4243-8920-7a5ecf91f3ed)


# **Descrição dos Canais**

Canal 1: Cliente

Função: O cliente realiza o processo de login ou criação de conta.   
Mensagens:
"solicitarLogin()" — Solicitar login
"criarConta()" — Criar conta

Canal 2: Interface do Cliente

 Função: Recebe as solicitações de login ou criação de conta e encaminha para o sistema de pedidos.       
 Mensagens:
"validarUsuario()" — Validar usuário
"registrarUsuario()" — Registrar usuário

Canal 3: Sistema de Pedidos

 Função: Valida as informações de login, recebe os pedidos dos clientes e verifica a disponibilidade do item com o sistema do restaurante.    
 Mensagens:
"verificarDisponibilidade(idItem)" — Verificar disponibilidade do item

Canal 4: Sistema de Pagamento

 Função: Recebe a solicitação de pagamento do sistema de pedidos, processa o pagamento e retorna a confirmação.   
  Mensagens:
"processarPagamento(detalhes)" — Processar detalhes do pagamento

Canal 5: Sistema do Restaurante

 Função: Confirma a disponibilidade do item, prepara o pedido e notifica o sistema de pedidos que o pedido está pronto.   
 Mensagens:
"entregarPedido(idPedido)" — Entregar pedido

Canal 6: Sistema de Entrega

 Função: Recebe o pedido pronto do sistema do restaurante, entrega ao cliente e confirma a entrega para o sistema de pedidos.   
 Mensagens: Normalmente envolve processos de confirmação de entrega, como "confirmarEntrega(idPedido)".

# **Descrição das Ações dos Atores**

**Cliente (Clientes)**

 Funções: Executa ações desde a criação de conta até a recepção do pedido.

 Ações: Criar conta, fazer pedido, rastrear pedido, cancelar pedido, aceitar entrega, receber atualizações do status de entrega.

**Restaurante (Restaurantes)**

 Funções: Administra ações desde a aceitação dos pedidos até a atualização de informações do pedido.

 Ações: Aceitar pedidos, preparar e enviar pedido, atualizar informações do pedido.

**Entregador (Entregador)**

 Funções: Realiza ações desde a recepção do pedido até o processamento de reembolsos.

 Ações: Receber pedido, utilizar código de confirmação, processar reembolso.