flowchart LR
  Client([Client])
  Producer([Producteur])

  subgraph MVP["PanierLocal MVP"]
    UC1(Browse catalog & filter 'Produit de saison')
    UC2(Manage cart: unit int & weight Decimal kg)
    UC3(Checkout: 1 Order -> N SubOrders)
    UC4(Manage products & harvested_at)
    UC5(View & transition SubOrder status)
  end

  Client --> UC1
  Client --> UC2
  Client --> UC3
  Producer --> UC4
  Producer --> UC5

