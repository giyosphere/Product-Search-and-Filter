# Product Filter Utilities

A simple JavaScript program that demonstrates how to filter, search, and find products using JavaScript array methods. The program allows you to:

- Filter products by category
- Filter products by maximum price
- Display only products that are in stock
- Find a product by its ID
- Search products by name

## Requirements

Before running the program, make sure you have:

- Visual Studio Code
- Node.js installed on your computer

To verify that Node.js is installed, open the VS Code terminal and run:

```bash
node -v
```

If a version number is displayed (for example, `v22.5.0`), Node.js is installed correctly.

---

## How to Run

### 1. Open the Project

Open the folder containing `script.js` in Visual Studio Code.

### 2. Open the Terminal

In VS Code, open the terminal by:

- Selecting **Terminal → New Terminal**

or

- Pressing **Ctrl + `** (backtick)

### 3. Run the Program

In the terminal, type:

```bash
node script.js
```

Then press **Enter**.

---

## Expected Output

```text
[ 'Notebook', 'Pen Set' ]
[ 'Notebook', 'Pen Set', 'Water Bottle' ]
{ id: 3, name: 'Pen Set', category: 'stationery', price: 6, inStock: true }
[ 'Pen Set' ]
[ 'Notebook', 'Pen Set', 'Water Bottle' ]
undefined
```

### Output Explanation

- The first output displays all products in the **stationery** category.
- The second output lists products with a price of **20 or less**.
- The third output shows the product with **ID 3**.
- The fourth output displays products whose names contain the word **"pen"** (case-insensitive).
- The fifth output lists all products that are currently **in stock**.
- The last output is **`undefined`** because there is no product with **ID 99**.

---

## File Structure

```text
project-folder/
│
├── script.js
└── README.md
```

---

## Program Features

- Filters products by category.
- Filters products based on a maximum price.
- Displays only products that are currently in stock.
- Searches for a product using its unique ID.
- Performs a case-insensitive search by product name.
- Uses JavaScript array methods such as `filter()`, `find()`, `map()`, and `includes()`.

---

## Functions

| Function | Description |
|----------|-------------|
| `filterByCategory(products, category)` | Returns all products in the specified category. |
| `filterByMaxPrice(products, maxPrice)` | Returns products with prices less than or equal to the specified maximum price. |
| `getInStockProducts(products)` | Returns all products that are currently in stock. |
| `findProductById(products, productId)` | Returns the product with the specified ID, or `undefined` if it does not exist. |
| `searchProducts(products, searchText)` | Returns products whose names contain the specified search text (case-insensitive). |

---

## Sample Product Data

```javascript
const products = [
  { id: 1, name: 'Notebook', category: 'stationery', price: 10, inStock: true },
  { id: 2, name: 'Desk Lamp', category: 'home', price: 35, inStock: false },
  { id: 3, name: 'Pen Set', category: 'stationery', price: 6, inStock: true },
  { id: 4, name: 'Water Bottle', category: 'fitness', price: 18, inStock: true },
];
```

This sample data is used to demonstrate filtering, searching, and finding products using JavaScript array methods.


## Project URL
https://roadmap.sh/projects/js-product-search-and-filter