## Diagramm
<img width="650" alt="coffeeshop-entities-diagram" src="https://github.com/user-attachments/assets/6ce2ca51-20ef-4145-99f7-afb663196a50">


## Description of entity diagram
* User and Cart: One user can have one cart.
* User and Order: One user can have multiple orders.
* User and Authentication: One user can have multiple authentication tokens.
* Cart and CartItem: One cart can contain multiple items.
* CartItem and Coffee: One cart item corresponds to one type of coffee.
* Order and OrderItem: One order can include multiple items.
* OrderItem and Coffee: One order item corresponds to one type of coffee.
* Order and Transaction: One order can have multiple transactions, for example, for retrying payments.
