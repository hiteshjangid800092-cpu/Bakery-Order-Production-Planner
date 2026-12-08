# P168: Bakery Order & Production Planner

A console-based C++ program that turns customer orders into oven batches and ingredient quantities.

**Domain:** Food Ordering | **Course:** Object Oriented Programming Lab

## Features
- Add and list customer orders (up to 50)
- Plan production for one product
- Print a full production sheet with batches, flour, sugar and butter
- Validate menu choices, product numbers and quantities

## Compile and run
```bash
g++ -std=c++11 P168_BakeryPlanner.cpp -o bakery
./bakery          # Windows: bakery.exe
```

## Menu
| Option | Action |
|---|---|
| 1 | Add order (customer name, product, quantity 1-1000) |
| 2 | List orders |
| 3 | Plan one product |
| 4 | Production sheet |
| 0 | Exit |

## Design
| Item | Purpose |
|---|---|
| `Product` (struct) | Name, units per tray, grams of ingredients per unit |
| `Order` (class) | Customer, product and quantity |
| `BakeryPlanner` (class) | Stores orders and prepares plans |

## OOP concepts used
- **Structures:** `Product`
- **Classes and objects:** `Order`, `BakeryPlanner`
- **Array of objects:** `orders[MAX_ORDERS]`
- **Function overloading:** two versions of `plan()`
- **Constant and static members:** `OVEN_TRAYS`, `MAX_ORDERS`
- **Formatted I/O:** `<iomanip>`

## Calculation
- Units per batch = units per tray × 4 trays
- Batches = units ÷ units per batch, rounded up
- Ingredient (kg) = units × grams per unit ÷ 1000

## Sample output
Orders: 30 bread loaves, 18 muffins, 10 bread loaves.

```
=== PRODUCTION SHEET (oven: 4 trays) ===
Product           Units  Batches  Flour(kg)  Sugar(kg)  Butter(kg)
------------------------------------------------------------------
Bread Loaf           40        2      12.00       0.80        0.60
Muffin               18        1       0.90       0.54        0.36
------------------------------------------------------------------
TOTAL                          3      12.90       1.34        0.96
```

## Assumptions and limitations
- Each batch holds only one product.
- Ingredients are calculated for units ordered, not full batches.
- Recipe values are samples.
- Orders are not saved after the program exits.
# Bakery-Order-Production-Planner
