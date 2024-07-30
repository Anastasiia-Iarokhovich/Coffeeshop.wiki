## Diagramm
<img width="406" alt="coffeeshop-entities-diagram" src="https://github.com/user-attachments/assets/454bd734-f527-4e5b-b809-cd203c082c23">

## Description
* User and Cart: One user can have one cart.
* User and Order: One user can have multiple orders.
* Cart and CartItem: One cart can contain multiple items.
* CartItem and Coffee: One cart item corresponds to one type of coffee.
* Order and OrderItem: One order can include multiple items.
* OrderItem and Coffee: One order item corresponds to one type of coffee.
* Order and Transaction: One order can have multiple transactions, for example, for retrying payments.
