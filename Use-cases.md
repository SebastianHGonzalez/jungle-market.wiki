# Jungle market

## Use cases

### 001 - Client buys a product

| Client | System |
|---|---|
| Enters the store  |   |
|   | An anonymous client is registered as present in the store |
|   | A shopping cart is created for this client |
| Picks up a product |   |
|   | The product is added to the client's shopping cart |
| Leaves the store |   |
|   | The client's shopping cart is closed |
|   | The client is removed from the store |

### 002 - Client buys multiple products

| Client | System |
|---|---|
| Enters the store  |   |
|   | An anonymous client is registered as present |
|   | A shopping cart is created for this client |
| Picks up a product |   |
|   | The product is added to the client's shopping cart |
| Picks up another product |   |
|   | The product is added to the client's shopping cart |
| Picks up another product |   |
|   | The product is added to the client's shopping cart |
| Leaves the store |   |
|   | The client's shopping cart is closed |
|   | The client is removed from the store |

### 003 - Client leaves with no products

| Client | System |
|---|---|
| Enters the store  |   |
|   | An anonymous client is registered as present |
|   | A shopping cart is created for this client |
| Picks up a product |   |
|   | The product is added to the client's shopping cart |
| Leaves the product |   |
|   | The product is removed from the client's shopping cart |
| Leaves the store |   |
|   | The client's shopping cart is canceled |
|   | The client is removed from the store |
