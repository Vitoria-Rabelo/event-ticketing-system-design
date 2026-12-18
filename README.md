# event-ticketing-system-design

# Arquitetura - Sistema de Venda de Ingressos

Desenho de arquitetura pensado para lidar com picos altos de acesso na venda de ingressos.

## Diagrama

![!Arquitetura](./arquitetura.png)

## Como funciona

- **CDN / WAF + Load Balancer:** absorvem o tráfego inicial, entregam arquivos estáticos e ajudam a barrar requisições maliciosas ou bots.
- **Sala de Espera (Fila FIFO):** em vez de liberar todo mundo direto para o checkout, o usuário entra em uma fila virtual e recebe um token com sua posição. A ordem é definida pela chegada na fila, evitando que alguém com conexão mais rápida passe na frente durante a compra.
- **Reserva atômica no Redis:** ao chegar a vez do usuário, a API reserva o ingresso no Redis de forma atômica (`DECR` ou script Lua) com um TTL (ex.: 10 minutos). Isso evita vender mais ingressos do que o disponível. Se o tempo acabar sem pagamento, o ingresso volta para o estoque.
- **PostgreSQL + Pagamento assíncrono:** o pedido é criado como pendente no banco relacional. O gateway de pagamento notifica via webhook quando aprovado, um worker confirma a venda, gera o QR Code e dispara o envio por e-mail/notificação.
