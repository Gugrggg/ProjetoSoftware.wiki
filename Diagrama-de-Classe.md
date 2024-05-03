# Domínio de negócio

![image](https://github.com/Gugrggg/ProjetoSoftware/assets/124708512/9ce99b91-a919-4007-9a96-1ca7f8d2a8d1)

## Dicionário do modelo

Cliente: Representa o cliente que realiza pedidos. Pode estar envolvido em diversas avaliações e realiza pagamentos.

Avaliação: Refere-se às avaliações ou resenhas que os clientes possam fazer.

Entregador: Esta classe representa a pessoa que realiza as entregas dos pedidos aos clientes.

Entrega: Detalha a entrega feita pelo entregador ao cliente.

Pedido: Engloba todo o pedido realizado pelo cliente, que pode conter vários itens.

Item: Um item específico dentro de um pedido. Este pode ser um prato, uma sobremesa ou qualquer outra parte de um menu.

Prato: Específico do menu, refere-se a um prato que pode ser pedido. Está ligado ao restaurante que o produz e faz parte do cardápio.

Sobremesa: Similar ao prato, mas específico para sobremesas.

Cardápio: Representa o cardápio oferecido pelo restaurante, que inclui pratos e sobremesas.

Pagamento: Detalhes do pagamento realizado pelo cliente.

Restaurante: A classe do restaurante que oferece os pratos e sobremesas, organiza os cardápios e recebe pedidos.

Categoria de Cozinha: Representa diferentes estilos ou tipos de culinária que o restaurante oferece.

## Associações entre as classes

Cliente - Pedido: Um cliente faz pelo menos um pedido (1...*), e cada pedido é feito por um cliente (1).

Pedido - Item do Pedido: Um pedido contém um ou mais itens do pedido (1...*), e cada item do pedido está contido em um pedido (1).

Item do Pedido - Restaurante: Um item do pedido é produzido por um restaurante (1), e um restaurante produz muitos itens do pedido (1...*).

Restaurante - Categoria de Cozinha: Um restaurante pertence a uma categoria de cozinha (1), e uma categoria de cozinha pode estar associada a muitos restaurantes (1...*).