# Jungle market 

## Checkpoint 03

### Integration testing

Added integration tests package to ensure that core functionality and critical path meet acceptance criteria.

Added tests for the following [use cases](./General-use-cases):

- [CL-001](./General-use-cases#cl-001---client-buys-a-product)
- [CL-002](./General-use-cases#cl-002---client-buys-multiple-products)
- [CL-003](./General-use-cases#cl-003---client-leaves-with-no-products)
- [BO-001](./General-use-cases#bo-001-operator-checks-store-clients)

### Fix: shopping carts adding null products

Because of a programming error when the user were identified a null product was being added to their shopping cart.

### Fix: customer drops off a product

As a result of the aforementioned testing, we encountered that customers drop off events were not been handled correctly. We observed that products were not being removed from carts upon the triggering of the corresponding event.

### Use cases diagram

![checkpoint 03 uses cases diagram](./checkpoint-03-change-diagram.svg "Diagram")
