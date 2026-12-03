## About Shop application
> Using this small program to explain about the OOP.

> To run the program, please read the follow:
#### Requirements
* Java 1.17

#### Features
1. Show cash
2. Add product
3. Add stock
4. Set product as expired
5. Show inventory
6. Sale products
7. Show sales

#### Class and behavior requirements

**Product class**
- `id`: unique product identifier, starting at 1.
- `name`: product name.
- `publicPrice`: the customer price, set to twice the wholesale price.
- `wholesalerPrice`: the price paid to purchase the product for resale.
- `available`: whether the product can be sold; it is available when it has stock.
- `stock`: number of units in stock.
- `totalProducts`: static class variable tracking the total number of products created.
- The constructor receives the product name, wholesale price, and stock. It calculates the public price and availability, assigns the next identifier, and updates the total product count.
- `expire()` reduces the public price by 40% because the product is approaching its expiration date.
- Override `toString()` to display product details in the inventory.

**Sale class**
- `client`: customer name.
- `products`: array of products sold, with a maximum of 10 products.
- `amount`: total purchase amount.

**Shop class**
- `cash`: total money in the register after sales; starts at 100.00.
- `inventory`: array of products, with a maximum capacity of 10.
- `sales`: array of sales, with a maximum capacity of 10.
- `main()` loads the initial inventory and displays the main menu, then processes the selected option.

Initial inventory:

| Product | Stock | Wholesale price |
| --- | ---: | ---: |
| Apple | 10 | 10.00 |
| Pear | 20 | 20.00 |
| Hamburger | 30 | 30.00 |
| Strawberry | 20 | 5.00 |

Menu operations:

1. **Show cash:** print the shop's current cash balance.
2. **Add product:** add a product if the inventory is not full.
3. **Add stock:** find a product by name and increase its stock.
4. **Mark as approaching expiration:** update a product's public price.
5. **Show inventory:** list all products, including unavailable products.
6. **Sell products:** ask for the customer's name, then accept product names until `0` is entered. For each item, list available products at their public prices, ask for the product ID, and default to one unit. Confirm that the product exists and has enough stock, then add it to the cart and update stock, availability, and cash. At the end, show the total including 4% VAT.
7. **Show sales:** display the details of all sales, with customer names in uppercase.
8. **Exit:** end the program.

Unit tests should verify:

1. Showing the current cash balance.
2. Adding a product, with a case-insensitive name check.
3. Adding stock.
4. Marking a product as approaching expiration.
5. Showing inventory.
6. Completing a sale.
7. Showing sales.
8. Exiting the program.
9. Calculating the total sale amount.
10. Correct cash and sale amount calculations using the `Amount` class.


#### Installation
```
git clone https://github.com/Stucom-Pelai/MP0485_RA4_POO_Shop
```

#### Run 
```
run file main.Shop.java
```

#### Class Diagram
```mermaid
classDiagram
    direction LR
    class Shop{
      -Amount cash
      -ArrayList~Product~ inventory  
      -ArrayList~Sale~ sales 
      +main() void
      +loadInventory() void
      +showCash() void
      +addProduct() void
      +addStock() void
      +setExpired() void
      +showInventory() void
      +sale() void
      +showSales() void
      +addProduct(Product product) void
      +isInventoryFull() boolean
      +findProduct(String name) Product
    }

    class Product{
      -int id
      -String name
      -Amount publicPrice
      -Amount wholesalerPrice
      -boolean available
      -int stock
      -int totalProducts$
      +expire() void
    }

    class Sale{
      -String client
      -ArrayList~Product~ products  
      -Amount amount
    }

    class Amount{
      -double value
      -String currency
    }

    %% Relaciones
    Shop *-- "0..10" Product : inventory
    Shop o-- "0..10" Sale : sales
    Shop *-- "1" Amount : cash

    Sale *-- "1..10" Product : products
    Sale *-- "1" Amount : total

    Product --> "1" Amount : publicPrice
    Product --> "1" Amount : wholesalerPrice
```

