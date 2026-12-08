# Experiment 12: MongoDB Compass Social Media CRUD

```javascript
use SocialMediaDB

db.posts.insertMany([
  { userId: 1,  user: "Aman",  post: "Learning MongoDB", likes: 120, category: "Tech" },
  { userId: 2,  user: "Riya",  post: "Weekend trip",     likes: 90,  category: "Travel" },
  { userId: 3,  user: "Raj",   post: "Built Java app",   likes: 150, category: "Tech" },
  { userId: 4,  user: "Neha",  post: "Morning workout",  likes: 85,  category: "Fitness" },
  { userId: 5,  user: "Karan", post: "Coffee time",      likes: 75,  category: "Life" },
  { userId: 6,  user: "Sara",  post: "Sunset view",      likes: 135, category: "Photo" },
  { userId: 7,  user: "Dev",   post: "Reading a novel",  likes: 60,  category: "Books" },
  { userId: 8,  user: "Kabir", post: "Hackathon win",    likes: 210, category: "Tech" },
  { userId: 9,  user: "Meera", post: "Homemade pasta",   likes: 95,  category: "Food" },
  { userId: 10, user: "Zoya",  post: "Football finals",  likes: 180, category: "Sports" }
])

CREATE (Insert Document button):
ADD DATA -> Insert Document
{
  "userId": 11,
  "user": "Arjun",
  "post": "Compass CRUD demo",
  "likes": 75,
  "category": "Tech"
} -> Insert

READ 1 (Find by User):
{ "user": "Aman" }  -> click Find

READ 2 (Find by Category):
{ "category": "Tech" }  -> click Find

READ 3 (Condition Query):
{ "likes": { "$gt": 100 } }  -> click Find

UPDATE (Pencil Edit icon):
Hover any post -> click Pencil icon
Edit likes -> 200 (or change post text)
Click Update

DELETE (Trash icon):
Filter { "userId": 7 } -> Find
Hover post -> click Trash icon -> Delete
Click Find again to verify
```
