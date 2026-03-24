# 📦 Product Catalog — Nested Schema with Aggregation & Stock Management

A beginner-friendly web project that demonstrates how to build a **product catalog** using **MongoDB nested schema**, **Mongoose ODM**, **aggregation pipelines**, and **stock management** — all simulated in the browser.

---

## 🗂 Project Structure

```
product-catalog/
├── index.html   ← Everything in one file (HTML + CSS + JavaScript)
└── README.md    ← This file
```

> **No setup needed.** Open `index.html` in your browser and it works.

---

## 📚 What This Project Covers

### 1. Nested Schema Design
Products have a **nested array of variants** — each variant is a sub-document.

```js
// variantSchema — nested inside product
const variantSchema = new Schema({
  sku:   { type: String, required: true },
  color: { type: String, default: '' },
  size:  { type: String, default: null },
  stock: { type: Number, default: 0, min: 0 },
});

// productSchema — main document
const productSchema = new Schema({
  name:     { type: String, required: true, minlength: 2 },
  category: { type: String, required: true,
              enum: ['Electronics','Clothing','Appliances','Sports','Home'] },
  price:    { type: Number, required: true, min: 0 },
  brand:    String,
  rating:   { type: Number, min: 0, max: 5 },
  variants: [variantSchema],   // ← nested array of sub-documents
  inStock:  { type: Boolean, default: false },
}, { timestamps: true });
```

---

### 2. Pre-Save Middleware
Automatically calculates `inStock` before every save.

```js
productSchema.pre('save', function(next) {
  const totalStock = this.variants.reduce((sum, v) => sum + v.stock, 0);
  this.inStock = totalStock > 0;   // auto-set
  next();
});
```

---

### 3. CRUD Operations

| Operation | Mongoose Method         | Route               |
|-----------|-------------------------|---------------------|
| Create    | `new Product().save()`  | `POST /api/products`|
| Read All  | `Product.find({})`      | `GET /api/products` |
| Read One  | `Product.findById(id)`  | `GET /api/products/:id` |
| Update    | `findByIdAndUpdate()`   | `PUT /api/products/:id` |
| Delete    | `findByIdAndDelete()`   | `DELETE /api/products/:id` |

```js
// Create
const p = new Product({ name: 'iPhone', price: 79999, category: 'Electronics',
                        variants: [{ sku: 'IPH-01', color: 'Black', stock: 20 }] });
await p.save();

// Read
await Product.find({ category: 'Electronics' });

// Update
await Product.findByIdAndUpdate(id,
  { $set: { price: 89999 } },
  { new: true, runValidators: true }
);

// Delete
await Product.findByIdAndDelete(id);
```

---

### 4. Aggregation Pipelines

```js
// Low stock products — $unwind + $match + $group
await Product.aggregate([
  { $unwind: "$variants" },
  { $match: { "variants.stock": { $lt: 10 } } },
  { $group: { _id: "$_id", name: { $first: "$name" },
              variants: { $push: "$variants" } } }
]);

// Average rating by category — $group + $avg + $sort
await Product.aggregate([
  { $group: { _id: "$category", avgRating: { $avg: "$rating" }, count: { $sum: 1 } } },
  { $sort: { avgRating: -1 } }
]);

// Stock summary by category — $unwind + $group + $sum
await Product.aggregate([
  { $unwind: "$variants" },
  { $group: { _id: "$category",
              totalStock: { $sum: "$variants.stock" },
              lowCount:   { $sum: { $cond: [{ $lt: ["$variants.stock", 10] }, 1, 0] } } } }
]);
```

---

### 5. Stock Management

```js
// Update stock for a specific variant
await Product.findByIdAndUpdate(productId,
  { $set: { "variants.$.stock": newQty } },
  { new: true }
);

// Find all low-stock variants
await Product.find({ "variants.stock": { $lt: 10 } });

// Increment stock when shipment arrives
await Product.updateOne(
  { "variants.sku": "IPH-001" },
  { $inc: { "variants.$.stock": +50 } }
);
```

---

## 🚀 Deploy on GitHub + Netlify

### Step 1 — Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit — Product Catalog with Nested Schema"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/product-catalog.git
git push -u origin main
```

### Step 2 — Deploy on Netlify

1. Go to [netlify.com](https://netlify.com)
2. Click **Add new site → Import from Git**
3. Connect your GitHub repo
4. Set **Publish directory** to `/`
5. Leave **Build command** empty
6. Click **Deploy site** ✅

---

## 🖥 Features (in the browser app)

| Tab | What you can do |
|-----|-----------------|
| **Products** | Add products with variants, view all, delete, search & filter |
| **Schema Code** | See the full Mongoose schema + CRUD code |
| **Aggregation** | Run 4 live pipelines: Low Stock, Category Ratings, Stock Summary, Price Range |
| **Stock Management** | Update variant stock, view all stock levels with status |

---

## 📖 Key Concepts

| Concept | Explanation |
|---------|-------------|
| **Nested Schema** | A sub-schema (`variantSchema`) embedded inside the main schema as an array |
| **Embedding** | Storing related data inside one document instead of a separate collection |
| **Pre-save Middleware** | Code that runs automatically before `.save()` — used to auto-set `inStock` |
| **Aggregation** | Pipeline stages (`$unwind`, `$match`, `$group`) to compute results |
| **$unwind** | Flattens an array field — creates one document per array item |
| **$group** | Groups documents by a field and computes aggregates like `$avg`, `$sum` |
| **$set** | Updates a specific field without replacing the whole document |
| **enum validation** | Ensures `category` can only be one of the allowed values |

---

## 🛠 Tech Stack

- **HTML / CSS / JavaScript** — no framework, pure vanilla
- **Simulates** MongoDB, Mongoose, aggregation in the browser
- **No backend needed** — great for learning and demos

---

*Made for beginners learning MongoDB nested schemas and Mongoose ODM.*
