Trabalho de Desenvolvimento de Sistemas

TG1

Caso de Uso: Fazer Pedidos Online

-Ator Principal: Cliente

-Breve Descrição: Este caso de uso permite que um cliente faça um pedido de comida online em um restaurante

-Pré Condições: O cliente está autenticado no sistema O restaurante aceita pedidos online Cliente tem um carrinho de compra vazio

-Fluxo Principal: O cliente acessa o sistema e faz login com suas credenciais O sistema verifica as credenciais do cliente e concede o acesso O cliente navega pelo menu do restaurante, que lista os pratos disponíveis. O cliente seleciona os itens desejados no menu, escolhendo a quantidade e qualquer opção adicional (por exemplo, tamanho, ingredientes extras). O sistema adiciona os itens selecionados ao carrinho de compras do cliente. O cliente pode continuar navegando pelo menu e adicionando mais itens ao carrinho. Quando o cliente termina de fazer seu pedido, ele acessa o carrinho de compras para revisar os itens selecionados. O cliente pode remover itens do carrinho, ajustar quantidades ou fazer outras modificações, se necessário. Após revisar e confirmar o pedido, o cliente prossegue para a finalização do pedido. O sistema solicita que o cliente escolha o método de pagamento (por exemplo, cartão de crédito, PayPal). O cliente insere as informações de pagamento necessárias, como número do cartão e data de validade. O sistema verifica as informações de pagamento e confirma se a transação foi bem-sucedida. O sistema confirma o pedido e envia um resumo do pedido para o cliente, incluindo a estimativa do tempo de entrega. Diagrama de Caso de Uso


![Captura de tela 2024-03-28 080657](https://github.com/Nobreguera/UML-/assets/147204704/b424e674-1120-4c1d-923f-40bfdbae2a04)

-Fluxo Alternativo: No passo 7, se o cliente decidir cancelar o pedido, ele pode esvaziar o carrinho ou simplesmente sair sem finalizar o pedido. No passo 12, se ocorrer um erro no processamento do pagamento, o sistema notificará o cliente e permitirá que ele insira informações de pagamento corretas.

-Pós Condições: O pedido é registrado no sistema. O restaurante recebe o pedido e o prepara para entrega. O cliente recebe um resumo do pedido com o valor de cada item que o mesmo pediu e o valor total.

