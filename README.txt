BAOZI STORE - API REST

Projeto Java 21 + Spring Boot 4.2.0 + Spring MVC + Spring Data JPA + H2.
Importar no Eclipse como: File > Import > Maven > Existing Maven Projects.
Selecionar a pasta baozi-store-pronto (a pasta que contém pom.xml).
Depois: botão direito no projeto > Maven > Update Project.
Executar BaoziStoreApplication.java > Run As > Java Application.

Endpoints:
POST/GET /clientes
GET/DELETE /clientes/{id}
POST/GET /produtos
GET/DELETE /produtos/{id}
POST/GET /pedidos
GET/DELETE /pedidos/{id}

Exemplos JSON:
Cliente: {"nome":"Seu Nome - RU XXXXXXX","clienteDesde":"2026-11-28"}
Produto: {"nome":"Baozi tradicional","preco":18.90,"estoque":true}
Pedido: {"clienteId":1,"produtoId":1,"quantidade":2}

H2 console: http://localhost:8080/h2-console
JDBC URL: jdbc:h2:file:./data/baozi_store
User: sa
Password: (vazia)
