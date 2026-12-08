# Experiment 11: MongoDB Catering Management System

```javascript
use CateringDB

db.users.insertOne({ userId: 101, name: "Aman", phone: "9876543210", city: "Mumbai" })
db.users.insertMany([
  { userId: 102, name: "Riya", phone: "9876501234", city: "Mumbai" },
  { userId: 103, name: "Raj",  phone: "9988776655", city: "Navi Mumbai" }
])
db.users.find()

db.menu.insertMany([
  { menuId: 1, item: "Pasta",   category: "Main",    price: 250 },
  { menuId: 2, item: "Biryani", category: "Special", price: 180 },
  { menuId: 3, item: "Brownie", category: "Dessert", price: 60 }
])
db.menu.find()

db.transactions.insertOne({
  txnId: 1001,
  customer: "Aman",
  date: "2026-12-09",
  items: [
    { item: "Biryani", qty: 2, price: 180 },
    { item: "Brownie", qty: 1, price: 60 }
  ],
  totalAmount: 420,
  paymentMode: "UPI"
})
db.transactions.find()

db.menu.updateOne(
  { item: "Biryani" },
  { $set: { price: 200 } }
)
db.menu.find({ item: "Biryani" })

db.transactions.find({ date: "2026-12-09" })
show collections
```
