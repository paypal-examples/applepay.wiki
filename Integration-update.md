

Reference: `paymentRequest.applepay` 

Current supported config options following applepay spec

- [requiredShippingContactFields](https://developer.apple.com/documentation/apple_pay_on_the_web/applepaypaymentrequest/2216121-requiredshippingcontactfields)

- [shippingContact](https://developer.apple.com/documentation/apple_pay_on_the_web/applepaypayment/1916097-shippingcontact)


#### Examples

#### Shipping Collection full
```
paypal
    .Buttons({
        style: {
            label: "pay"
        },
        paymentRequest: {
            applepay: {
                requiredShippingContactFields: [
                    "postalAddress", 
                    "name", 
                    "phone", 
                    "email"
                ]
            },
        },
        createOrder(data, actions) {
            return actions.order.create(order);
        },
        onApprove(data, actions) {},
    })
    .render("#btn");
```

#### No Shipping
Alternatively omit `paymentRequest` prop
```
paypal
    .Buttons({
        style: {
            label: "pay"
        },
        paymentRequest: {
            applepay: {
                requiredShippingContactFields: [

                ],
            },
        },
        createOrder(data, actions) {
            return actions.order.create(order);
        },
        onApprove(data, actions) {

        },
        onError(err) {
            logResponse("Error", err)
        },
        onCancel() {
            logResponse("onCancel", {})
        }
    })
    .render("#btn");
```

#### Shipping Contact prefill
```
paypal
    .Buttons({
        style: {
            label: "pay"
        },
        paymentRequest: {
            applepay: {
                requiredShippingContactFields: [
                    "postalAddress", 
                    "name", 
                    "phone", 
                    "email"
                ],
                shippingContact: {
                    locality: "Cupertino",
                    country: "United States",
                    postalCode: "95014-2083",
                    administrativeArea: "CA",
                    emailAddress: "ravipatel@example.com",
                    familyName: "Patel",
                    addressLines: ["1 Infinite Loop"],
                    givenName: "Ravi",
                    countryCode: "US",
                    phoneNumber: "(408) 555-5555",
                },
            },
        },
        createOrder(data, actions) {
            return actions.order.create(order);
        },
        onApprove(data, actions) {},
    })
    .render("#btn");
```

#### DigitalGoods (email)
```
paypal
    .Buttons({
        style: {
            label: "pay"
        },
        paymentRequest: {
            applepay: {
                requiredShippingContactFields: [
                   "email"
                ]
            },
        },
        createOrder(data, actions) {
            return actions.order.create(order);
        },
        onApprove(data, actions) {},
    })
    .render("#btn");
```

