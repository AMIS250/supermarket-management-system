# Advanced Supermarket Management System
### OOP Java – Assignment One (Tuesday Group)

---

## Project Structure

```
supermarket/
└── src/
    ├── Product.java              ← Abstract base class (Part A #1)
    ├── Sellable.java             ← Interface (Part A #2)
    ├── InventoryManager.java     ← Extends Product + implements Sellable (Part A #3)
    ├── ProductSubclasses.java    ← 6 subclasses in one file (Part B)
    │       FoodProduct
    │       BeverageProduct
    │       ElectronicProduct
    │       ClothingProduct
    │       CleaningProduct
    │       PersonalCareProduct
    ├── Customer.java             ← Part C #1
    ├── Order.java                ← Part C #2
    ├── InputValidator.java       ← Part C #3
    ├── ProductFactory.java       ← Part C #4
    └── SupermarketSystem.java    ← Main class (Part C #5)
```

---

## How to Compile & Run

### 1. Open a terminal in the `supermarket/` folder

```bash
# Create output directory
mkdir -p out

# Compile all source files
javac -d out -sourcepath src \
  src/Product.java \
  src/Sellable.java \
  src/Customer.java \
  src/Order.java \
  src/InventoryManager.java \
  src/ProductSubclasses.java \
  src/InputValidator.java \
  src/ProductFactory.java \
  src/SupermarketSystem.java

# Run the application
java -cp out SupermarketSystem
```

### 2. Or compile everything at once (simpler)

```bash
mkdir -p out
javac -d out src/*.java
java -cp out SupermarketSystem
```

---

## Sample Interaction

```
════════════════════════════════════════════════════════════
      ADVANCED SUPERMARKET MANAGEMENT SYSTEM
             Rwanda | Group Assignment
════════════════════════════════════════════════════════════

── STEP 1 OF 3 – PRODUCT DETAILS ──────────────────────────
  Product ID (4-10 alphanumeric chars): ELEC01
  Product Name: Samsung TV 43-inch
  Categories: Food | Beverage | Electronic | Clothing | Cleaning | PersonalCare
  Category: Electronic
  Price (RWF): 450000
  Stock Quantity: 20
  Supplier Name: Samsung Rwanda
  Storage Location: Warehouse B - Shelf 3
  [Category-specific attribute]
  Warranty Period (months): 24

✔ Product created successfully!
=== Inventory Report ===
  ID            : ELEC01
  Name          : Samsung TV 43-inch
  ...

── STEP 2 OF 3 – CUSTOMER DETAILS ─────────────────────────
  Customer ID (format CUST-XXXX): CUST-1001
  Customer Name: Alice Uwase
  Phone Number: 0788123456

── STEP 3 OF 3 – ORDER & SALE ──────────────────────────────
  Available stock: 20 units
  Quantity to purchase: 2
```

---

## Validation Examples (what the system catches)

| Bad Input | Error Message |
|-----------|--------------|
| Empty product ID | `[ERROR] Product ID cannot be empty.` |
| `abc` for price | `[ERROR] Price must be a valid decimal number. Got: "abc"` |
| `-5` for quantity | `[ERROR] Stock Quantity cannot be negative. Got: -5` |
| Duplicate product ID | `[ERROR] Duplicate Product ID: "ELEC01" already exists.` |
| `0788abc` for phone | `[ERROR] Invalid phone number. Must be 10-15 digits.` |
| `XXL` for clothing size | `[ERROR] Invalid size: "XXL". Valid: XS, S, M, L, XL` |
| `GADGET` for category | `[ERROR] Invalid category: "GADGET". Valid options: Food, Beverage...` |
| Order qty > stock | `[ERROR] Requested quantity (25) exceeds available stock (20).` |

---

## OOP Concepts Demonstrated

| Concept | Where |
|---------|-------|
| **Encapsulation** | Private attributes + getters/setters in all classes |
| **Abstraction** | `Product` abstract class with 8 abstract methods |
| **Interface** | `Sellable` interface with 3 methods |
| **Inheritance** | `InventoryManager extends Product`; 6 subclasses extend `InventoryManager` |
| **Polymorphism** | `ProductFactory.createProduct()` returns any subclass as `InventoryManager`; method overriding throughout |
| **Constructor usage** | Default + parameterized constructors in every class |
| **Method overriding** | `toString()`, `calculateDiscount()`, `applyTax()`, `getCategoryDescription()`, etc. |

---

## Subclass-specific Attributes

| Class | Specific Attribute | Example |
|-------|--------------------|---------|
| `FoodProduct` | `expiryDate` (String) | `25-12-2025` |
| `BeverageProduct` | `volumeMl` (double) | `500.0` |
| `ElectronicProduct` | `warrantyMonths` (int) | `24` |
| `ClothingProduct` | `size` (String) | `M` |
| `CleaningProduct` | `chemicalComposition` (String) | `Sodium Hypochlorite` |
| `PersonalCareProduct` | `skinType` (String) | `Oily` |
