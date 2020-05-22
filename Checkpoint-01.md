# Jungle market 

## Checkpoint 01

This sprint is focused to emulate the critical path of customers.
Events added:

### Enter the store

We added a button to emulate a customer entering a given branch sending the corresponding event to the message queue. To provide visual feedback, the customer state is shown in the emulator ui.

### Client identification

We added a form to identify a given customer inside the branch. This form has a single field, customer id. When this form is submitted the customer is identified and the corresponding event is sent to the message queue.

### Add products to the shopping cart

We added a form with the product id to emulate when a customer picks it up. When it is submitted the corresponding event is sent to the message queue.

### Exit the store

We added a button to trigger the corresponding event closing the customer's shopping cart and removing them from the branch state.

### Use cases diagram

![checkpoint 01 uses cases diagram](./checkpoint-01-change-diagram.svg "Diagram")
