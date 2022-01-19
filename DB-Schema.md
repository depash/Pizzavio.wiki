![image](https://github.com/depash/Capstone_project/blob/main/Images/DB.png)

## Users

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | string(255)   | not null, unique      |
| email          | string(255)   | not null, unique      |
| hashedPassword | string.binary | not null              |
| address        | string(255)   | not null              |

## Carts

| Column name | Data Type    | Details               |
|-------------|--------------|-----------------------|
| id          | int          | not null, primary key |
| Total       | int          | not null              |
| userId      | int          | not null, foreign key |

* `userId` references `Users` table

## Pizzas

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| price       | int       | not null              |
| OrderId     | int       | not null, foreign key |
| cartId      | int       | not null, foreign key |

* `cartId` references `Carts` table
* `orderId` references `Saved_orders` table

## Prouducts

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| price       | int       | not null              |
| name        | text      | not null              |
| OrderId     | int       | not null, foreign key |
| cartId      | int       | not null, foreign key |

* `cartId` references `Carts` table
* `orderId` references `Saved_orders` table

## toppings

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | text      | not null              |
| PizzaId     | int       | not null, foreign key |

* `pizzaId` references `Pizzas` table

## Saved_orders

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
|  id         | int       | not null, primary key |
| total       | int       | not null              |

## Progress

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
|  id         | int       | not null, primary key |
| stage       | int       | not null |

