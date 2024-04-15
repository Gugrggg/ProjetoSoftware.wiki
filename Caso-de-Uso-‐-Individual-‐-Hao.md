**1. Identificador:** UC0022. 

**2.Nome:** Fazer Pedido

**3.Atores:** Clientes

**4.Sumário:** Permite que o cliente escolha itens de um menu em um restaurante selecionado, adicione-os ao carrinho, confirme os detalhes do pedido, selecione uma forma de pagamento e finalize a compra

**5. Complexidade:** Média 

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

![image](https://github.com/Gugrggg/ProjetoSoftware/assets/125098691/ea8f9765-47b2-4d0e-afcc-826bda3174a8)


**Fluxo Alternativo** 

![image](https://github.com/Gugrggg/ProjetoSoftware/assets/125098691/15d0183e-1038-45fb-bf23-9712d99201ad)




**Fluxo de Exceção** 

![image](https://github.com/Gugrggg/ProjetoSoftware/assets/125098691/607611aa-d020-40eb-a4b1-25b272030a64)





**Regras de Negócio Casos de Uso**


![image](https://github.com/Gugrggg/ProjetoSoftware/assets/125098691/07e26c7e-94dc-4187-98f7-fbf9d1e86e91)






**Caso de Uso em Figma**

![image](https://github.com/Gugrggg/ProjetoSoftware/assets/125098691/95978579-c53c-4c49-b120-11a2e3142ac9)

https://www.figma.com/file/jdspyKtPrBYY1g4S1PJC0n/Untitled?type=design&node-id=0%3A1&mode=design&t=8dkbEaRnyqN1mWmp-1