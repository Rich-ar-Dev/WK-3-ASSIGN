

# 🛒 Discount Calculator (Python Week 3 Assignment)

This is a simple **Python program** that calculates the final price of an item after applying a discount.
The program only applies the discount if it is **20% or higher**, otherwise, it returns the original price.

---

## 📌 Features

* ✅ Takes **original price** and **discount percentage** as input.
* ✅ Applies discount only if it's **≥ 20%**.
* ✅ Outputs the final price with **2 decimal places**.
* ✅ Demonstrates the use of **functions**, **conditions**, and **user input** in Python.

---

## 🖥️ Example Usage

### Case 1: Discount applied

```
Enter the original price of the item: 1000
Enter the discount percentage: 25
Final price after 25.0% discount: 750.00
```

### Case 2: No discount applied

```
Enter the original price of the item: 800
Enter the discount percentage: 10
No discount applied. Original price: 800.00
```

---

## 📂 Code

```python
# Function to calculate discounted price
def calculate_discount(price, discount_percent):
    if discount_percent >= 20:
        discount_amount = price * (discount_percent / 100)
        final_price = price - discount_amount
        return final_price
    else:
        return price

# Prompt the user
price = float(input("Enter the original price of the item: "))
discount_percent = float(input("Enter the discount percentage: "))

# Use the function
final_price = calculate_discount(price, discount_percent)

# Output
if discount_percent >= 20:
    print(f"Final price after {discount_percent}% discount: {final_price:.2f}")
else:
    print(f"No discount applied. Original price: {final_price:.2f}")
```

---

## 🚀 How to Run

1. Clone this repository

   ```bash
   git clone https://github.com/yourusername/python-week-3.git
   cd python-week-3
   ```
2. Run the program

   ```bash
   python3 week3_assignment.py

