# 📘 MongoDB Node.js Cheat Sheet

> All examples assume you are using the official [mongodb Node.js driver](https://www.npmjs.com/package/mongodb).

---

## 🔹 Setup Connection

```js
import { MongoClient } from "mongodb";

const client = new MongoClient("mongodb://localhost:27017");
await client.connect();

const db = client.db("myDatabase");
const users = db.collection("users");
```

---

## 🔹 Create / Insert



## Create a New Document

### Method 1: `new User(...)` + `.save()`

```js
import User from "./models/User.js";

const user = new User({
  name: "Alice",
  email: "alice@example.com",
  age: 22,
  hobbies: ["reading", "music"]
});

await user.save();  // actually writes to MongoDB
console.log("User created:", user);
```

---

### Method 2: `User.create(...)`

```js
const user = await User.create({
  name: "Bob",
  email: "bob@example.com",
  age: 30,
  hobbies: ["sports", "traveling"]
});

console.log("User created:", user);
```

👉 `User.create()` is basically shorthand for `new User(...)` + `.save()` in one step.

---

### Insert One

```js
await users.insertOne({
  name: "John",
  age: 25,
  hobbies: ["reading", "sports"]
});
```

### Insert Many

```js
await users.insertMany([
  { name: "Alice", age: 22 },
  { name: "Bob", age: 30 }
]);
```

---

## 🔹 Read / Query

### Find All

```js
const result = await users.find().toArray();
```

### Find One

```js
const user = await users.findOne({ name: "Alice" });
```

### Filter with Conditions

```js
const adults = await users.find({ age: { $gt: 20 } }).toArray();
const notEqual = await users.find({ age: { $ne: 30 } }).toArray();
```

### Logical Operators

```js
const andQuery = await users.find({
  $and: [{ age: { $gt: 20 } }, { name: "Alice" }]
}).toArray();

const orQuery = await users.find({
  $or: [{ age: { $lt: 20 } }, { age: { $gt: 30 } }]
}).toArray();

const inQuery = await users.find({ name: { $in: ["Alice", "Bob"] } }).toArray();
```

### Projection (Select Specific Fields)

```js
const projection = await users.find(
  {},
  { projection: { name: 1, age: 1, _id: 0 } }
).toArray();
```

---

## 🔹 Update

### Update One

```js
await users.updateOne(
  { name: "John" },
  { $set: { age: 26 } }
);
```

### Update Many

```js
await users.updateMany(
  { age: { $lt: 25 } },
  { $set: { status: "young" } }
);
```

### Replace Entire Document

```js
await users.replaceOne(
  { name: "John" },
  { name: "Johnny", age: 27 }
);
```

---

## 🔹 Delete

### Delete One

```js
await users.deleteOne({ name: "Bob" });
```

### Delete Many

```js
await users.deleteMany({ age: { $lt: 20 } });
```

---

## 🔹 Working with Arrays

### Add Element

```js
await users.updateOne(
  { name: "John" },
  { $push: { hobbies: "coding" } }
);
```

### Add Multiple

```js
await users.updateOne(
  { name: "John" },
  { $push: { hobbies: { $each: ["music", "traveling"] } } }
);
```

### Remove Element

```js
await users.updateOne(
  { name: "John" },
  { $pull: { hobbies: "sports" } }
);
```

### Update Specific Array Element

```js
await users.updateOne(
  { name: "John", hobbies: "reading" },
  { $set: { "hobbies.$": "books" } }
);
```

---

## 🔹 Sorting, Limiting, Skipping

### Sort

```js
const sorted = await users.find().sort({ age: 1 }).toArray();   // ascending
```

### Limit

```js
const limited = await users.find().limit(5).toArray();
```

### Skip

```js
const skipped = await users.find().skip(5).toArray();
```

---

## 🔹 Aggregation Framework

### Group + Count

```js
const grouped = await users.aggregate([
  { $group: { _id: "$age", total: { $sum: 1 } } }
]).toArray();
```

### Match + Group

```js
const stats = await users.aggregate([
  { $match: { age: { $gte: 25 } } },
  { $group: { _id: "$status", count: { $sum: 1 } } }
]).toArray();
```

---

## 🔹 Indexes

### Create Index

```js
await users.createIndex({ name: 1 });
```

### Unique Index

```js
await users.createIndex({ email: 1 }, { unique: true });
```

---

## 🔹 Other Useful Commands

### Count

```js
const count = await users.countDocuments();
const countWithFilter = await users.countDocuments({ age: { $gte: 25 } });
```

### Distinct

```js
const ages = await users.distinct("age");
```

### Drop Collection

```js
await users.drop();
```

### Drop Database

```js
await db.dropDatabase();
```

---

## 🔹 Common Operators Quick Reference

| Operator  | Meaning               |
| --------- | --------------------- |
| `$eq`     | Equal                 |
| `$ne`     | Not equal             |
| `$gt`     | Greater than          |
| `$gte`    | Greater than or equal |
| `$lt`     | Less than             |
| `$lte`    | Less than or equal    |
| `$in`     | In array              |
| `$nin`    | Not in array          |
| `$and`    | Logical AND           |
| `$or`     | Logical OR            |
| `$not`    | Negate condition      |
| `$exists` | Field exists          |
| `$type`   | Check BSON type       |

---

✅ This version is **100% Node.js driver style** — exactly how you’d use in a backend project.

