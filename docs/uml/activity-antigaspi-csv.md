flowchart TD
  A([Start]) --> B{Which flow?}
  B -->|Anti-Gaspi| C[Compute age = now - harvested_at]
  C --> D{age > 48h AND stock > threshold?}
  D -->|Yes| E[Apply -40% dynamic price]
  D -->|No| F[Keep base price]
  E --> G([End])
  F --> G

  B -->|CSV Import| H[Read saisons_dz_dirty.csv]
  H --> I[Trim whitespace, normalize case & accents]
  I --> J{Valid crop & months?}
  J -->|Yes| K[Upsert SeasonRule]
  J -->|No| L[Log rejected row & reason]
  K --> G
  L --> G
