# GraphQL

Die ständige Weiterentwicklung von Web-Service-Technologien und Entwicklung von neuen, speziellen Anwendungsfällen entstand der Bedarf für einen neuen API-Ansatz. Facebook entwickelte also im Jahr 2012 aufgrund der Schwächen der bestehenden Architekturstile, wie REST und WSDL, und den derzeitigen Anforderungen GraphQL.

## Grundlagen

GraphQL ist eine Abfragesprache für APIs und eine serverseitige Laufzeitumgebung für die Ausführung von Abfragen unter Verwendung eines Typsystems, welches für die abgefragten Daten definiert ist. GraphQL ist nicht an einer bestimmten Datenbank oder an einem bestimmten Speicher gebunden, sondern wird stattdessen durch den vorhandenen Code und den entsprechenden Daten gestützt.  

![graphql](https://user-images.githubusercontent.com/22655464/56164716-95f25100-5fd1-11e9-98e9-5faf1cb0d446.PNG)

```
type Product {
  id: ID!
  title: String!
  description: String!
  imageUrl: String
  ratings: [Rating]!
  averageRatingScore: Float
}
  
type Customer {
  id: ID!
  name: String!
  ratings: [Rating]!
}
  
  
type Rating {
  id: ID!
  product: Product!
  customer: Customer!
  score: Int!
  comment: String!
}
  
type Query {
  getProduct(productId: ID!) : Product
}
  
type Mutation {
rateProduct(productId: ID!, customerId: ID!, score: Int!, comment: String!) : Rating!
}
```
Beispiel eines GraphQL-Schemas für einen Webshop  
Quelle: [Einführung in GraphQL - JAXEnter](https://jaxenter.de/einfuehrung-in-graphql-71048)


## Fragen

## Fragen

* GraphQL Server auch als API-Gateway?
* (Geringe) Nutzlast bei der Übertragung von Medien (Produktbilder) bei der Verwendung von GraphQL?
* Kollaboratives Arbeiten der Erzeuger ermöglichen mithilfe von asynchroner Kommunikation (Websockets)?
* HTTPS verwenden: wo werden die Microservices deployed?