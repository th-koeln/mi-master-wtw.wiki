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

![graphql](https://user-images.githubusercontent.com/22655464/56164716-95f25100-5fd1-11e9-98e9-5faf1cb0d446.PNG)

GraphQL-Schnittstellen unterliegen hierbei folgenden Design-Prinzipien (Quelle: [GraphQL-Spezifikation Overview (Juni 2018)](https://graphql.github.io/graphql-spec/June2018/#sec-Overview)):

* Eine GraphQL-Schnittstelle ist hierarchisch aufgebaut. Datenstrukturen sind verschachtelt um ihre Zusammenhänge aufzuzeigen und logische Verknüpfungen herzustellen (im JSON-Format). Auch die Abfrage eines Clients ist dementsprechend hierarchisch aufgebaut, wodurch eine natürliche Datenüberführung erreicht werden soll.

* Durch GraphQL soll eine produktzentrierte Herangehensweise ermöglicht werden. Der Aufbau einer Datenstruktur beginnt hier bei den Anforderungen des Front-Ends. Zudem sind diese Datenstrukturen stets auf neue Anforderungen überführbar.

* Eine GraphQL-Schnittstelle ist stark typisiert. Es wird ein Kontext abhängiges Typensystem geschaffen, auf welches innerhalb von Requests zugegriffen werden kann. Dieses Typensystem gilt als Rahmenwerk der Interaktion, wodurch Requests schon vor der Ausführung auf ihre syntaktische Korrektheit und Validität geprüft werden können. Somit sind server- als auch clientseitig wenig bis keine Typ-Überprüfungen notwendig.

* Bei einer Anfrage spezifiziert der Client selbst, welche Daten bzw. Attribute er von Entitäten / Ressourcen haben möchte (solange diese in den, vom Server vorgegebenen, Möglichkeiten liegen). Hierbei wird vom Client jeder Key angegeben, dessen Value er haben möchte. Als Rückgabe erhält er nun exakt diese Daten. Durch die Schachtelung der Datenstrukturen wird so eine minimale Anzahl von Anfragen benötigt, deren Datenmenge auf das minimal benötigte reduziert ist.

* GraphQL ist introspektiv und das Typensystem eines Servers somit durchsuchbar. Hierdurch sind unterstützende Werkzeuge erstellbar, welche mit allen GraphQL-Schnittstellen interagieren können.

Das Typsystem der Schnittstelle beschreibt und definiert in GraphQL die Fähigkeiten einer API. Die Typen, welche über die API verfügbar gemacht werden, sind als Schema in der GraphQL (SDL) Schema Definition Language beschrieben. Das Schema dient als Contract zwischen Client und Server, um zu beschreiben wie ein Client Daten abrufen kann. Das Schema ermöglicht also eine unabhängige Arbeit am Client und Server, da der Austausch von Datenstrukturen bekannt ist. Frontend-Teams können mithilfe der SDL ihre Anwendungen einfach testen, indem sie die erforderlichen Datenstrukturen nachahmen. Sobald der Server bereit ist, können die Clients diesen nun als richtige Datenquelle nutzen.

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

## Vorteile von GraphQL
* Hierarchische Aufbau der Datenstrukturen reduziert die Anzahl der Zugriffe auf ein Minimum

* Zugriffe sind sehr flexibel, wodurch eine lose Kopplung zwischen Client und Server erreicht wird. Somit kann eine große Anzahl von unterschiedlichen Clients mit der selben Schnittstelle abgedeckt werden

* Fördert die Entwicklung gegen Schnittstellen. Front-End und Back-End können parallel arbeiten und müssen nicht stetig in Kontakt stehen um Anpassungen vorzunehmen. So werden schnelle und unabhängige Produkt-Iterationen ermöglicht

* Clients können die erfragte Datenmenge reduzieren und nur die von ihnen benötigten Attribute anfragen (z.B. gut für mobile traffic). Die Kommunikation von Geräten mit schwankender oder schlechter Netzwerkanbindung wird somit ebenfalls stabiler

* Erhöhung der Geschwindigkeit durch Reduzierung der Datenmengen und Anzahl von Abfragen

* Schnittstellen bzw. Datenstrukturen können einfach erweitert werden, ohne die Funktionalität von Clients zu beeinflussen

* Durch die introspektive können Werkzeuge geschaffen werden, welche auch Projektübergreifend nutzbar sind (z.B. Autovervollständigung, Schema-Prüfung, Static documentation etc.)

* Die Typisierung reduziert den benötigten Code für Validierungen (gerade in einer untypisierten Sprache wie Javascript) und ermöglicht die syntaktische Überprüfung von Anfragen schon vor der Ausführung

* Typen können in unterschiedlichen Datenstrukturen wiederverwendet / referenziert werden, wodurch eine Reduktion des Codes entsteht

* Übersichtlichere Schnittstelle sowie Abfragen, da eine Abfrage die selbe Form wie die gewünschte Datenstruktur besitzt

* Die Schnittstellen verschiedener Microservices können einfach in ein API-Gateway zusammengefasst werden

* Einfache Überführung bestehender Architekturen auf GraphQL

* Besseres Logging und genauere Interpretation der angeforderten Daten, da Nutzer genau angeben, was sie benötigen. Anhand dieser Informationen kann die Schnittstelle und der gesamte Server optimiert werden (z.B. bei Zugriffen auf bestimmte Ressourcen mehr Rechenleistung einplanen)

## Nachteile von GraphQL
*  Automatische caches reagieren meist nur auf GET-Requests, sodass GraphQL hiervon nicht direkt profitiert (gerade browser- und mobile-caching)

* Routing zu Microservices kann arbeitsintensiver sein (GraphQL-Query muss interpretiert und ggf. mit anderen Anfragen vereint werden, URL ist einfacher zu interpretieren / zerlegen)

* Die Freiheit kann von Clients ausgenutzt werden, welche nun im schlimmsten Falle nahezu endlose Verschachtelungen in einen Request einbauen (soweit es die Datenstruktur erlaubt). Hier müssen spezielle Vorkehrungen getroffen werden

* Die fehlende Varietät der Statuscodes nimmt Entwicklern ein entscheidendes Unterscheidungsmerkmal um auf Fehler zu reagieren. Hierdurch wird weitere Logik benötigt um Fehler zu kompensieren (clientseitig)

* Viele Monitoring-Tools achten auf den Statuscode eines Response. Diese sind nun nicht mehr einsetzbar

* GraphQL ist noch recht neu, wodurch die Auswahlmöglichkeiten zwischen Frameworks begrenzt sind

* Undurchdachte GraphQL-Server können schnell unübersichtlich und überfüllt werden

* Im Gegensatz zu REST ist GraphQL noch recht neu, wodurch die Akzeptanz und Verständlichkeit der API zunächst geringer ausfallen kann (jeder kennt REST und weiß wie es funktioniert)

## GraphQL vs REST
![GraphQL_vs_REST](https://www.altexsoft.com/media/2019/03/word-image-5.png)
(Quelle: https://www.altexsoft.com/blog/engineering/graphql-core-features-architecture-pros-and-cons/)

## GraphQL-Client

* Der Client spezifiziert, welche Eigenschaften einer Entität abgefragt werden / er benötigt (SQL-ähnlich). Hierbei greift er auf die von dem Server vorgegebene Schnittstelle und dessen Queries / Mutations zu, kann jedoch nicht benötigte Attribute und verschachtelte Objekte auslassen, um die Datenmenge auf das von ihm benötigte Minimum zu reduzieren.
* Der Client erstellt anhand der benötigten Anfragen und Attribute eine eigene, Kontext-spezifische Abfragesprache (ggf. sogar DSL), welche als Sub-Set des, vom Server, angebotenen Schemas gesehen werden kann.

Beispiel: Shopping Cart -> Items  
 * Desktop alle Produktinformationen  
 * Mobile eine Teilmenge (Bsp nur Titel, Bild und Preis)  

## GraphQL-Server

* Der Server spezifiziert das Typsystem, also welche Entitäten vorhanden sind, wie diese zusammenhängen und wer auf diese zugreifen darf.
* Der Server stellt Resolver-Funktionen, welche die Logik hinter dem Schema darstellen (wie gelange ich an die angefragten Daten). Hierbei finden beispielsweise Zugriffe auf Datenbanken oder andere Services statt.
* Der Server interpretiert und dekonstruiert die Anfragen des Clients, um zu ermitteln, welche Daten von diesem benötigt / angefragt wurden (da eine Anfrage dynamisch vom Client auf dessen Bedürfnisse angepasst werden kann).
* Der Server stellt ermittelte Daten zu einem Objekt mit der vom Client angeforderten Struktur zusammen und übermittelt dieses an den Client.

[ Resolver implementieren. Bsp: Wie kommt man von Carts zu Items? (REST-Schnittstelle im Hintergrund - nur einen Endpoint mit einer GraphQL Library)

**Backend einmal bauen** Es muss nichts geändert werden, bei einem REST-Ansatz schon. Reduziert die Abstimmungsaufwände erheblich!

Eher untypisch mehrere Microservices direkt mit einem Client anzufragen (Gateway-Lösung) ]

## Service-zu-Service Kommunikation
REST-Schnittstellen vermeiden. An dieser Stelle eher GraphQL mit einer WebSocket/MessageQueue-Verbindung (als Broker) verwenden. Man formuliert per GraphQL die Query im Payload. Pro Service gibt es einen GraphQL-Endpoint.

Spezielle HTTP basierten Features und Authentifikation trotzdem auf REST-Endpoints auslagern.

# Schema Definition Language (SDL) / Typsystem & Resolver
Quelle: [GraphQL-Spezifikation Typsystem (Juni 2018)](https://graphql.github.io/graphql-spec/June2018/#sec-Type-System)

Folgende Beispiele für Resolver-Funktionen werden anhand von [graphql.js](https://github.com/graphql/graphql-js) definiert, da dieses eine GraphQL-Referenzimplementierung für Javascript darstellt und Resolver 
in der Spezifikation sehr abstrakt beschrieben sind.

## Queries / Mutations
### Beschreibung:
Queries und Mutations gehören zu den Root-Typen des Typsystems von GraphQL und sind somit die Eintrittspunkte für eine Anfrage. Sie können mit Funktionen verglichen werden, welche einen Funktionsnamen, Übergabeparameter und Rückgabewerte besitzen. Queries dienen hierbei der reinen Anfrage von Daten, Mutations der Erstellung und Veränderung von Entitäten. Auf CRUD bezogen sind Queries also das READ und Mutations das CREATE, UPDATE und DELETE.

### Typdefinition:
Bei der Typdefinition ist darauf zu achten, dass Queries und Mutations als eigenständige Typen gelten, deren Attribute die eigentlichen Anfragen darstellen.

```javascript
type Query {
  QueryName(ParameterName: ParameterTyp) : RueckgabeTyp

  getProduct(productId: ID!) : Product
}
  
type Mutation {
  MutationName(ParameterName: ParameterTyp) : RueckgabeTyp

  rateProduct(productId: ID!, customerId: ID!, score: Int!, comment: String!) : Rating!
}
```

### Resolver:
Query- und Mutation-Resolver sind, wie der jeweilige Typ, einem Query- / Mutation-Objekt als Attribut zuzuordnen. Der Attributs-Name ist hierbei identisch zu dem Type-Attribut aus dem Schema. Weiterhin sind diese Resolver Funktionen, welche vier Parameter übergeben bekommen: parent, args, context und info. Solche Funktionen sind oft asynchron, da sie auf andere Datenquellen zugreifen.

* parent: Beinhaltet das Objekt, was von einem vorherigen Resolver zurückgegeben wurde.
* args: Beinhaltet alle, von dem anfragenden Client, übergebenen Argumente.
* context: Beinhaltet geteilten internen state, welcher in jedem Resolver erreichbar ist (und beim Start des Servers festgesetzt wurde).
* info: Beinhaltet genaue Informationen über die Anfrage und dessen momentanen Status. (Welche Attribute wurden angefragt? Auf welcher Verschachtelungsebene befinde ich mich? etc.)

```javascript
Query {
  QueryName: (parent, args, context, info) => {
    // 1. Benötigte Argumente und andere Informationen aus den Übergabeparametern ermitteln
    // 2. Benötigte Daten anfordern (z.B. aus einer Datenbank oder anderem Service)
    // 3. Daten zurückgeben
  }

  getProduct: async (parent, args, context, info) => {
    const { productId } = args
    const product = await productDB.get(productId)
    return product
  }
}
```

## Scalar Type
### Beschreibung:
Wie in Java oder anderen objektorientierten Sprachen finden sich auch bei GraphQL Scalar-Typen, welche als grundlegende Typen gelten, aus denen sich alle anderen Typen zusammensetzen. Diese sind unter anderem:

* Int
* Float
* String
* Boolean
* ID : Ähnlich dem String-Type. Hat eher eine symbolische Bedeutung und repräsentiert einzigartige und nicht menschlich lesbare (ausgehend vom Sinn) Identifikationen.

Es können zudem eigene Scalar-Types definiert werden, hierbei ist jedoch anzugeben wie diese serialisiert und deserialisiert werden.

### Typdefinition:
```javascript
  scalar DateTime
```

### Resolver:
Ein Resolver für Scalar-Types muss mindestens 4 Eigenschaften angeben:

* name: Name des Typen.
* serialize: Wie wird der Wert vom Server serialisiert, bevor er an den den Client geschickt wird.
* parseValue: Wie wird ein Wert interpretiert, der als Variable übergeben wurde.
* parseLiteral: Wie wird ein Wert interpretiert, der inline direkt in einer Query als String angegeben wurde.
* (Optional) description: Beschreibung des Typen.

(sehr gut beschrieben [hier](https://stackoverflow.com/a/41513681))

```javascript
DateTime: new GraphQLScalarType({
  name: 'DateTime',
  description: 'The `DateTime` scalar represents a date and time following the ISO 8601 standard',
  serialize(value) {
    // value sent to the client
    return value
  },
  parseValue(value) {
    // value from the client
    if (!moment(value).isValid) {
      throw new TypeError(
        `DateTime must be in a recognized RFC2822 or ISO 8601 format ${String(value)}.`
      )
    }

    return moment.utc(value).toISOString()
  },
  parseLiteral(ast) {
    if (ast.kind !== Kind.STRING) {
      throw new TypeError(
        `DateTime cannot represent non string type ${String(ast.value != null ? ast.value : null)}`
      )
    }

    return moment.utc(ast.value).toISOString()
  },
})
```
Quelle: [graphql-type-datetime GitHub](https://github.com/waitandseeagency/graphql-type-datetime/blob/master/src/index.js)

## Nullability:
Jedes Objekt / Jeder Typ einer GraphQL-Schnittstelle kann nullbar oder nicht nullbar sein. Wird ein Typ mit einem Ausrufezeichen ergänzt, so ist dieser immer vorhanden und kann nicht null sein. Spezialfälle finden sich bei Arrays. Diese können wie folgt gekennzeichnet werden:

* [Typ] : Sowohl das Array, als auch dessen Inhalt kann null sein.
* [Typ]! : Das Array muss vorhanden sein, dessen Inhalt kann jedoch null sein.
* [Typ!] : Das Array kann null sein, dessen Inhalt muss jedoch vorhanden sein. (Der am häufigsten auftretende Fall)
* [Typ!]! : Sowohl das Array, als auch dessen Inhalt müssen vorhanden sein.

## Object Type
### Beschreibung:
Object-Types sind Repräsentationen der Entitäten einer Schnittstelle / eines Systems. Diese besitzen einen Namen und verschiedene Attribute, welchen jeweils ein Typ zugeordnet wird. So können Object-Types, abgesehen von [Input-Types](##input-type), aus allen Typen zusammengesetzt werden um deren Zusammengehörigkeiten zu definieren.

### Typdefinition:
Der Aufbau eines Object-Types im Schema ähnelt dem eines JSON-Objektes, nur dass dem Objektnamen das Schlagwort "type" vorausgestellt ist und den Keys keine direkten Ausprägungen, sondern lediglich Typen zugeordnet werden.

```javascript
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
```

Quelle: [Einführung in GraphQL - JAXEnter](https://jaxenter.de/einfuehrung-in-graphql-71048)
### Resolver:
Für jeden Object-Type kann ein eigenes Resolver-Objekt implementiert werden. Dies ist jedoch nur notwendig, wenn die Objektstruktur der Rückgabe einer Query / Mutation von der des korrespondierenden Typen (aus dem Schema) variiert. Beinhaltet die Rückgabe einer Query / Mutation für den Typen "Customer" (siehe oberes Beispiel) als ratings lediglich ein Array von Referenzen zu den eigentlichen Objekten, so wird für dieses Attribut ein eigener Resolver benötigt, welcher die Referenzen auflöst und die vollständigen Objekte ergänzt. Hierzu kann er über das parent Objekt auf die Ausgabe der zuvor durchlaufenen Query zugreifen. Diese Auflösung könnte auch in dem jeweiligen Query- / Mutation-Resolver vorgenommen werden, jedoch werden Resolver für Object-Types immer aufgerufen wenn dieser Typ angefragt wird, sodass eine automatische Wiederverwendung gegeben ist und Redundanzen im Code vermieden werden. Auch diese Resolver erhalten die Parameter: parent, args, context und info.

```javascript
/** Datenstruktur des Customers in der Datenbank
 * {
 *   id: "sjhd23oah",
 *   name: "peter lustig",
 *   ratingIds: ["asklhd234", "asodao123", "ioho23hii"],
 * }
*/

Query: {
  getCustomers: async (parent, args, context, info) => {
    const customers = await customerDB.getCustomers()
    return customers
  },
},
Customer: {
  ratings: async (parent, args, context, info) => {
    const { ratingIds } = parent
    const ratings = await ratingDB.getRatingsByIdArray(ratingIds)
    return ratings
  }
}
```

## Input Type
### Beschreibung:
Input-Types sind ähnlich den Object-Types, nur dass diese als Übergabeparameter genutzt werden um die Parameterliste zu reduzieren. Im Gegensatz zu Object-Types können hier jedoch keine erweiterten Strukturen wie [Interfaces oder Union-Types](##interfaces-&-union-type) genutzt werden.

### Typdefinition:
Vor dem Typ-Namen wird hierbei das Schlagwort "input" genutzt.

```javascript
""" Ohne input type """
type Mutation {
  rateProduct(productId: ID!, customerId: ID!, score: Int!, comment: String!) : Rating!
}

""" Mit input type """
type Mutation {
  rateProduct(productId: ID!, ratingInput: RatingCreateInput!) : Rating!
}

input RatingCreateInput {
  customerId: ID!
  score: Int!
  comment: String!
}
```

### Resolver:
Da Input-Types Eingaben des Nutzers repräsentieren, wird für sie kein Resolver benötigt.

## Enum Type
### Beschreibung:
Ähnlich anderen Sprachen findet sich auch bei GraphQL / SDL ein Enum-Type, welcher eine Auswahl fest definierter Ausprägungen darstellt.

### Typdefinition:
Die Ausprägungen werden per Konvention groß geschrieben.

```javascript
enum Day {
  MONDAY
  TUESDAY
  WEDNESDAY
  THURSDAY
  FRIDAY
  SATURDAY
  SUNDAY
}
```
### Resolver:
Der Resolver eines Enum-Types überführt die Ausprägungen in den jeweils zugehörigen Wert (meist String oder Int), welcher für Datenrepräsentationen im Backend / Datenbanken genutzt wird. So kann die Eingabe eines Clients in den entsprechenden String, bzw. der String bei einer Ausgabe in die entsprechende Ausprägung überführt werden.

```javascript
Day: {
  MONDAY: "monday",
  TUESDAY: "tuesday",
  WEDNESDAY: "wednesday",
  THURSDAY: "thursday",
  FRIDAY: "friday",
  SATURDAY: "saturday",
  SUNDAY: "sunday"
}
```

## Interface & Union Type
### Beschreibung:
Auch in GraphQL gibt es abstrakte Datentypen, hier Interfaces und Union Types. Interfaces repräsentieren eine Oberkategorie mit Eigenschaften, welche andere Typen implementieren können. Diese Datenstruktur wird gewählt, wenn verschiedene Typen geteilte Eigenschaften besitzen und eine logische Verwandtschaft ersichtlich ist. Auch Union-Types stellen eine Zusammenführung verschiedener Typen dar, jedoch finden sich hier keine geteilten Eigenschaften. Union-Types werden genutzt, wenn Typen unterschiedlicher Arten für bestimmte Zwecke zu einer Kategorie zusammengeführt werden müssen (siehe Typdefinition).

### Typdefinition:
Sub-Typen eines Interfaces müssen die geteilten Attribute jeweils redundant noch einmal selber definieren, können jedoch noch eigene Attribute ergänzen.

```javascript
""" Interfaces """
interface User {
  id: ID!
  name: String!
}

type Producer implements User{
  id: ID!
  name: String!
  products: [Product]!
}

type Consumer implements User{
  id: ID!
  name: String!
  transfer_accounts: [TransferAccount]!
}

""" Union-Types """
TransferAccount = Paypal | Bank

type Paypal {
  email: String!
}

type Bank {
  account_number: String!
  bank_code: String!
  bank_name: String!
}
```

### Resolver:
Damit der Server bei einer Ausgabe von Daten zwischen den unterschiedlichen Sub-Typen bzw. Teil-Objekten unterscheiden kann, muss hier für das jeweilige Interface oder den Union-Type ein Resolver geschrieben werden, welche das Objekt erhält und die Unterscheidung vornimmt. Dieser ist für die beiden erweiterten Typen identisch aufgebaut und muss als Rückgabewert den Namen des identifizierten Sub-Typen bieten. Häufige Anhaltspunkte zur Ermittlung des Sub-Typen sind das Vorhandensein bestimmter Attribute (gerade bei Union-Types) oder eine bestimmte Ausprägung eines Attributs (z.B. type als Enum).

```javascript
TransferAccount: {
  __resolveType: (object) => {
    if (object.email) return "Paypal"
    if (object.account_number) return "Bank"
    throw new Error("Could not identify account.")
  }
}
```

# GraphQL Query Language (GQL)
Quelle: [GraphQL-Spezifikation GQL (Juni 2018)](https://graphql.github.io/graphql-spec/June2018/#sec-Language)

# Frameworks
Ausführliche Auflistung verschiedener Frameworks und Bibliotheken [hier](https://github.com/chentsulin/awesome-graphql#spec)

## Schema-Stitching mit graphql-tools:
Für Mikroservices kann das Prinzip des Schema-Stitchings hilfreich sein (mithilfe von [graphql-tools](https://www.apollographql.com/docs/apollo-server/api/graphql-tools/)). Hierbei greift ein Gateway beim Startup auf die Schnittstellen aller zugehörigen Services zu und vereint diese. (genauere Beschreibung siehe [hier](https://itnext.io/graphql-in-a-microservices-architecture-d17922b886eb) oder [hier](https://medium.com/@brammus/how-to-setup-simple-typescript-graphql-microservices-using-an-api-gateway-5587f3de0232))

## Apollo Federation:
Eine Alternative zum Schema-Stitching findet sich in [Apollo Federation](https://www.apollographql.com/docs/apollo-server/federation/introduction/), welches auf Architekturen mit unterschiedlichen Services ausgelegt ist. Federation basiert auf 4 Grundprinzipien (siehe [hier](https://sdtimes.com/micro/apollo-federation-brings-graphql-to-microservices/)):
  * **Building a graph should be declarative**. Composing graphs declaratively in a schema replaces the need to stitch code imperatively.
  * **Code should be separated by concern, not by types.** The definition of these types should be distributed across 
teams and codebases, rather than centralized.
  * **The graph should be simple for clients to consume.** Federated services offers a product-focused graph that accurately reflects how it’s being consumed on the client.
  * **It’s just GraphQL, using only spec-compliant features of the language.** Any language can implement federation.

Federation ist aufgeteilt in zwei eigenständige Apollo Server add-ons.
  1. [@apollo/federation](https://www.apollographql.com/docs/apollo-server/api/apollo-federation/): Ergänzt die SDL um Primitive, welche für Kompositionen von GraphQL-Schemas genutzt werden können (Typen eines anderen Services können referenziert und ergänzt werden).
  2. [@apollo/gateway](https://www.apollographql.com/docs/apollo-server/api/apollo-gateway/): Für die Erstellung eines Gateways, welches die Typ-Kompositionen konstruiert und deren Queries bei der Ausführung an den zugehörigen Service weiter leitet.

# Interessante Features

* GraphiQL
* GraphCMS (Backend mit Interface (vgl. Wordpress))
* Graphcool (Backend ohne Interface)

# Fragen

* GraphQL Server auch als API-Gateway?
* (Geringe) Nutzlast bei der Übertragung von Medien (Produktbilder) bei der Verwendung von GraphQL?
* Kollaboratives Arbeiten der Erzeuger ermöglichen mithilfe von asynchroner Kommunikation (Websockets)?
* HTTPS verwenden: wo werden die Microservices deployed?