# Experiment 6: MongoDB Basic CRUD

```javascript
Connect -> mongodb://localhost:27017
Click >_ MONGOSH (bottom bar)

use exp6db
show dbs
db.createCollection("students")
show collections

db.students.insertOne({
  roll: 1, name: "Aman",
  branch: "IT", cgpa: 8.5
})

db.students.insertMany([
  { roll: 2, name: "Riya", branch: "CS", cgpa: 9.2 },
  { roll: 3, name: "Raj", branch: "IT", cgpa: 7.8 },
  { roll: 4, name: "Neha", branch: "CS", cgpa: 8.9 }
])

db.students.find()
db.students.find({ name: "Aman" })
db.students.find({ $or: [{ branch: "CS" }, { cgpa: { $gt: 9 } }] })

db.students.updateOne(
  { name: "Aman" },
  { $set: { cgpa: 9.5 } }
)

db.students.updateMany(
  {},
  { $set: { sem: 7 } }
)
db.students.find()

db.students.replaceOne(
  { name: "Raj" },
  { roll: 3, name: "Raj", branch: "CS", cgpa: 8.4, sem: 7 }
)
db.students.find({ name: "Raj" })

db.students.deleteOne({ name: "Raj" })
db.students.deleteMany({ name: { $in: ["Riya", "Neha"] } })
db.students.find()
```
