# 🐍 Chapter 3 · Python Data Structures

> **Organize data. Choose the right structure. Work with collections efficiently.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20%2F%20Intermediate-2ea44f?style=flat-square)
![Topics](https://img.shields.io/badge/Topics-20-8957e5?style=flat-square)
![Projects](https://img.shields.io/badge/Projects-03-0e8a16?style=flat-square)

---

## 🧭 Learning Map

| # | Topic | What you'll understand |
|:---:|---|---|
| 01 | Introduction to Data Structures | How collections organize data |
| 02–07 | Lists | Creating, indexing, slicing, modifying, copying, and nesting |
| 08–09 | Tuples | Immutable sequences, operations, and methods |
| 10–12 | Sets | Unique elements, set operations, and methods |
| 13–17 | Dictionaries | Key-value mappings, views, methods, updates, and nesting |
| 18 | Iterating Through Data Structures | Loops, enumerate(), and zip() |
| 19 | Mutable vs Immutable Types | Mutability, identity, and hashability |
| 20 | Choosing the Right Data Structure | Selecting a collection for a task |

### 🎯 Learning outcomes

By the end of this chapter, you should be able to:

- Explain the purpose of a data structure and compare Python's four main built-in collections.
- Create lists, tuples, sets, and dictionaries and perform common operations.
- Access and modify list elements using indexing and slicing.
- Understand mutability, copying, and hashability.
- Iterate through collections using loops, enumerate(), and zip().
- Select a suitable data structure based on the problem.

> **Study approach:** Run each example and change its values. Focus on understanding why a particular structure is useful instead of memorizing every method.

---

# 01 · Introduction to Data Structures

A **data structure** is a way of organizing and storing data so that it can be accessed and modified effectively.

Common operations include:

- **Lookup:** retrieve an element or value.
- **Insertion:** add new data.
- **Deletion:** remove existing data.
- **Traversal:** visit elements one by one.
- **Update:** change stored information.

Python provides four commonly used built-in collection types:

| Structure | Ordered | Mutable | Duplicates | Main purpose |
|---|:---:|:---:|:---:|---|
| **list** | Yes | Yes | Yes | Changeable sequence |
| **tuple** | Yes | No | Yes | Fixed sequence |
| **set** | No positional order | Yes | No | Unique elements and set operations |
| **dict** | Yes, insertion order | Yes | Keys: no; values: yes | Key-value relationships |

Collections can contain different data types. A consistent type is often easier to understand, but mixed types are valid when the problem requires them.

---

# 02 · Lists

A **list** is an ordered, mutable sequence that can contain elements of different data types.

- **Ordered:** elements retain their positions.
- **Mutable:** elements can be added, removed, or changed.
- **Duplicates:** the same value can appear more than once.
- **Heterogeneous:** different types can be stored together.

## Creating lists

Lists are written using square brackets.

```python
numbers = [10, 20, 30, 40]
mixed = ["node", 42, True, 3.14]
empty = []

print(numbers)
print(mixed)
print(empty)

letters = list("code")
print(letters)
```

**Output**
```text
[10, 20, 30, 40]
['node', 42, True, 3.14]
[]
['c', 'o', 'd', 'e']
```

---

# 03 · List Indexing

**Indexing** accesses an element using its position. Python uses zero-based indexing, so the first element is at index 0.

Negative indexes count from the end:

- **-1** → last element
- **-2** → second-to-last element

```text
List:       [22, 80, 443, 8080]
Index:        0   1   2    3
Negative:    -4  -3  -2   -1
```

```python
ports = [22, 80, 443, 8080]

print(ports[0])   # 22
print(ports[2])   # 443
print(ports[-1])  # 8080
print(ports[-2])  # 443
```

Accessing an index outside the valid range raises an **IndexError**.

---

# 04 · List Slicing

**Slicing** extracts part of a sequence and returns a new list.

```python
sequence[start:stop:step]
```

| Part | Meaning |
|---|---|
| start | Where the slice begins (included) |
| stop | Where the slice ends (excluded) |
| step | Distance between selected elements |

Defaults are start = 0, stop = len(sequence), and step = 1.

```python
data = [0, 1, 2, 3, 4, 5, 6]

print(data[1:4])   # [1, 2, 3]
print(data[:3])    # [0, 1, 2]
print(data[3:])    # [3, 4, 5, 6]
print(data[::2])   # [0, 2, 4, 6]
print(data[::-1])  # [6, 5, 4, 3, 2, 1, 0]
```

**Remember:** The stop position is excluded. A slice creates a new list, but it is a shallow copy: nested objects inside it are still shared with the original list.

---

# 05 · List Methods

List methods let you add, remove, search, and rearrange elements.

| Method | Purpose |
|---|---|
| append(x) | Adds x to the end |
| extend(iterable) | Adds each element from an iterable |
| insert(i, x) | Inserts x before index i |
| remove(x) | Removes the first matching value; raises ValueError if absent |
| pop([i]) | Removes and returns an item; defaults to the last item |
| clear() | Removes all elements |
| index(x) | Returns the index of the first matching value |
| count(x) | Counts occurrences |
| sort(key=None, reverse=False) | Sorts the list in place |
| reverse() | Reverses the list in place |
| copy() | Returns a shallow copy |

### Adding elements

```python
tasks = ["scan", "report"]

tasks.append("review")
tasks.extend(["document", "verify"])
tasks.insert(1, "inspect")

print(tasks)
```

append() adds one object. extend() iterates over another iterable and adds its elements individually.

### Removing, searching, and counting

```python
tasks = ["scan", "report", "review", "report"]

tasks.remove("report")
last_task = tasks.pop()

print(tasks)
print(last_task)

ports = [22, 80, 443, 80, 8080]
print(ports.index(443))  # 2
print(ports.count(80))   # 2
print(443 in ports)      # True
```

### Sorting and reversing

```python
numbers = [40, 10, 30, 20]

numbers.sort()
print(numbers)  # [10, 20, 30, 40]

numbers.sort(reverse=True)
print(numbers)  # [40, 30, 20, 10]

numbers.reverse()
print(numbers)  # [10, 20, 30, 40]
```

> **Important:** append(), sort(), and reverse() modify the original list. They generally return None. Use sorted(iterable) when you want a new sorted list without changing the original.

### Typical list time complexities

| Operation | Typical complexity |
|---|---:|
| Index access | O(1) |
| Append at end | O(1) amortized |
| Insert/delete near beginning | O(n) |
| Search by value | O(n) |
| Membership test | O(n) |
| Sorting | O(n log n) worst case |

---

# 06 · Modifying and Copying Lists

Lists are mutable, so you can change an element or replace a slice in place.

## Updating an element and a slice

```python
hosts = ["10.0.0.1", "10.0.0.2", "10.0.0.3"]
hosts[1] = "10.0.0.99"
print(hosts)

numbers = [10, 20, 30, 40]
numbers[1:3] = [200, 300, 400]
print(numbers)  # [10, 200, 300, 400, 40]
```

Slice assignment can replace several elements with a different number of elements.

## Aliasing: two names, one list

Assigning one list variable to another does not create a copy.

```python
a = [10, 20, 30]
b = a

b.append(40)

print(a)  # [10, 20, 30, 40]
print(b)  # [10, 20, 30, 40]
```

Both names refer to the **same list object**. A change through either name is visible through the other.

## Creating a shallow copy

Use copy() or slicing to create a separate outer list.

```python
a = [10, 20, 30]

b = a.copy()
c = a[:]

b.append(40)

print(a)  # [10, 20, 30]
print(b)  # [10, 20, 30, 40]
```

A shallow copy duplicates the outer collection, not nested objects. For independent copies of nested structures, Python also provides copy.deepcopy().

---

# 07 · Nested Lists

A **nested list** is a list that contains other lists. It is useful for representing tables, grids, and matrices.

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print(matrix[1])     # [4, 5, 6]
print(matrix[1][2])  # 6
```

The first index selects the row; the second selects an element within that row.

## Creating independent rows

Be careful with repetition when creating nested lists.

**Problematic approach:**

```python
grid = [[0] * 3] * 3

grid[0][0] = 1
print(grid)  # Every row appears changed
```

All rows refer to the same inner list.

**Correct approach — use a list comprehension:**

```python
grid = [[0 for _ in range(3)] for _ in range(3)]

grid[0][0] = 1
print(grid)  # [[1, 0, 0], [0, 0, 0], [0, 0, 0]]
```

Each row is now an independent list.

---

# 08 · Tuples

A **tuple** is an ordered, immutable sequence.

- **Ordered:** elements retain their positions.
- **Immutable:** elements cannot be added, removed, or replaced in place.
- **Duplicates:** allowed.
- **Heterogeneous:** different data types can be stored together.

## Creating tuples

Tuples use parentheses or comma-separated values.

```python
coordinates = (17.3850, 78.4867)
record = ("server-01", 8080, True)
empty = ()

print(coordinates)
print(record)
```

A single-element tuple requires a trailing comma:

```python
single = ("only_one",)
not_a_tuple = ("only_one")

print(type(single))       # <class 'tuple'>
print(type(not_a_tuple))  # <class 'str'>
```

## Tuple indexing and unpacking

Tuples support indexing and slicing like lists.

```python
coordinates = (17.3850, 78.4867)

print(coordinates[0])
print(coordinates[-1])

latitude, longitude = coordinates

print(latitude)
print(longitude)
```

Unpacking assigns elements to corresponding variables. The number of target variables must match unless extended unpacking is used.

```python
first, *middle, last = (10, 20, 30, 40, 50)

print(first)   # 10
print(middle)  # [20, 30, 40]
print(last)    # 50
```

---

# 09 · Tuple Operations and Methods

Tuples support indexing, slicing, concatenation (+), repetition (*), membership (in), len(), and unpacking.

Tuples have only two built-in methods:

| Method | Purpose |
|---|---|
| count(x) | Returns the number of occurrences |
| index(x) | Returns the index of the first occurrence |

```python
t = (1, 2, 2, 3)

print(t.count(2))  # 2
print(t.index(3))  # 3
print(2 in t)      # True
print(t[1:3])      # (2, 2)
```

> **Important:** A tuple is immutable, but it can contain a mutable object such as a list. The tuple's references cannot be replaced, but the nested list may still change. A tuple is hashable only if all its elements are hashable.

---

# 10 · Sets

A **set** is a mutable collection of unique, hashable elements.

- Duplicate values are automatically removed.
- Sets do not provide positional indexing.
- Sets are useful for membership tests and mathematical operations.
- Elements must be hashable.

## Creating sets

Sets with elements use curly braces. Use set() for an empty set because {} creates an empty dictionary.

```python
open_ports = {22, 80, 443, 80}
empty_set = set()

print(open_ports)  # Display order may vary
print(empty_set)   # set()

letters = set("mississippi")
print(letters)     # Unique characters; order is not guaranteed
```

### Membership testing

Set membership is typically O(1) on average, making sets useful for checking whether an element exists.

```python
allowed_users = {"alice", "bob", "charlie"}

print("alice" in allowed_users)  # True
print("david" in allowed_users)  # False
```

---

# 11 · Set Operations

Sets support mathematical operations that compare two collections.

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
```

| Operation | Operator | Meaning | Result |
|---|:---:|---|---|
| Union | \| | Elements in either set | {1, 2, 3, 4, 5, 6} |
| Intersection | & | Elements in both sets | {3, 4} |
| Difference | - | Left set but not right | {1, 2} |
| Symmetric difference | ^ | In either set, but not both | {1, 2, 5, 6} |

```python
print(a | b)  # Union
print(a & b)  # Intersection
print(a - b)  # Difference
print(a ^ b)  # Symmetric difference
```

Equivalent methods include union(), intersection(), difference(), and symmetric_difference().

---

# 12 · Set Methods

| Method | Purpose |
|---|---|
| add(x) | Adds an element |
| update(iterable) | Adds elements from iterables |
| remove(x) | Removes an element; raises KeyError if absent |
| discard(x) | Removes an element if present; no error if absent |
| pop() | Removes and returns an arbitrary element |
| clear() | Removes all elements |
| issubset(other) | Checks whether every element is in other |
| issuperset(other) | Checks whether every element of other is in this set |
| isdisjoint(other) | Checks whether there are no common elements |

```python
members = {"alice", "bob"}

members.add("charlie")
members.update(["david", "alice"])

members.discard("unknown")  # No error
members.remove("bob")

print(members)
```

**Important:** pop() does not remove a predictable first or last element. Its choice is arbitrary. Do not use it when a particular element must be removed.

---

# 13 · Dictionaries

A **dictionary** stores data as key-value pairs. Each key maps to a value, so information can be retrieved by a meaningful identifier instead of a numeric position.

- Keys must be unique and hashable.
- Values can be objects of any type.
- Dictionaries are mutable.
- Dictionaries preserve insertion order (a language guarantee since Python 3.7).

## Creating dictionaries

```python
host = {
    "hostname": "srv-01",
    "ip": "10.10.1.5",
    "active": True
}

print(host)
print(host["hostname"])
```

An empty dictionary can be created using {} or dict().

```python
empty_dict = {}
another_empty_dict = dict()
```

### Accessing values

Use the key inside square brackets. If the key does not exist, bracket access raises KeyError. Use get() when a missing key should return a default value instead.

```python
host = {"hostname": "srv-01", "ip": "10.10.1.5"}

print(host["ip"])
print(host.get("location", "Unknown"))
```

---

# 14 · Dictionary Keys and Values

Dictionaries provide methods for viewing their keys, values, and key-value pairs.

| Method | Returns |
|---|---|
| keys() | A dynamic view of keys |
| values() | A dynamic view of values |
| items() | A dynamic view of (key, value) pairs |
| get(key, default) | The value, or a default if missing |

```python
host = {
    "hostname": "srv-01",
    "ip": "10.10.1.5",
    "active": True
}

print(host.keys())
print(host.values())
print(host.items())
print(host.get("location", "Unknown"))
```

### Iterating through key-value pairs

Use items() to access both the key and its value:

```python
for key, value in host.items():
    print(f"{key}: {value}")
```

These are dynamic views, not independent lists. They reflect changes made to the dictionary.

---

# 15 · Dictionary Methods

| Method | Purpose |
|---|---|
| get(key, default=None) | Reads a value safely |
| setdefault(key, default=None) | Returns the value; inserts the default if missing |
| update(other) | Adds or updates key-value pairs |
| pop(key[, default]) | Removes a key and returns its value |
| popitem() | Removes and returns the last inserted pair |
| clear() | Removes all items |
| copy() | Returns a shallow copy |

```python
user = {"name": "alice", "role": "guest"}

print(user.get("email", "Not provided"))

user.setdefault("active", True)
user.update({"role": "member", "level": 1})

removed_role = user.pop("role")

print(user)
print(removed_role)
```

popitem() follows last-in, first-out (LIFO) order because dictionaries preserve insertion order.

---

# 16 · Adding, Updating, and Removing Dictionary Items

Dictionary values can be changed, and new key-value pairs can be added using assignment.

```python
user = {
    "name": "alice",
    "role": "guest"
}

user["role"] = "member"  # Update
user["uid"] = 1001       # Add

del user["role"]         # Remove by key
removed = user.pop("uid", None)

print(user)
print(removed)
```

| Operation | Syntax |
|---|---|
| Add | dictionary[new_key] = value |
| Update | dictionary[existing_key] = new_value |
| Delete | del dictionary[key] |
| Remove and return | dictionary.pop(key) |
| Clear everything | dictionary.clear() |

del raises KeyError if the key is missing. pop(key, default) can avoid that error when a default is supplied.

---

# 17 · Nested Dictionaries

A **nested dictionary** is a dictionary containing other dictionaries. It is useful for structured records, configuration data, and JSON-like information.

```python
inventory = {
    "SKU-101": {
        "name": "USB-C Cable",
        "quantity": 25,
        "price": 199
    },
    "SKU-102": {
        "name": "Mechanical Keyboard",
        "quantity": 8,
        "price": 2499
    }
}

print(inventory["SKU-102"]["quantity"])  # 8
```

The first key selects an item record; the second accesses a field inside that record. Nested structures can combine dictionaries, lists, tuples, and sets where appropriate.

---

# 18 · Iterating Through Data Structures

**Iteration** means visiting elements in a collection one at a time. Python's for loop works with lists, tuples, sets, dictionaries, and many other iterables.

### Lists and tuples

```python
names = ["alpha", "beta", "gamma"]

for name in names:
    print(name)
```

### Sets

```python
unique_ports = {22, 80, 443}

for port in unique_ports:
    print(port)
```

The iteration order of a set is not guaranteed.

### Dictionaries

A dictionary iterates over its keys by default.

```python
host = {"hostname": "srv-01", "ip": "10.10.1.5"}

for key in host:
    print(key)

for key, value in host.items():
    print(f"{key}: {value}")
```

### Using enumerate()

Use enumerate() when you need both the index and the value.

```python
names = ["alpha", "beta", "gamma"]

for index, name in enumerate(names, start=1):
    print(f"{index}. {name}")
```

**Output**
```text
1. alpha
2. beta
3. gamma
```

### Using zip()

Use zip() to iterate through multiple iterables in parallel, pairing elements by position.

```python
names = ["Alice", "Bob", "Charlie"]
roles = ["Admin", "Editor", "Viewer"]

for name, role in zip(names, roles):
    print(f"{name}: {role}")
```

By default, zip() stops when the shortest iterable is exhausted. itertools.zip_longest() is available when iteration should continue until the longest iterable is exhausted.

---

# 19 · Mutable vs Immutable Data Types

**Mutability** describes whether an object can be changed after it is created.

## Mutable objects

Mutable objects can be modified in place. Common examples are list, dict, and set.

```python
numbers = [10, 20]
numbers.append(30)

print(numbers)  # [10, 20, 30]
```

## Immutable objects

Immutable objects cannot be changed in place. An operation that appears to modify one creates a new object or returns a new value.

Common examples are int, float, bool, str, tuple (the tuple structure itself), and frozenset.

```python
message = "Hello"
message = message + " Python"

print(message)  # Hello Python
```

The original string was not modified. The name message was rebound to the resulting string.

## Mutability and assignment

```python
a = [1, 2]
b = a

b.append(3)

print(a)  # [1, 2, 3]
```

Both names refer to the same mutable object. Assignment does not automatically create a copy.

## Hashability

A **hashable** object has a hash value that remains stable during its lifetime and can be compared for equality. Hashable objects can be dictionary keys and set elements.

| Type | Generally hashable? |
|---|---|
| int, float, bool | Yes |
| str | Yes |
| tuple | Only if all its elements are hashable |
| frozenset | Yes, if its elements are hashable |
| list | No |
| dict | No |
| set | No |

```python
valid = {
    "hostname": "srv-01",
    8080: "port",
    (10, 20): "coordinates"
}

# Invalid examples:
# {[1, 2]: "value"}  # Lists are unhashable
# {{1, 2}: "value"}  # Sets are unhashable
```

> **Important distinction:** Immutable does not automatically mean hashable. A tuple containing a list is immutable as a tuple, but it is not hashable because the list inside it is unhashable.

---

# 20 · Choosing the Right Data Structure

Choose a data structure based on how the data will be used.

| Requirement | Suitable structure | Why |
|---|---|---|
| Ordered collection that changes frequently | list | Indexing, slicing, and modification |
| Fixed sequence or record | tuple | Prevents changes to the sequence structure |
| Unique elements and membership checks | set | Removes duplicates; efficient average membership |
| Lookup by identifier or named field | dict | Maps keys directly to values |
| Immutable collection of unique elements | frozenset | Hashable, immutable set |

### Quick decision guide

```text
Need key-value pairs?
       |
      Yes ------> Dictionary
       |
       No
       |
Need unique elements?
       |
      Yes ------> Set
       |
       No
       |
Need to modify the sequence?
       |
      Yes ------> List
       |
       No ------> Tuple
```

### Typical complexity comparison

| Operation | List | Set | Dictionary |
|---|---:|---:|---:|
| Access by index | O(1) | Not supported | Not applicable |
| Search / membership | O(n) | O(1) average | O(1) average for keys |
| Add an element | O(1) amortized append | O(1) average | O(1) average for a key |
| Remove an element | O(n) search/shifting | O(1) average | O(1) average for a key |

These are typical complexities, not guarantees for every situation. A tuple supports indexing like a list but does not support in-place updates.

---

## ✅ Chapter 3 · Knowledge Check

- [ ] Explain what a data structure is and why programs use collections.
- [ ] Compare lists, tuples, sets, and dictionaries.
- [ ] Use positive and negative indexing and list slicing.
- [ ] Explain common list methods.
- [ ] Distinguish assigning a list from copying it.
- [ ] Explain shared references in nested lists.
- [ ] Describe tuple immutability, unpacking, and methods.
- [ ] Use set uniqueness, membership, and mathematical operations.
- [ ] Explain dictionary keys, values, views, and methods.
- [ ] Use enumerate() and zip().
- [ ] Distinguish mutable, immutable, and hashable objects.
- [ ] Choose a suitable data structure for a problem.

---

# 🛠️ Chapter 3 · Practice Projects

> **Purpose:** Apply lists, tuples, sets, and dictionaries to programs that manage structured information.

## 01 · Contact Book

**Goal:** Build a contact manager that can add, search, update, delete, and display contacts.

**Concepts:** Dictionaries, nested dictionaries, list comprehensions, string methods, sorting, and iteration.

```python
contacts = {}


def add_contact():
    name = input("Name: ").strip()

    if not name:
        print("Name cannot be empty.")
        return

    key = name.casefold()

    if key in contacts:
        print(f"Contact '{name}' already exists.")
        return

    phone = input("Phone: ").strip()
    email = input("Email: ").strip()
    tag = input("Tag (work/family/friend): ").strip().lower()

    contacts[key] = {
        "name": name,
        "phone": phone,
        "email": email,
        "tag": tag
    }

    print(f"Added {name}.")


def search_contact():
    query = input("Search by name or tag: ").strip().casefold()

    if not query:
        print("Enter a name or tag to search.")
        return

    matches = [
        info for key, info in contacts.items()
        if query in key or query == info["tag"].casefold()
    ]

    if not matches:
        print("No matching contacts found.")
        return

    for info in matches:
        print(
            f"- {info['name']} | {info['phone']} | "
            f"{info['email']} [{info['tag']}]"
        )


def update_contact():
    key = input("Contact name to update: ").strip().casefold()

    if key not in contacts:
        print("Contact not found.")
        return

    info = contacts[key]
    print("Leave a field blank to keep its current value.")

    phone = input(f"Phone ({info['phone']}): ").strip()
    email = input(f"Email ({info['email']}): ").strip()
    tag = input(f"Tag ({info['tag']}): ").strip().lower()

    if phone:
        info["phone"] = phone
    if email:
        info["email"] = email
    if tag:
        info["tag"] = tag

    print(f"Updated {info['name']}.")


def delete_contact():
    key = input("Contact name to delete: ").strip().casefold()
    removed = contacts.pop(key, None)

    if removed is not None:
        print(f"Deleted {removed['name']}.")
    else:
        print("Contact not found.")


def list_contacts():
    if not contacts:
        print("Contact book is empty.")
        return

    ordered = sorted(
        contacts.values(),
        key=lambda info: info["name"].casefold()
    )

    for index, info in enumerate(ordered, start=1):
        print(
            f"{index}. {info['name']} | {info['phone']} | "
            f"{info['email']} [{info['tag']}]"
        )


def main():
    menu = {
        "1": ("Add Contact", add_contact),
        "2": ("Search Contact", search_contact),
        "3": ("Update Contact", update_contact),
        "4": ("Delete Contact", delete_contact),
        "5": ("List All Contacts", list_contacts)
    }

    while True:
        print("\n--- Contact Book ---")

        for key, (label, _) in menu.items():
            print(f"{key}. {label}")

        print("6. Exit")
        choice = input("Choose: ").strip()

        if choice == "6":
            print("Exiting Contact Book.")
            break

        action = menu.get(choice)

        if action:
            action[1]()
        else:
            print("Invalid choice.")


if __name__ == "__main__":
    main()
```

**Data organization:** The outer dictionary uses a normalized name as its key. Each value is a nested dictionary containing the contact's details.

**Checklist**

- [ ] Add a contact.
- [ ] Search by part of a name or by tag.
- [ ] Update contact information.
- [ ] Delete a contact safely.
- [ ] Display contacts alphabetically.

**Limitation:** Contacts are stored in memory and disappear when the program exits. File handling will let you preserve them in a later chapter.

---

## 02 · Student Management System

**Goal:** Manage student records, enroll students in courses, record marks, calculate averages, assign grades, and filter students.

**Concepts:** Dictionaries, nested data, sets, lists, loops, sorting, and functions.

```python
students = {}


def enroll_student():
    roll = input("Roll No: ").strip().upper()

    if not roll:
        print("Roll No cannot be empty.")
        return

    if roll in students:
        print(f"Student {roll} is already enrolled.")
        return

    name = input("Student Name: ").strip()

    if not name:
        print("Student name cannot be empty.")
        return

    raw_courses = input("Courses (comma-separated): ").strip()
    courses = {
        course.strip()
        for course in raw_courses.split(",")
        if course.strip()
    }

    students[roll] = {
        "name": name,
        "courses": courses,
        "marks": []
    }

    print(f"Enrolled {name} ({roll}).")


def add_marks():
    roll = input("Roll No: ").strip().upper()

    if roll not in students:
        print("Student not found.")
        return

    raw = input("Enter marks (space-separated, e.g. 85 90 78): ").strip()

    if not raw:
        print("Enter at least one mark.")
        return

    try:
        new_marks = [float(value) for value in raw.split()]
    except ValueError:
        print("Invalid number entered.")
        return

    if any(mark < 0 or mark > 100 for mark in new_marks):
        print("Marks must be between 0 and 100.")
        return

    students[roll]["marks"].extend(new_marks)
    print(f"Added {len(new_marks)} mark(s) for {students[roll]['name']}.")


def compute_average(marks):
    return sum(marks) / len(marks) if marks else 0.0


def compute_grade(average):
    if average >= 90:
        return "A+"
    if average >= 80:
        return "A"
    if average >= 70:
        return "B"
    if average >= 60:
        return "C"
    if average >= 40:
        return "D"
    return "F"


def filter_above_threshold():
    try:
        threshold = float(input("Minimum average threshold: ").strip())
    except ValueError:
        print("Invalid threshold.")
        return

    if not 0 <= threshold <= 100:
        print("Threshold must be between 0 and 100.")
        return

    found = False

    for roll, info in students.items():
        marks = info["marks"]

        if marks:
            average = compute_average(marks)

            if average >= threshold:
                print(
                    f"- {roll} | {info['name']} | "
                    f"Average: {average:.2f} ({compute_grade(average)})"
                )
                found = True

    if not found:
        print("No students meet that threshold.")


def print_summary():
    if not students:
        print("No students enrolled.")
        return

    for roll, info in sorted(students.items()):
        marks = info["marks"]
        average = compute_average(marks)
        grade = compute_grade(average) if marks else "N/A"
        courses = ", ".join(sorted(info["courses"])) or "None"

        print(
            f"{roll} | {info['name']} | Courses: [{courses}] | "
            f"Average: {average:.2f} | Grade: {grade}"
        )


def main():
    while True:
        print("\n--- Student Management System ---")
        print("1. Enroll Student")
        print("2. Add Marks")
        print("3. Filter by Average Threshold")
        print("4. Print Summary")
        print("5. Exit")

        choice = input("Choose: ").strip()

        if choice == "1":
            enroll_student()
        elif choice == "2":
            add_marks()
        elif choice == "3":
            filter_above_threshold()
        elif choice == "4":
            print_summary()
        elif choice == "5":
            print("Exiting Student Management System.")
            break
        else:
            print("Invalid choice.")


if __name__ == "__main__":
    main()
```

**Data organization:**

- The outer dictionary uses the roll number as the key.
- Each student's record is a nested dictionary.
- A set stores unique course names.
- A list stores the student's marks.

**Checklist**

- [ ] Enroll a student with a unique roll number.
- [ ] Store courses without duplicates.
- [ ] Add and validate marks.
- [ ] Calculate an average and grade.
- [ ] Filter students by average.
- [ ] Print an organized summary.

**Limitation:** Records are stored in memory. The grading thresholds are example rules and can be changed.

---

## 03 · Inventory Management System

**Goal:** Manage stock, record restocking and sales, identify low-stock items, and calculate inventory value.

**Concepts:** Dictionaries, nested dictionaries, lists, tuples, iteration, sorting, and numeric conversion.

```python
inventory = {}

# Each transaction is:
# (action, item_code, quantity, unit_price)
transactions = []


def add_item():
    code = input("Item Code (e.g. SKU-101): ").strip().upper()

    if not code:
        print("Item code cannot be empty.")
        return

    if code in inventory:
        print(f"Item {code} already exists.")
        return

    name = input("Item Name: ").strip()

    if not name:
        print("Item name cannot be empty.")
        return

    try:
        stock = int(input("Initial Stock: ").strip())
        price = float(input("Unit Price: ").strip())
        reorder = int(input("Reorder Level: ").strip())
    except ValueError:
        print("Invalid numeric input.")
        return

    if stock < 0 or price < 0 or reorder < 0:
        print("Values cannot be negative.")
        return

    inventory[code] = {
        "name": name,
        "stock": stock,
        "unit_price": price,
        "reorder_level": reorder
    }

    transactions.append(("ADD", code, stock, price))
    print(f"Added {name} ({code}).")


def update_stock(action):
    code = input("Item Code: ").strip().upper()

    if code not in inventory:
        print("Item not found.")
        return

    try:
        quantity = int(input("Quantity: ").strip())
    except ValueError:
        print("Invalid quantity.")
        return

    if quantity <= 0:
        print("Quantity must be greater than zero.")
        return

    item = inventory[code]

    if action == "SELL":
        if quantity > item["stock"]:
            print(f"Insufficient stock. Available: {item['stock']}.")
            return
        item["stock"] -= quantity

    elif action == "RESTOCK":
        item["stock"] += quantity

    else:
        print("Unknown stock action.")
        return

    transactions.append((action, code, quantity, item["unit_price"]))

    print(
        f"{action} recorded for {code}. "
        f"New stock: {item['stock']}."
    )


def show_low_stock():
    low_stock = [
        (code, item)
        for code, item in inventory.items()
        if item["stock"] <= item["reorder_level"]
    ]

    if not low_stock:
        print("All items are above reorder level.")
        return

    print("Low-stock items:")

    for code, item in low_stock:
        print(
            f"- {code} | {item['name']} | Stock: {item['stock']} "
            f"(Reorder at {item['reorder_level']})"
        )


def show_inventory_and_value():
    if not inventory:
        print("Inventory is empty.")
        return

    total_value = 0.0

    for code, item in sorted(inventory.items()):
        value = item["stock"] * item["unit_price"]
        total_value += value

        print(
            f"{code} | {item['name']} | Stock: {item['stock']} | "
            f"Price: {item['unit_price']:.2f} | Value: {value:.2f}"
        )

    print(f"Total Inventory Value: {total_value:.2f}")


def show_transactions():
    if not transactions:
        print("No transactions recorded.")
        return

    for index, (action, code, quantity, price) in enumerate(
        transactions, start=1
    ):
        print(
            f"{index}. {action} | {code} | Quantity: {quantity} | "
            f"Unit Price: {price:.2f}"
        )


def main():
    while True:
        print("\n--- Inventory Management System ---")
        print("1. Add Item")
        print("2. Restock Item")
        print("3. Sell Item")
        print("4. View Inventory and Total Value")
        print("5. Low-Stock Alerts")
        print("6. Transaction Log")
        print("7. Exit")

        choice = input("Choose: ").strip()

        if choice == "1":
            add_item()
        elif choice == "2":
            update_stock("RESTOCK")
        elif choice == "3":
            update_stock("SELL")
        elif choice == "4":
            show_inventory_and_value()
        elif choice == "5":
            show_low_stock()
        elif choice == "6":
            show_transactions()
        elif choice == "7":
            print("Exiting Inventory Management System.")
            break
        else:
            print("Invalid choice.")


if __name__ == "__main__":
    main()
```

**Data organization:**

- A dictionary stores each item using its item code.
- A nested dictionary stores the item's details.
- A list stores transactions.
- Each transaction is a tuple containing an action, item code, quantity, and unit price.

**Checklist**

- [ ] Add an item with a unique code.
- [ ] Validate stock, price, and reorder level.
- [ ] Restock an item.
- [ ] Record a sale without allowing negative stock.
- [ ] Display inventory and calculate total value.
- [ ] Identify items at or below the reorder level.
- [ ] Display the transaction history.

**Limitations:** Data is stored in memory and is lost when the program exits. The example uses float for prices; a real financial application should use decimal.Decimal for exact decimal arithmetic. The transaction log records the unit price at the time of each transaction.

---

## 📌 Chapter 3 Summary

- **Lists** store ordered, changeable sequences.
- **Tuples** store ordered sequences whose structure should remain fixed.
- **Sets** store unique elements and support mathematical set operations.
- **Dictionaries** store key-value relationships.

The important skill is understanding how each structure behaves and choosing the one that makes a program clearer and more effective.

---

<p align="center">
  <strong>PYTHON DATA STRUCTURES · CHAPTER 03</strong><br>
  <sub>Computer Science Journey · sagun-labs</sub>
</p>
