sequenceDiagram
  actor Client
  participant FE as React Frontend
  participant API as FastAPI /orders
  participant SVC as order_service
  participant DB as PostgreSQL

  Client->>FE: Click Checkout (cart has 2 producers)
  FE->>API: POST /orders (JWT, items)
  API->>SVC: create_split_order(client_id, items)
  SVC->>DB: BEGIN TRANSACTION
  alt Stock & types valid (int units, Decimal kg)
    SVC->>DB: Lock products & decrement stock
    SVC->>DB: Insert parent Order
    SVC->>DB: Insert SubOrder per producer + OrderItems
    DB-->>SVC: COMMIT
    SVC-->>API: 201 Created (order + sub_orders)
    API-->>FE: Confirmation view
  else Insufficient stock or invalid qty
    DB-->>SVC: ROLLBACK
    SVC-->>API: 409 / 422 Error
    API-->>FE: Inline error (no partial orders)
  end
