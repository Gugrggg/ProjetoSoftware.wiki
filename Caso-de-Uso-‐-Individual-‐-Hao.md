**1. Identificador:** UC0022. 

**2.Nome:** Fazer Pedido

**3.Atores:** Clientes

**4.Sumário:** O caso de uso "Fazer Pedido" permite que o cliente escolha itens de um menu em um restaurante selecionado, adicione-os ao carrinho, confirme os detalhes do pedido, selecione uma forma de pagamento e finalize a compra.

**5. Complexidade:** Média (a complexidade pode variar dependendo das opções disponíveis, como escolhas de personalização de pratos, opções de pagamento, etc.)

**6. Regras de Negócio:** 
O cliente deve estar logado na plataforma.
O pedido mínimo deve atender ao valor estipulado pelo restaurante.
Os métodos de pagamento disponíveis devem ser verificados (cartão de crédito, débito, vale-refeição, etc.).
O endereço de entrega deve estar dentro da área de atendimento do restaurante.


**7. Pré-condições:**	
* O cliente está autenticado na plataforma.
* O cliente selecionou um restaurante dentro da área de serviço.



**8. Pós-condição:**
* O pedido é registrado no sistema, e o restaurante recebe a notificação para preparar a comida.
	
**9. Pontos de Inclusão:**
* Selecionar Restaurante: o cliente precisa ter selecionado um restaurante antes de fazer um pedido.
* Rastrear Pedido: após fazer o pedido, o cliente pode querer rastrear o status do pedido.

**10. Pontos de Extensão:**
* Modificar Pedido: o cliente pode querer modificar o pedido após a conclusão (dentro de um tempo limitado).
* Cancelar Pedido: o cliente pode cancelar o pedido dentro de um tempo limitado após a realização.

**Fluxo Principal**


![image](https://github.com/Gugrggg/ProjetoSoftware/assets/125098691/1eaaeafd-2702-4aa1-b806-892a649afb6c)

**Fluxo Alternativo** - Escolha de Itens Indisponíveis

**Fluxo de Exceção** - Falha no Processamento do Pagamento

**Regras de Negócio Casos de Uso**
