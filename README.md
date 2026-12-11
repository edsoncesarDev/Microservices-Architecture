# Microservices-Architecture

Microsserviços em ASP.NET Core (GeekShopping), com gateway, autenticação JWT, PostgreSQL e RabbitMQ.

## Configuração local

Senhas e chaves não ficam no repositório. Antes de executar, defina as variáveis de ambiente:

| Variável | Conteúdo |
| --- | --- |
| `Jwt__SecretKey` | chave de assinatura com pelo menos 32 caracteres, igual em todos os serviços |
| `ConnectionStrings__DefaultConnection` | conexão do PostgreSQL de cada serviço que usa banco |

O modelo de cada conexão está no `appsettings.json` do serviço, com a senha marcada como `<definir>`.
