### Use better name

While paradigm of “Service Object” is well-known we however suggest to drop this name as too vague and confusing. 

Let's think about ActionProcessor(s) - the classes which build for ___processing__ the real-world __actions__ like:

* real-world __operations__ - booking an appointment, inventory check, etc.
* __business transactions__ - order shipment, goods delivery, invoice payment, etc.
* __events__ - delivery confirmation from external service, price update, etc.

Such approach helps us to design functionality for each __processor__ and use eloquent naming - we just map each real world __action__ to one __processor__ - that's why we came to `ActionProcessor` name.

### Provide easy overview for each __processor__

1. Provide a list of `required_params` and `allowed_params`. This will also provide additional checks
2. place all steps 