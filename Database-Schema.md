```
Table users {
  id int[PK]
  username string
  email string
  password string
}

Table products {
  id int[PK]
  name string
  description string
  category string
  price int
  created_at date
  updated_at date
  seller_id int [ref: > users.id]
}

Table product_images {
  id int[PK]
  url string
  preview bool
  product_id int [ref: > products.id]
}

Table reviews {
  id int[PK]
  user_id id [ref: > users.id]
  product_id int [ref: > products.id]
  comment string
  stars int
  created_at date
  updated_at date
}

Table cart_items {
  id int[PK]
  product_id int [ref: > products.id]
  user_id int [ref: > users.id]
}

Table orders {
  id int[pk]
  user_id int [ref: > users.id]
  product_id int [ref: > products.id]
  quantity int
  total_price dec
  date date
}

Table favorites {
  id int[pk]
  user_id int [ref: > users.id]
  product_id int [ref: > products.id]
}

```

![image](https://user-images.githubusercontent.com/101071625/226682286-5bdcd2c5-ebbf-4811-b704-5d6dd91cf0c3.png)

