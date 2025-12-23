
flowchart LR
  A([User opens the product page]) --> B[Main navigation bar]
  B --> C[Main display section (Hero) with product image]
  C --> D{User choice/selection}

  D -->|Browse features| E[Product features section]
  E --> Z([User interacts with the page])

  D -->|Browse details| F[Product details section]
  F --> G[Click the purchase button]
  G --> Z

  D -->|Browse pricing| H[Pricing & offer section]
  H --> Z

  D -->|Browse questions| I[Review FAQs]
  I --> Z
