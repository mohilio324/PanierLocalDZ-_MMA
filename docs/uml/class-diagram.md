classDiagram
  class User {
    +UUID id
    +String email
    +String role
  }
  class ProducerProfile {
    +UUID id
    +String farm_name
    +String wilaya
  }
  class Product {
    +UUID id
    +String name
    +String unit_type
    +Decimal base_price
    +Decimal stock_qty
    +DateTime harvested_at
    +is_anti_gaspi() bool
    +effective_price() Decimal
  }
  class Order {
    +UUID id
    +Decimal total_amount
    +DateTime created_at
  }
  class SubOrder {
    +UUID id
    +String status
    +Decimal subtotal
    +transition_to(next_status)
  }
  class OrderItem {
    +UUID id
    +Decimal quantity
    +Decimal unit_price_applied
  }
  class SeasonRule {
    +String crop_key
    +int start_month
    +int end_month
  }

  User "1" --> "0..1" ProducerProfile
  ProducerProfile "1" --> "*" Product
  User "1" --> "*" Order
  Order "1" --> "1..*" SubOrder
  SubOrder "1" --> "1..*" OrderItem
  Product "1" --> "*" OrderItem
  Product "*" --> "0..1" SeasonRule
