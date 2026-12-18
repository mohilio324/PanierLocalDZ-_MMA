stateDiagram-v2
  [*] --> PENDING : Checkout split
  PENDING --> CONFIRMED : Producer accepts [stock reserved]
  PENDING --> CANCELLED : Client/Producer cancels [guard: before prep]
  CONFIRMED --> PREPARING : Producer packs items
  PREPARING --> READY : Ready for pickup/delivery
  READY --> COMPLETED : Handover confirmed
  CONFIRMED --> CANCELLED : Exception/refund [guard: admin/producer]
  COMPLETED --> [*]
  CANCELLED --> [*]
