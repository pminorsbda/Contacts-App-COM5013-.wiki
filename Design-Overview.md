# Design Overview

The Contacts App uses a hybrid data structure approach to balance performance and simplicity.

## Primary Data Structure: Hash Table
Contacts are stored in a Python dictionary using the phone number as the key.

**Reasons for this choice:**
- O(1) average insert
- O(1) average search
- O(1) average delete
- Ideal for frequent lookup operations

## Secondary Structure: Dynamic Array
A list is used only when contacts need to be displayed in alphabetical order.

**Sorting algorithm:**
- Python's built-in Timsort
- O(n log n) time complexity

This design ensures fast everyday operations while still supporting sorted output when required.