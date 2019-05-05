##  Intro
E-Commerce wird als Electronic Commerce bezeichnet, was übersetzt nichts anderes als elektronischer Handel heisst. Der elektronische Handel findet im Internet `(www)` statt, wobei hier nicht zwischen dem klassischen oder mobilen Internet differenziert wird.\
E-Commerce ist der elektronische Handel, der vom Rechner, Smartphone oder Tablet getätigt wird und darüber hinaus nicht nur den `Verkaufsprozess `als solches meint, sondern eben auch die Dinge, die dazu gehören – wie `Service`, `Zahlungsprozess`, etc.
Grundsätzlich differenziert man im E-Commerce zwischen dem `B2C (Business-to-Customer)` und `B2B Business (Business-to-Business)`, da teilweise unterschiedliche Anforderungen an die unterschiedlichen Zielgruppen bestehen.

## Ziele
* Neue Regionale Kunden zu erreichen.
* Die Kosten für die Kundenbetreuung zu senken. (Einige Komponenten der digitalen Erfahrung - wie `Entdeckung`, `Bewertung `und `Unterstützung `- können kostengünstiger sein und bessere Ergebnisse liefern als herkömmliche Bereitstellungsmechanismen.)
* Ein differenziertes `Customer Experience` zu schaffen, um `Marktanteile` zu gewinnen.

