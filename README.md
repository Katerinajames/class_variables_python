---

# student.py

A Python program that counts how many `Student` objects exist, using a class variable.

### How It Works

`count` is a class variable shared by all students, accessed as `Student.count`. Each time a student is created, `__init__` increases the count by 1. When a student is deleted with `del`, the `__del__` destructor decreases the count by 1.

### Features

- Class variable shared by all objects
- Constructor `__init__` increasing the counter
- Destructor `__del__` decreasing the counter
- Deleting an object with `del`

### How to Run

```bash
python student.py
```

### Expected Output

```
Student constructor for Tom, Jones
Student constructor for Kat, Lee
Student constructor for Tommy, Lee
Number of students after instantiation 3

Number of students after deletion 2
```
