classDiagram
    direction TB

    class Customer {
        +int customerId
        +String name
        +List~Transaction~ purchaseHistory
        +verifyUser() bool
        +getPurchaseHistory() List~Transaction~
    }

    class Item {
        +int itemId
        +String name
        +float price
        +String category
        +float popularityRating
        +getDetails() String
    }

    class Menu {
        +int menuId
        +List~Item~ items
        +addItem(item: Item) void
        +removeItem(itemId: int) void
        +filterByCategory(category: String) List~Item~
        +getAllItems() List~Item~
    }

    class Transaction {
        +int transactionId
        +List~Item~ selectedItems
        +Date transactionDate
        +computeTotal() float
        +addItem(item: Item) void
        +removeItem(itemId: int) void
        +getItemCount() int
    }

    %% Relationships
    Customer "1" --> "0..*" Transaction : has purchase history
    Menu "1" *-- "1..*" Item : holds collection of
    Transaction "1" --> "1..*" Item : groups selected
    Customer "1" --> "1" Transaction : initiates