### User Experience Hierarchy of Needs
![1986880_orig](https://user-images.githubusercontent.com/15965492/56204854-ae518280-6048-11e9-9bce-5bf9e9ac005c.png)


### User shopping behavior diagram
<img width="412" alt="3" src="https://user-images.githubusercontent.com/15965492/56204886-bdd0cb80-6048-11e9-82c5-e0768af49330.PNG">


## Die wichtigsten Teile von UX für den E-Commerce
* The `First Impression`
* Collections of Filterable Items with Product Selection Tools
* Having a `System` in Place to Bring `Users` Back
(E-Mail-Marketing-Software / Neue Angebote / Verkauf mit Countdown-Timer / Kostenloser Versand für eine bestimmte Menge an gekauften Produkten)
* Showing `Credibility` and `Customer Satisfaction` (Bewertungen und Überprüfungen)
* Offering `Quick Customer Service Tabs` 
* Fast`Singin/login Process`
* A Pleasant `User Experience` _after_ Purchasing Has Been Made
* Clear, Beautiful `Images` with _Quick Loading_

# Zahlungsdienstleistungen
## Welches Payment Gateway sollten wir nutzen?

![stripe-vs-paypal](https://user-images.githubusercontent.com/15965492/57197413-57640c80-6f67-11e9-92a3-da56a9c50cc4.png)

Sowohl Stripe (gegründet 2011) als auch PayPal (gegründet 1998) sind Payment Gateways und fungieren als Vermittler zwischen Händlern und den entsprechenden Kreditkartennetzwerken bzw. Finanzinstituten, um Zahlungen zu autorisieren und zu akzeptieren.
** Ein Payment Gateway ist nicht die einzige Lösung für die Annahme von Online-Zahlungen, aber es ist eine der einfacheren Optionen

<img width="553" alt="aaa" src="https://user-images.githubusercontent.com/15965492/56957920-fbede500-6b48-11e9-9c27-8c746b20955b.PNG">

## Transaktionskosten und Gebühren

**Paypal Mikro-Payment Gebühren** 🏆 🥇 
* $1.00: 5% von 1$ = 5¢ und 5¢ + 5¢ = **10¢**
* $5.00: 5% von 5$ = 25¢ und 25¢ +5¢ = **30¢**

**Stripe Mikro-Payment Gebühren**
* $1.00: 2.9% von $1 = 2.9¢ und 2.9¢ + 30¢ = **32.9¢**
* $5.00: 2.9% von $5 = 14.5¢ und 14.5¢ +30¢ = **44.5¢**

- **Standardgebühren**
* `PayPal`’s aktuelle Gebühr  beträgt 2.9% + .30 pro Transaktion.
* `Stripe`’s Gebührenordnung sieht ebenfalls 2,9% + .30 vor.

* **PayPal** berechnet 4,4% für Transaktionen, bei denen die Gelder von außerhalb der USA stammen

![paypal-gebuhren](https://user-images.githubusercontent.com/15965492/57197594-a317b580-6f69-11e9-8e85-0e5bcdca8d3b.png)

* **Stripe** ist bei den Gebühren etwas entgegenkommender und erhebt zusätzlich zu seiner festen Gebühr von ,30 nur insgesamt 3,9%.

![stripe-gebuhren](https://user-images.githubusercontent.com/15965492/57197604-b4f95880-6f69-11e9-92d4-ed3c9cbc1b25.png)

**=> Gewinner: `Stripe`** 🏆 🥇 

##Chargeback- und Mahngebühren

Eine Rückbuchung von **PayPal** und die damit verbundenen Gebühren umfasst Fälle von nicht autorisierten Transaktionen, nicht erhaltenen Produkten und Produkten, die deutlich von der Beschreibung abweichen. 
Wenn der Kunde eine Rückbuchung einleitet, wird der Betrag zurückerstattet, und das Kreditkartennetzwerk verlangt vom Händler eine Gebühr von bis zu 20.00$. 
 
**Stripe** hingegen verfolgt einen geradlinigeren Ansatz und kategorisiert Rückzahlungen einfach als Rückbuchungen in ihrer Dokumentation. 
Rückzahlungen über Stripe sind mit einer kleineren, rückerstattbaren Gebühr von 15.00$ verbunden, die bei Auszahlung fällig wird. Zusätzlich gibt Stripe Händlern die Möglichkeit, Kreditkartenbetrug mit ihrem neuen und erstaunlichen Stripe Radar Feature zu verhindern.

**=> Gewinner: `Stripe`** 🏆 🥇 

## Integration

# Paypal : 

 ![vsf-payment-paypal](https://user-images.githubusercontent.com/15965492/56946766-5e37ed00-6b2b-11e9-88a7-1bf71bbf5c41.jpg)

### Vue JS Storefront PayPal Payment Extension :  https://github.com/develodesign/vsf-payment-paypal

## Installation:

By hand (preferer):
```shell
$ git clone git@github.com:develodesign/vsf-payment-paypal.git ./vue-storefront/src/modules/paypal
```

Add the following also to your `config/local.json` need set `paypal.env` to `sandbox` or `production`.
```json
"paypal": {
  "env": "sandbox",
  "endpoint": {
    "create": "http://localhost:8080/api/ext/payment-paypal/create",
    "execute": "http://localhost:8080/api/ext/payment-paypal/execute"
  }
}
```

## Registration the Paypal module

Open in you editor `./src/modules/index.ts`

```js
...
import { Paypal } from './paypal'

export const registerModules: VueStorefrontModule[] = [
  ...,
  Paypal
]
```

## PayPal payment API extension

Install additional extension for `vue-storefront-api`:
```shell
$ cp -f ./API/paypal ../vue-storefront-api/src/api/extensions/
```

Go to api config  `./vue-storefront-api/config/local.json` and register the Paypal Api extension:
```
"registeredExtensions": [
    ...
    "paypal"
]
```

And add the `paypal` settings to `extensions` key:
```
  "extensions": {
    "mailchimp": {
      ...
    },
    "paypal": {
      "api": "https://api.sandbox.paypal.com",
      "client": "",
      "secret": ""
    }
  }
```

## Paypal payment Checkout Review
Under your theme `components/core/blocks/Checkout/OrderReview.vue` add the following import to your script

```js
import PaypalButton from 'src/modules/paypal/components/Button'

export default {
  components: {
    ...
    PaypalButton
  },
  ...
  data () {
    return {
      payment: this.$store.state.checkout.paymentDetails
    }
  },
```

And to you template add the paypal button before `button-full`:

```html
<paypal-button v-if="payment.paymentMethod === 'vsfpaypal'"/>
<button-full
  v-else
  @click.native="placeOrder"
  data-testid="orderReviewSubmit"
  class="place-order-btn"
  :disabled="$v.orderReview.$invalid"
>
  {{ $t('Place the order') }}
</button-full>
```

## Magento2 integration

This API extension execute payment to PayPal gateway.
It use `develodesign/m2-paypal-payment` [The custom Paypal payment method for Magento2](https://github.com/develodesign/m2-paypal-payment) composer module so you have to install it in your Magento instance.

## Customization

Also we can use `paypal.style` option for more customizable PayPal button view. For more info [PayPal](https://developer.paypal.com/demo/checkout/#/pattern/checkout).

```json
"paypal": {
  ...
  "style": {
    "size": "small",
    "color": "gold",
    "shape": "pill"
  }
}
```

* Paypal payment module for Vue Storefront :  https://vuejsexamples.com/paypal-payment-module-for-vue-storefront/
* Smart Payment Buttons Overview (Documentation): https://developer.paypal.com/docs/checkout/#


# Stripe :
## Vue JS  : https://github.com/fromAtoB/vue-stripe-elements

# Vue Stripe Elements

A Vue 2 component collection for [stripe elements](https://stripe.com/docs/elements).

## Usage example

Install package:

```
$ npm i vue-stripe-elements-plus --save
```

Add Stripe.js library to **index.html**:

```
<script src="https://js.stripe.com/v3/"></script>
```

Build a Vue component using the Card element:

```html
<template>
  <div id='app'>
    <h1>Please give us your payment details:</h1>
    <card class='stripe-card'
      :class='{ complete }'
      stripe='pk_test_XXXXXXXXXXXXXXXXXXXXXXXX'
      :options='stripeOptions'
      @change='complete = $event.complete'
    />
    <button class='pay-with-stripe' @click='pay' :disabled='!complete'>Pay with credit card</button>
  </div>
</template>

<script>
import { stripeKey, stripeOptions } from './stripeConfig.json'
import { Card, createToken } from 'vue-stripe-elements-plus'

export default {
  data () {
    return {
      complete: false,
      stripeOptions: {
        // see https://stripe.com/docs/stripe.js#element-options for details
      }
    }
  },

  components: { Card },

  methods: {
    pay () {
      // createToken returns a Promise which resolves in a result object with
      // either a token or an error key.
      // See https://stripe.com/docs/api#tokens for the token object.
      // See https://stripe.com/docs/api#errors for the error object.
      // More general https://stripe.com/docs/stripe.js#stripe-create-token.
      createToken().then(data => console.log(data.token))
    }
  }
}
</script>

<style>
.stripe-card {
  width: 300px;
  border: 1px solid grey;
}
.stripe-card.complete {
  border-color: green;
}
</style>
```

### React JS : https://github.com/stripe/react-stripe-elements
### Doc : https://stripe.com/docs/payments/checkout
### Stripe : https://github.com/seanrobenalt/stripe-microservice



### Adyen  : 
* Vue JS : https://github.com/sdurighello/team5-adyen-vue
* Doc : https://docs.adyen.com/developers


## Fragen
Welche Elemente der Kaufreise werden digital ermöglicht? \
Wie und welche können wir Payment Gateway in die Website integrieren? \
Was ist besser für eine E-Commerce-Website: Cloud Hosting oder Web-hosting?