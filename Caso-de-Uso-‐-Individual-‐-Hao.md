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

![image](https://github.com/Gugrggg/ProjetoSoftware/assets/125098691/9fe4c5ab-3ccf-4a3f-9aa8-cf39a84b5200)


**Fluxo de Exceção** - Falha no Processamento do Pagamento

![image](https://github.com/Gugrggg/ProjetoSoftware/assets/125098691/3e8b2eb8-ed1a-4019-a7b5-a2e801b28c99)



**Regras de Negócio Casos de Uso**

![image](https://github.com/Gugrggg/ProjetoSoftware/assets/125098691/e571beec-cbf5-4cdf-ba5e-ed19417a3b7d)




**Caso de Uso em Figma**

![image](https://github.com/Gugrggg/ProjetoSoftware/assets/125098691/95978579-c53c-4c49-b120-11a2e3142ac9)

https://www.figma.com/file/jdspyKtPrBYY1g4S1PJC0n/Untitled?type=design&node-id=0%3A1&mode=design&t=8dkbEaRnyqN1mWmp-1