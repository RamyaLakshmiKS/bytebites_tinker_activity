classDiagram
    class Customer {
      +UUID id
      +string name
      +string email
      +List~Order~ purchaseHistory
      +decimal totalSpent
      +bool verified
      +addOrder(order: Order): void
      +getTotalSpent(): decimal
      +hasValidHistory(minOrders: int = 1): bool
    }

    class FoodItem {
      +UUID id
      +string name
      +decimal price
      +string category
      +float popularityRating
      +datetime lastUpdated
      +matchesCategory(cat: string): bool
      +updatePrice(newPrice: decimal): void
      +adjustPopularity(delta: float): void
    }

    class Menu {
      +List~FoodItem~ items
      +datetime lastUpdated
      +addItem(item: FoodItem): void
      +removeItem(itemId: UUID): bool
      +findByName(name: string): FoodItem
      +filterByCategory(cat: string): List~FoodItem~
      +sortByPopularity(desc: bool = true): List~FoodItem~
      +refreshIndex(): void
    }

    class Order {
      +UUID id
      +Customer customer
      +Map~FoodItem,int~ items
      +datetime createdAt
      +OrderStatus status
      +addItem(item: FoodItem, qty: int = 1): void
      +removeItem(itemId: UUID, qty: int = 1): bool
      +calculateSubtotal(): decimal
      +calculateTotal(taxRate: decimal = 0.0, discounts: decimal = 0.0): decimal
      +summary(): string
    }

    %% Relationships & multiplicities
    Menu "1" o-- "*" FoodItem : contains
    Customer "1" -- "*" Order : places
    Order "*" -- "1" FoodItem : includes
    Order --> Customer : placedBy