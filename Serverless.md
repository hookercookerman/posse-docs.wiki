## Good Projects

* https://github.com/sbstjn/cra-serverless
* https://github.com/cdk-patterns/serverless

```nodejs
import * events = require('@cazoo/events');
 
export const someHandler = async (ev, context) => {
    // The payload is returned as type "any" as we've had to
    // JSON.parse it - publishers shouldn't be raising invalid
    // events but if you want to strongly type it you should use
    // a type guard ('as' doesn't give you any runtime guarantees)
    const { name, payload } = await events.parse(ev)
    if (!someTypeGuard(payload)) {
        throw new Error('Unexpected event payload! Panic!')
    }
 
    /* Implement your Lambda logic here */
 
    // Raise a new event on the shared CloudWatch event bus.
    // Ensure that the payload matches the schemas in the event catalog.
    const event = {
        name: "orderPlaced",
        payload: { foo: 'bar' }
    }
    await events.put(context, eventName, payload)
}
```