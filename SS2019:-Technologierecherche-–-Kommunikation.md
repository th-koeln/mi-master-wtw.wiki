# REST in der Praxis

* Heutige Anwendungen nicht ganz Stateless. Session in irgendeiner Art vorhanden.  
* Keine unterschiedlichen Repräsentationen vorhanden (oft nur XML und/oder JSON)  
* HATEOAS - nicht wirklich in Verwendung - man muss sich auf eine Semantik einigen  
* Die meisten Schnittstellen im Web sind nur REST-like  
* "Endpoint-Hell" mit N*M Endpoints (N = Anzahl der Entitäten, M = CRUD Operationen)  
* Unterschiedliche Endpoints werden benötigt  (starke Spezialisierung)  
* " Tatsächliche REST-Konformität würde heutige Front-End-Anwendungen erzwingen, wie SAP-Anwendungen aus dem Jahr 2000 auszusehen."

Quelle: [Working Draft - REST vs. GraphQL](https://workingdraft.de/382/)

# GraphQL

Die ständige Weiterentwicklung von Web-Service-Technologien und Entwicklung von neuen, speziellen Anwendungsfällen entstand der Bedarf für einen neuen API-Ansatz. Facebook entwickelte also im Jahr 2012 aufgrund der Schwächen der bestehenden Architekturstile, wie REST und WSDL, und den derzeitigen Anforderungen GraphQL.

## Grundlagen

GraphQL ist eine Abfragesprache für APIs und eine serverseitige Laufzeitumgebung für die Ausführung von Abfragen unter Verwendung eines Typsystems, welches für die abgefragten Daten definiert ist.Serverseitig wird hierbei eine Schnittstelle erstellt, welche Datenstrukturen, sowie mögliche Operationen für Clients bereitstellt, welche nun über HTTP-Requests erreichbar sind.

GraphQL-Schnittstellen unterliegen hierbei folgenden Design-Prinzipien (Quelle: https://graphql.github.io/graphql-spec/June2018/#sec-Overview):

* Eine GraphQL-Schnittstelle ist hierarchisch aufgebaut. Datenstrukturen sind verschachtelt um ihre Zusammenhänge aufzuzeigen und logische Verknüpfungen herzustellen (im JSON-Format). Auch die Abfrage eines Clients ist dementsprechend hierarchisch aufgebaut, wodurch eine natürliche Datenüberführung erreicht werden soll.

* Durch GraphQL soll eine produktzentrierte Herangehensweise ermöglicht werden. Der Aufbau einer Datenstruktur beginnt hier bei den Anforderungen des Front-Ends. Zudem sind diese Datenstrukturen stets auf neue Anforderungen überführbar.

* Eine GraphQL-Schnittstelle ist stark typisiert. Es wird ein Kontext abhängiges Typensystem geschaffen, auf welches innerhalb von Requests zugegriffen werden kann. Dieses Typensystem gilt als Rahmenwerk der Interaktion, wodurch Requests schon vor der Ausführung auf ihre syntaktische Korrektheit und Validität geprüft werden können. Somit sind server- als auch clientseitig wenig bis keine Typ-Überprüfungen notwendig.

* Bei einer Anfrage spezifiziert der Client selbst, welche Daten bzw. Attribute er von Entitäten / Ressourcen haben möchte (solange diese in den, vom Server vorgegebenen, Möglichkeiten liegen). Hierbei wird vom Client jeder Key angegeben, dessen Value er haben möchte. Als Rückgabe erhält er nun exakt diese Daten. Durch die Schachtelung der Datenstrukturen wird so eine minimale Anzahl von Anfragen benötigt, deren Datenmenge auf das minimal benötigte reduziert ist.

* GraphQL ist introspektiv und das Typensystem eines Servers somit durchsuchbar. Hierdurch sind unterstützende Werkzeuge erstellbar, welche mit allen GraphQL-Schnittstellen interagieren können.

![graphql](https://user-images.githubusercontent.com/22655464/56164716-95f25100-5fd1-11e9-98e9-5faf1cb0d446.PNG)

GraphQL verfügt über ein Typsystem, welches die Fähigkeiten einer API definiert. Die Typen, welche über die API verfügbar gemacht werden, sind als Schema in der GraphQL (SDL) Schema Definition Language beschrieben. Das Schema dient als Contract zwischen Cleint und Server, um zu beschreiben wie ein Client Daten abrufen kann. Das Schema ermöglicht also eine unabhängige Arbeit am Client und Server, da der Austausch von Datenstrukturen bekannt ist. Frontend-Teams können mithilfe der SDL ihre Anwendungen einfach testen, indem sie die erforderlichen Datenstrukturen nachahmen. Sobald der Server bereit ist, können die Clients den richtigen Server anfragen.

Quelle: [GraphQL vs REST - A comparison](https://www.howtographql.com)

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

GraphQL ist zudem nicht an eine bestimmte Art von Datenbanken oder anderen Speicher gekoppelt. Zu jedem Typen und jedem Attribut dieser Typen muss Serverseitig ein entsprechender Resolver geschaffen werden. Ein Resolver ist hierbei eine Funktion, welche bei einer Abfrage dieses Typen / Attributes entsprechende Daten beschafft und bereitstellt.

Anders als bei REST-Architekturen stellen GraphQL-Server lediglich einen Endpunkt zur verfügung, über welchen alle Abfragen statt finden. Zugriffe werden somit nicht über die URL, sondern den Body eines Requests definiert und finden somit stets in Form eines HTTP-POSTs statt (egal ob Daten angefragt oder verändert werden sollen). Auch der Statuscode unterscheidet sich nicht. Hier wird stets der Code 200 zurück gegeben, egal ob der Zugriff erfolgreich war, oder nicht (außer die Anfrage war syntaktisch nicht korrekt, dann der Statuscode 404).

Allgemein ist GraphQL vor allem auf die Web-Welt zugeschnitten. Gerade Projekte mit großen und verzweigten Datenstrukturen, sowie sich schnell ändernde Projekte profitieren von der hierarchischen und flexiblen Arbeitsweise.

### GraphQL-Client

* Client spezifiziert auf welcher Ebene eine Entität abgefragt wird (SQL-ähnlich)  

Beispiel:  
Shopping Cart-> Items  
Desktop alle Produktinformationen  
Mobile eine Teilmenge (Bsp nur Titel, Bild und Preis)  

### GraphQL-Server

* Server spezifiert welche Entitäten vorhanden sind, wie diese zusammenhängen und wer auf diese zugreifen darf.

Resolver implementieren. Bsp: Wie kommt man von Carts zu Items? (REST-Schnittstelle im Hintergrund - nur einen Endpoint mit einer GraphQL Library)

**Backend einmal bauen** Es muss nichts geändert werden, bei einem REST-Ansatz schon. Reduziert die Abstimmungsaufwände erheblich!

Eher untypisch mehrere Microservices direkt mit einem Client anzufragen (Gateway-Lösung)

### Service-zu-Service Kommunikation
REST-Schnittstellen vermeiden. An dieser Stelle eher GraphQL mit einer WebSocket/MessageQueue-Verbindung (als Broker) verwenden. Man formuliert per GraphQL die Query im Payload. Pro Service gibt es einen GraphQL-Endpoint.

Spezielle HTTP basierten Features und Authetifikation trotzdem auf REST-Endpoints auslagern.

## Interessante Features

* GraphiQL
* GraphCMS (Backend mit Interface (vgl. Wordpress))
* Graphcool (Backend ohne Interface)

## Fragen

* GraphQL Server auch als API-Gateway?
* (Geringe) Nutzlast bei der Übertragung von Medien (Produktbilder) bei der Verwendung von GraphQL?
* Kollaboratives Arbeiten der Erzeuger ermöglichen mithilfe von asynchroner Kommunikation (Websockets)?
* HTTPS verwenden: wo werden die Microservices deployed?