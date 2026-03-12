# ByteBites UML Class Diagrams

## 1. Customer

```
+-----------------------------+
|          Customer           |
+-----------------------------+
| - name: String              |
| - purchaseHistory: List     |
+-----------------------------+
| + getName(): String         |
| + getPurchaseHistory(): List|
| + isVerified(): Boolean     |
+-----------------------------+
```

## 2. Item

```
+-----------------------------+
|            Item             |
+-----------------------------+
| - name: String              |
| - price: Float              |
| - category: String          |
| - popularityRating: Float   |
+-----------------------------+
| + getName(): String         |
| + getPrice(): Float         |
| + getCategory(): String     |
| + getRating(): Float        |
+-----------------------------+
```

## 3. Menu

```
+-----------------------------+
|            Menu             |
+-----------------------------+
| - items: List<Item>         |
+-----------------------------+
| + addItem(item: Item): void          |
| + removeItem(item: Item): void       |
| + filterByCategory(category: String): List<Item> |
| + getAllItems(): List<Item>          |
+-----------------------------+
```

## 4. Payment

```
+-----------------------------+
|          Payment            |
+-----------------------------+
| - selectedItems: List<Item> |
| - customer: Customer        |
+-----------------------------+
| + addItem(item: Item): void    |
| + removeItem(item: Item): void |
| + computeTotal(): Float        |
| + getItems(): List<Item>       |
+-----------------------------+
```

---

## Class Relationships

```
Customer "1" -- "0..*" Payment : places
Payment  "1" *-- "1..*" Item   : contains
Menu     "1" *-- "0..*" Item   : manages
```
