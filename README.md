# ET_PRACTICAL-SAM
Food Court Token &amp; GST Billing Counter

Problem Description :

This Python program simulates a food court billing counter. It takes
customer orders using token numbers, calculates item costs, combo
discounts, student discounts and GST, and prints a separate bill for
each token.

The menu is stored in a dictionary. Each menu item has an item code,
name, price and category.

Billing Rules
- Meals: 5% GST.
- Beverages: 12% GST.
- Combo discount: ₹20 for every complete meal-and-beverage pair.
  The number of pairs is the smaller of the meal quantity and beverage
  quantity.
- Student discount: 10% of the amount after the combo discount,
  only if the customer ID starts with GF and contains exactly 11
  characters.
- Invalid items: An unknown item code raises a KeyError.
- Invalid quantities: A quantity less than or equal to zero raises
  a ValueError.
- Invalid order lines are skipped, but the remaining valid items in
  that token are still billed.
- A set is used to find menu items that were never successfully
  ordered.
  
Concepts Used

- Dictionary: Stores menu item details.
- Tuple: Stores each item's name, price and category.
- Set: Stores ordered item codes and finds items never ordered.
- Loops: Processes each token and its items.
- Exception handling: Handles invalid item codes and quantities.
- Operators and expressions: Calculates totals, discounts and GST.

  
Follow-up Questions

B1. What is the final bill for T1 and T4? For T4, list which lines were skipped and the exception behind each.

- T1 final bill: ₹162.18
- T4 final bill: ₹126.13
Skipped lines in T4:
- X9 × 2 --- KeyError because the item code does not exist in the
  menu.
- B2 × 0 --- ValueError because the quantity must be greater than
  zero.
  
B2. Why did T3 not get the student discount? Which menu items appear in the 'never ordered' set?

T3 did not get the student discount because its customer ID, GF2025,
has only 6 characters. A valid student ID must start with GF and have
exactly 11 characters.

The never-ordered set is set() (an empty set), because all six menu
items were successfully ordered at least once.
