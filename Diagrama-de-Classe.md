# Domínio de negócio

![image](https://github.com/Gugrggg/ProjetoSoftware/assets/124708512/9ce99b91-a919-4007-9a96-1ca7f8d2a8d1)

## Dicionário do modelo

Cliente: Um indivíduo que usa o serviço. Eles escolhem itens do cardápio e fazem um pedido. Eles podem pagar por um pedido e fazer uma avaliação.

Cardápio: Conjunto de opções de comida disponíveis para o cliente. Contém pratos principais e sobremesas.

Pedido: Uma transação comercial em que o cliente solicita itens do cardápio. Está contido em um item do pedido e está associado a um pagamento.

Entregador: A pessoa que entrega o pedido ao cliente. Eles recebem uma avaliação do cliente.

Item do Pedido: Detalhes específicos dos itens que foram pedidos, produzidos pelo restaurante.

Prato Principal: Um tipo de item de comida que pode ser escolhido no cardápio.

Sobremesa: Um tipo de item de comida que é considerado um prato doce para ser consumido após o prato principal.

Restaurante: O local onde a comida é produzida e de onde o pedido é enviado.

Categoria de Cozinha: Classificação da comida oferecida pelo restaurante, pode ser parte de muitos restaurantes e ter muitos itens associados a ela.

## Associações entre as classes

Cliente - Pedido: Um cliente faz pelo menos um pedido (1...*), e cada pedido é feito por um cliente (1).

Pedido - Item do Pedido: Um pedido contém um ou mais itens do pedido (1...*), e cada item do pedido está contido em um pedido (1).

Item do Pedido - Restaurante: Um item do pedido é produzido por um restaurante (1), e um restaurante produz muitos itens do pedido (1...*).

Restaurante - Categoria de Cozinha: Um restaurante pertence a uma categoria de cozinha (1), e uma categoria de cozinha pode estar associada a muitos restaurantes (1...*).