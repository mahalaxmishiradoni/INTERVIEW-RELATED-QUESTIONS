# Python: Short Notes and Interview Questions

A concise revision guide to Python's core concepts, common pitfalls, and interview topics. Examples use modern Python 3 syntax.

## 1. Python at a glance

**Explanation:** Python is dynamically typed: objects have types, but a name is not permanently declared to one type and can be rebound to another object. Names refer to objects rather than containing copies of their values. Python uses indentation to mark blocks. In CPython, source is compiled to bytecode and the interpreter executes it; this implementation detail does not describe every Python implementation.

- Python is a high-level, general-purpose language with dynamic typing and automatic memory management.
- Names refer to objects; assigning a value binds a name to an object rather than copying the object.
- Python's syntax emphasizes readability. Indentation defines code blocks.
- Python is standardized by the language reference, but runtime details (such as bytecode and memory behavior) can vary by implementation. CPython is the most widely used implementation.

**Flowchart — program execution in CPython:**

```text
Python source (.py)
        |
        v
 Parse and compile
        |
        v
   Bytecode
        |
        v
 Python runtime / virtual machine
        |
        v
      Result
```

## 2. Built-in data types

**Explanation:** A type determines what kind of value an object represents and which operations make sense for it. Mutable objects can be changed without replacing the object; immutable objects cannot. This matters when values are shared between variables or passed to functions. Dictionaries and sets require hashable keys/elements; a tuple is hashable only when all of its contents are hashable.

| Category | Common types | Notes |
|---|---|---|
| Numeric | `int`, `float`, `complex` | `bool` is a subclass of `int`; `True == 1` |
| Text | `str` | Immutable sequence of Unicode characters |
| Sequences | `list`, `tuple`, `range` | Lists are mutable; tuples and ranges are immutable |
| Mapping | `dict` | Mutable key-value mapping; keys must be hashable |
| Sets | `set`, `frozenset` | Unique elements; sets do not promise an iteration order |
| Binary | `bytes`, `bytearray` | `bytes` is immutable; `bytearray` is mutable |
| Null / logical | `None`, `bool` | `None` represents absence of a value |

**Mutable:** `list`, `dict`, `set`, `bytearray` (and many user-defined objects).<br>
**Immutable:** numbers, `bool`, `str`, `tuple`, `bytes`, `frozenset`.

**Example:**

```python
items = [1, 2]              # mutable
fixed = (items, "ready")    # tuple is immutable, but contains a mutable list
items.append(3)
print(fixed[0])             # [1, 2, 3]
```

A tuple cannot be reassigned item-by-item, but a mutable object inside it can still change.

### Equality, identity, and truthiness

**Explanation:** `==` asks whether two objects compare as equal, while `is` asks whether they are the very same object. Use identity for singleton checks such as `value is None`, not for ordinary value comparisons. In a condition, Python evaluates an object's truth value: empty collections and zero are false, so they can be checked directly without comparing to `False` or an empty list.

- `==` compares values; `is` checks whether two references point to the same object. Use `is None` to test for `None`.
- Empty collections, `0`, `0.0`, `False`, `None`, and `""` are falsey. Most other objects are truthy.
- Use `in` to test membership. For dictionaries, `key in mapping` checks keys.

**Example:**

```python
values = []
print(values == [])       # True: equal values
print(values is None)     # False: not the None object
if not values:
    print("empty")        # empty lists are falsey
```

## 3. Variables, collections, and common operations

**Explanation:** Collections organize multiple values, but differ in ordering, mutability, and lookup behavior. Use a list for a changeable ordered sequence, a tuple for a fixed sequence, a dictionary when values are retrieved by keys, and a set when uniqueness or membership checks matter. Dictionary keys must be hashable; sets contain hashable elements. Slices include the start index and exclude the stop index.

- A dictionary preserves insertion order in modern Python (language guarantee since Python 3.7).
- A set is useful for uniqueness and fast average-case membership checks, but does not preserve a contractual iteration order.
- Slicing uses `sequence[start:stop:step]`; `stop` is excluded.
- Prefer `enumerate(items)` over manually maintaining an index, and `zip(a, b)` to iterate over sequences together.
- `sorted(items)` returns a new list; `items.sort()` sorts a list in place and returns `None`.

**Example:**

```python
names = ["Ada", "Lin"]
names.append("Grace")
person = {"name": "Ada", "age": 36}
unique = {2, 2, 4}              # {2, 4}

for index, name in enumerate(names):
    print(index, name)
print(person["name"], names[0:2])
```

## 4. Control flow

**Explanation:** `if` / `elif` / `else` chooses a branch: Python runs the first branch whose condition is true. A `for` loop visits values from an iterable; a `while` loop repeats while its condition remains true. `break` exits the nearest loop, `continue` skips the remainder of the current iteration, and a loop's `else` runs only if the loop finishes without `break`.

- A loop's `else` block runs if the loop ends normally (including when it has zero iterations), but not if it exits via `break`.
- `match` / `case` provides structural pattern matching in Python 3.10+.

**Example:**

```python
score = 92
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
else:
    grade = "C"

for item in [1, None, 2]:
    if item is None:
        continue
    print(item)
else:
    print("Loop completed without break")
```

## 5. Functions and scope

**Explanation:** A function is a reusable block of code: arguments are matched to parameters when it is called, and `return` sends a result to the caller (without `return`, the result is `None`). Functions are first-class objects, so they can be stored in variables, passed to other functions, or returned. Names are resolved by LEGB scope—Local, Enclosing, Global, then Built-in. Type annotations document intent and help static-analysis tools, but Python does not normally enforce them at runtime.

- Functions are first-class objects: they can be assigned, passed as arguments, and returned.
- Parameters can be positional-only, positional-or-keyword, or keyword-only. `*args` collects extra positional arguments; `**kwargs` collects extra keyword arguments.
- Annotations document expected types; Python does not enforce them at runtime by default.
- Scope lookup follows **LEGB**: Local → Enclosing → Global → Built-in. `global` and `nonlocal` rebind names in outer scopes.
- `return` with no expression returns `None`.

**Example:**

```python
def greet(name: str, greeting: str = "Hello") -> str:
    """Return a greeting."""
    return f"{greeting}, {name}!"

print(greet("Ada"))
print(greet("Ada", greeting="Welcome"))
```

### Avoid mutable default arguments

Python evaluates default parameter expressions once, when the `def` statement runs. If a mutable default is changed, later calls see that same object. Use `None` as a sentinel and create a fresh collection inside the function when each call needs its own value.

```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

## 6. Comprehensions and unpacking

**Explanation:** A comprehension applies an expression to values from an iterable and can filter those values with an `if` clause. List, set, and dictionary comprehensions build the corresponding collection immediately. A generator expression produces values lazily instead, which can avoid storing every result at once. Unpacking assigns iterable elements to multiple names; starred unpacking collects the remaining elements into a list.

**Example:**

```python
squares = [n * n for n in range(6)]
evens = {n for n in range(10) if n % 2 == 0}
lookup = {name: len(name) for name in names}

first, *middle, last = [1, 2, 3, 4]
```

- Comprehensions concisely build lists, sets, and dictionaries.
- A generator expression, such as `(n * n for n in range(6))`, produces values lazily rather than building a full list.
- Keep comprehensions readable; use a regular loop for complex logic.

## 7. Iterators and generators

**Explanation:** An iterable (such as a list) can create an iterator. The iterator keeps traversal state and supplies one value at a time; when it is exhausted, `next()` raises `StopIteration`. A generator function uses `yield` to produce an iterator: each iteration resumes the function where it paused, preserving its local state. Generators are useful for streams or large results because they do not need to build the complete result in memory.

- An **iterable** can produce an iterator (for example, a list). An **iterator** produces values one at a time with `next()` and signals completion with `StopIteration`.
- A generator function uses `yield`; calling it returns a generator iterator. Values are computed as iteration advances, which can save memory.
- Iterators are generally consumed as they are traversed; create a new iterator if values must be traversed again.

**Example:**

```python
def count_up_to(limit):
    number = 1
    while number <= limit:
        yield number
        number += 1

for value in count_up_to(3):
    print(value)  # 1, then 2, then 3
```

## 8. Object-oriented programming

**Explanation:** A class defines attributes and methods; creating a class produces instances with their own state. Instance methods receive the instance as `self` by convention, and `__init__` initializes it after creation. Class attributes are shared through the class unless an instance shadows them. Inheritance reuses or specializes behavior, with Python's method resolution order (MRO) deciding where attribute lookup proceeds. Polymorphism means callers can use the same operation on different object types. Composition is often simpler when one object merely contains another.

- `self` refers to the instance by convention. `__init__` initializes a newly created instance.
- **Encapsulation:** group data and behavior; underscore naming (`_name`) signals non-public intent but does not enforce access control.
- **Inheritance:** derive a class from another. Python supports multiple inheritance and uses method resolution order (MRO) to determine lookup order.
- **Polymorphism:** different objects can provide the same operation or interface.
- `@property` can expose method-based behavior through attribute access. `@classmethod` receives the class as `cls`; `@staticmethod` receives no automatic instance or class argument.
- Prefer composition over inheritance when a “has-a” relationship is more appropriate than an “is-a” relationship.

**Example:**

```python
class Dog:
    species = "Canis familiaris"  # class attribute

    def __init__(self, name):
        self.name = name          # instance attribute

    def speak(self):
        return f"{self.name} says woof"

class GuideDog(Dog):
    def speak(self):
        return f"{self.name} is guiding"

dog = GuideDog("Pip")
print(dog.speak())
```

## 9. Exceptions and resource handling

**Explanation:** When an operation fails, Python raises an exception and unwinds the normal statement flow until it finds a matching `except` handler. Catch only errors the program can handle meaningfully; otherwise, let the error surface. The `else` suite runs only when `try` raised no exception, while `finally` runs during exit either way. A context manager (the `with` statement) provides reliable setup and cleanup, including when an exception occurs.

- Catch specific exception types; avoid a bare `except`, which can hide unrelated failures.
- `else` runs when the `try` block raises no exception. `finally` runs during normal or exceptional control flow.
- Raise errors with `raise`; define a custom exception by subclassing `Exception`.

**Example — handling an expected conversion error:**

```python
text = "42"
try:
    value = int(text)
except ValueError as error:
    print(f"Invalid number: {error}")
else:
    print("Conversion succeeded")
finally:
    print("Always runs")
```

**Example — automatically closing a file:**

```python
with open("notes.txt", encoding="utf-8") as file:
    contents = file.read()
```

The context manager's exit logic runs even if an exception occurs inside the `with` block.

## 10. Modules, packages, and environments

**Explanation:** A module is usually one `.py` file that can define reusable names. A package groups related modules under a namespace, making larger projects easier to organize. Importing makes names from a module available to other code. A virtual environment gives a project an isolated set of installed packages so one project's dependencies do not unintentionally affect another's.

- A **module** is typically a Python file; a **package** organizes modules under a package namespace.
- `import module` loads a module; `from module import name` binds a selected name in the current namespace.
- Avoid naming your files after standard-library modules (for example, `json.py`), which can shadow the intended module.
- Use a virtual environment to isolate a project's interpreter packages. Record project dependencies so environments can be recreated.

**Example — entry-point guard:**

```python
def main():
    print("Run as a script")

if __name__ == "__main__":
    main()
```

## 11. Decorators and context managers

**Explanation:** A decorator is a callable that receives a function or class and returns the object that will be bound to that name. Applying `@decorator` above a definition is equivalent in principle to rebinding the name to `decorator(original_function)`. Wrappers commonly add behavior while forwarding arguments and results; `functools.wraps` preserves useful metadata. A context manager implements setup and cleanup for a `with` block, usually through `__enter__` / `__exit__` or a helper from `contextlib`.

- A **decorator** takes a function or class and returns a replacement, commonly to add logging, timing, or authorization behavior. `@decorator` is concise syntax for applying it.
- Use `functools.wraps` when writing a function wrapper so useful metadata from the wrapped function is retained.
- A **context manager** controls setup and cleanup around a `with` block. It can be implemented with `__enter__` / `__exit__` or with `contextlib`.

**Example — a simple decorator:**

```python
from functools import wraps

def announce(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print("Calling function")
        return func(*args, **kwargs)
    return wrapper

@announce
def greet(name):
    return f"Hello, {name}"

print(greet("Ada"))
```

**Example — creating a context manager with `contextlib`:**

```python
from contextlib import contextmanager

@contextmanager
def managed_message():
    print("Start")
    try:
        yield
    finally:
        print("Finish")

with managed_message():
    print("Inside")
```

## 12. Copying and memory

**Explanation:** Assignment binds a name to an existing object; assigning that name to another variable does not duplicate the object. A shallow copy makes a new outer container but leaves references to nested objects shared. A deep copy recursively copies nested objects where possible. CPython primarily manages objects with reference counting and also collects reference cycles; these memory-management details are specific to CPython rather than guarantees of the Python language.

- Assignment binds another name to the same object; it does not copy the object.
- A **shallow copy** creates a new outer collection but keeps references to nested objects. A **deep copy** recursively copies nested objects where possible (`copy.copy`, `copy.deepcopy`).
- In CPython, reference counting is central to memory management, with cyclic garbage collection for reference cycles. This is an implementation detail, not a general language guarantee.
- Use `is` for identity, not to compare ordinary values. Do not rely on object identity for small integers or strings.

**Example:**

```python
import copy

original = [[1], [2]]
alias = original
shallow = copy.copy(original)
deep = copy.deepcopy(original)
original[0].append(3)
print(alias[0])    # [1, 3]: same outer object
print(shallow[0])  # [1, 3]: nested list is shared
print(deep[0])     # [1]: nested list was copied
```

## 13. Type hints and testing

**Explanation:** Type hints describe intended input and output types, helping readers and static-analysis tools detect mismatches before execution. They do not automatically validate runtime values; explicit validation is needed when untrusted data must be checked. Structural typing focuses on which operations an object supports rather than requiring a particular parent class. Tests execute code against expected results and edge cases so regressions and incorrect assumptions are caught.

- Type hints improve readability and enable static analysis, but generally do not validate values at runtime by themselves.
- Python supports structural typing: code can accept objects based on the operations they provide, rather than requiring a particular base class.
- Unit tests should cover expected behavior, edge cases, and failure cases. The standard library includes `unittest`; third-party frameworks such as `pytest` are also widely used.
- Keep functions focused and testable; use clear names and docstrings for public APIs.

**Example:**

```python
def total(values: list[float]) -> float:
    return sum(values)

assert total([1.5, 2.5]) == 4.0
```

## 14. Concurrency: choose by workload

**Explanation:** Concurrency is about making progress on multiple tasks during the same period; it does not always mean tasks execute at the exact same instant. Threads can overlap blocking I/O, and `asyncio` lets one thread switch between cooperative tasks when they await I/O. Multiple processes have separate interpreters and can use multiple CPU cores, at the cost of startup and communication overhead. In standard GIL-enabled CPython builds, the GIL limits concurrent execution of Python bytecode by threads, so threads are usually not the choice for CPU-bound Python code.

- **Threading** is useful for overlapping I/O. In standard GIL-enabled CPython builds, the Global Interpreter Lock limits simultaneous execution of Python bytecode by threads; this does not make threads useless for I/O.
- **Multiprocessing** uses separate processes and can run CPU-bound Python work in parallel, with additional process and data-transfer overhead.
- **`asyncio`** supports cooperative concurrency for I/O-bound code. `async def` defines a coroutine; `await` yields control while awaiting an awaitable. It is not automatically faster and does not make CPU-bound work parallel.
- Choose based on the workload and libraries involved; do not mix concurrency models without a reason.

**Flowchart — choosing a concurrency approach:**

```text
What is the bottleneck?
       |
       +-- Waiting on network, files, or other I/O
       |       -> async/await or threads
       |
       +-- CPU-heavy work
               -> multiprocessing or native code
```

**Example — coroutine syntax:**

```python
import asyncio

async def get_value():
    await asyncio.sleep(0.1)  # stand-in for an asynchronous I/O wait
    return "done"

result = asyncio.run(get_value())
```

## 15. Complexity reminders

**Explanation:** Time complexity describes how the amount of work grows with input size, commonly using Big-O notation. For example, O(n) means work grows roughly in proportion to the number of items, while O(1) means the operation's expected work does not grow with collection size. Dictionary and set figures are average-case; list append is amortized O(1), meaning occasional resizing may cost more but append remains constant-time on average over many operations.

| Operation | Typical cost |
|---|---:|
| List indexing | O(1) |
| List append | Amortized O(1) |
| Insert/delete near start of list | O(n) |
| Dictionary/set lookup, insert, delete | O(1) average |
| Membership test in a list | O(n) |
| Sorting | O(n log n) |

Use sets and dictionaries for membership/lookup, lists for ordered sequences, and `collections.deque` for efficient additions/removals at both ends.

**Example — membership lookup:**

```python
allowed_list = ["read", "write", "delete"]
allowed_set = {"read", "write", "delete"}
print("write" in allowed_list)  # scans the list
print("write" in allowed_set)   # average-case constant-time lookup
```

## Important Python Interview Questions

1. **What is the difference between a list and a tuple?**<br>
   **Answer:** Both are ordered sequences, but a list can be changed after creation while a tuple cannot. A tuple is hashable only when all of its elements are hashable, which is why some tuples can be dictionary keys but lists cannot.<br>
   **Example:** `items = [1, 2]; items.append(3)` changes the list. Reassigning `point[0]` in a tuple raises `TypeError`.

2. **What is the difference between `==` and `is`?**<br>
   **Answer:** `==` compares values using equality rules; `is` checks whether two references identify the exact same object. Use `is` for singleton checks such as `None`, and `==` for ordinary values.<br>
   **Example:** `1 == True` is `True`, but `1 is True` is `False`.

3. **What are mutable and immutable objects?**<br>
   **Answer:** A mutable object's contents can change while it remains the same object; an immutable object's value cannot be changed in place. Rebinding a name is different from mutating the object it referred to. A tuple is immutable, but it can contain a mutable object.<br>
   **Example:** `values.append(3)` mutates a list; `text = text + "!"` creates a new string and rebinds `text`.

4. **Why are mutable default arguments risky?**<br>
   **Answer:** Python evaluates a default argument once when the function is defined. If that default is a list or dictionary and the function changes it, later calls reuse the changed object. Use `None` as a sentinel and create a new collection inside the function.<br>
   **Example:** `def add(x, items=None):` followed by `if items is None: items = []` gives each default call a fresh list.

5. **What is the difference between a shallow and deep copy?**<br>
   **Answer:** A shallow copy creates a new outer container but keeps references to the same nested objects. A deep copy recursively copies nested objects where possible, so changes to nested mutable values are less likely to be shared; custom objects may define special copy behavior.<br>
   **Example:** After `b = copy.copy(a)`, modifying `a[0]` may also be visible through `b[0]` if that element is mutable; `copy.deepcopy(a)` copies nested values too.

6. **What is the difference between an iterable and an iterator?**<br>
   **Answer:** An iterable can produce an iterator, usually through `iter()`. The iterator tracks its current position and returns values with `next()`; once exhausted, it stays exhausted unless a new iterator is created.<br>
   **Example:** `iterator = iter([10, 20]); next(iterator)` returns `10`, and the next call returns `20`.

7. **What is a generator?**<br>
   **Answer:** A generator is an iterator that computes values on demand. A generator function pauses at `yield` and resumes from that point on the next iteration, preserving its local state instead of constructing a complete result list.<br>
   **Example:** `def squares(n):` with `yield n * n` inside a loop produces each square as it is requested.

8. **What do `*args` and `**kwargs` do?**<br>
   **Answer:** In a function definition, `*args` collects additional positional arguments into a tuple and `**kwargs` collects additional keyword arguments into a dictionary. In a call, the same syntax can unpack an iterable or mapping into arguments.<br>
   **Example:** `def show(*args, **kwargs): ...` accepts calls such as `show(1, 2, color="blue")`.

9. **Explain LEGB scope.**<br>
   **Answer:** When Python resolves a name, it checks Local, Enclosing function, Global module, and Built-in scopes, in that order. `nonlocal` marks a name from an enclosing function for rebinding; `global` marks a module-level name for rebinding.<br>
   **Example:** An inner function can read a variable created by its outer function because that variable is in the Enclosing scope.

10. **What is a decorator?**<br>
    **Answer:** A decorator is a callable that receives a function or class and returns the object bound to its name. It is commonly used to add shared behavior such as logging or timing without changing the function's main body. Use `functools.wraps` when writing function wrappers to preserve metadata.<br>
    **Example:** `@announce` above `def greet(): ...` is equivalent in principle to `greet = announce(greet)`.

11. **What is a context manager?**<br>
    **Answer:** A context manager performs setup when entering a `with` block and cleanup when leaving it, even if the block raises an exception. This makes resource handling safer than relying on every code path to clean up manually.<br>
    **Example:** `with open("data.txt", encoding="utf-8") as file:` closes the file when the block exits.

12. **How does `try` / `except` / `else` / `finally` work?**<br>
    **Answer:** `try` contains statements that may fail; the first matching `except` handles a raised exception. `else` runs only if `try` completed without an exception, and `finally` runs during exit whether the operation succeeded or failed. Catch specific exceptions so unrelated bugs are not hidden.<br>
    **Example:** Catch `ValueError` around `int(user_input)` when invalid numeric text is an expected input error.

13. **What is the difference between `sort()` and `sorted()`?**<br>
    **Answer:** `list.sort()` rearranges the existing list and returns `None`; `sorted()` accepts any iterable and returns a new list, leaving the original unchanged. Both sort in ascending order by default and accept options such as `key` and `reverse`.<br>
    **Example:** `ordered = sorted(values)` preserves `values`; `values.sort()` changes `values`.

14. **What is a lambda?**<br>
    **Answer:** A lambda creates a small anonymous function whose body is one expression. It is useful for short callbacks, but a named `def` is clearer for multi-step or reusable logic.<br>
    **Example:** `key_fn = lambda word: len(word)` can be passed as `sorted(words, key=key_fn)`.

15. **What is the difference between a class variable and an instance variable?**<br>
    **Answer:** A class variable is stored on the class and is shared by instances when they look it up, unless an instance shadows it with an attribute of the same name. An instance variable stores state specific to one object.<br>
    **Example:** `Dog.species` can be shared, while `dog.name` can differ for each `Dog` instance.

16. **What is inheritance, and what is MRO?**<br>
    **Answer:** Inheritance lets a subclass reuse or override behavior from one or more base classes. The method resolution order (MRO) is the order Python follows to find an attribute or method, especially important with multiple inheritance; `super()` follows that order.<br>
    **Example:** If `GuideDog` subclasses `Dog` and overrides `speak()`, calling `GuideDog().speak()` uses the override.

17. **What is the GIL?**<br>
    **Answer:** In standard GIL-enabled CPython builds, the Global Interpreter Lock allows only one thread at a time to execute Python bytecode in an interpreter. Threads are still useful for overlapping I/O waits, but they generally do not provide parallel execution of CPU-bound Python bytecode in that configuration. Other implementations and optional build modes can differ.<br>
    **Example:** Several threads waiting for network responses can make progress while one thread is waiting, even though Python bytecode execution is constrained by the GIL.

18. **When would you use threading, multiprocessing, or `asyncio`?**<br>
    **Answer:** Use threads when blocking I/O libraries need to overlap waits; use multiprocessing when CPU-heavy work should run in separate processes; use `asyncio` when the I/O libraries support cooperative `await`. Each has coordination and data-sharing overhead, and `asyncio` does not make CPU-bound code parallel by itself.<br>
    **Example:** A web crawler may use async I/O for many requests; an image-processing batch may benefit from a process pool.

19. **What is the difference between `@classmethod` and `@staticmethod`?**<br>
    **Answer:** A class method receives the class as its first argument (`cls`), so it can access or construct class-level state. A static method receives no automatic instance or class argument and is mainly a namespaced utility.<br>
    **Example:** A `@classmethod from_text(cls, text)` can return `cls(...)`; a `@staticmethod is_valid(text)` can validate input without using instance or class state.

20. **How are dictionaries implemented conceptually, and what must a key support?**<br>
    **Answer:** A dictionary is a hash-based mapping that uses a key's hash to locate candidate entries and equality to distinguish keys. A key must be hashable, with a hash that remains stable while it is in the dictionary and equality behavior consistent with hashing. Mutable containers such as lists are therefore not valid keys.<br>
    **Example:** `"name"` and `(2, 5)` can be keys; `[2, 5]` cannot.

21. **What does `if __name__ == "__main__":` do?**<br>
    **Answer:** Python sets `__name__` to `"__main__"` for the file being run as the program entry point. When that file is imported, `__name__` is the module's name, so the guarded block does not run. This separates reusable definitions from script-only behavior.<br>
    **Example:** Put `main()` inside this guard so importing the file does not start the program.

22. **What is the difference between `break`, `continue`, and `pass`?**<br>
    **Answer:** `break` immediately exits the nearest loop; `continue` skips the rest of the current iteration and begins the next one; `pass` does nothing and is used where Python syntax requires a statement.<br>
    **Example:** Use `continue` to skip `None` values while looping; use `pass` temporarily in an empty function body.

23. **What does it mean that Python is dynamically typed?**<br>
    **Answer:** Types belong to objects, not permanently to variable names. A name can be rebound to objects of different types, but each operation must still be supported by the object at runtime; dynamic typing does not mean values have no types.<br>
    **Example:** `value = 3; value = "three"` is allowed, but `value + 1` then raises `TypeError`.

24. **What is duck typing?**<br>
    **Answer:** Duck typing means code relies on the methods or behavior an object provides rather than checking that it belongs to a particular class. This makes code flexible, but the object still needs to support the operations the code actually uses.<br>
    **Example:** A function that calls `item.speak()` can accept different object types as long as each provides a compatible `speak()` method.

25. **How do you choose a list, set, tuple, or dictionary?**<br>
    **Answer:** Choose based on how the data is used: a list for an ordered collection that changes, a tuple for a fixed sequence, a set for unique values and membership checks, and a dictionary for looking up values by key. The best choice makes the intended operations clear and efficient.<br>
    **Example:** Keep a task queue in a list, fixed coordinates in a tuple, unique tags in a set, and user records by ID in a dictionary.
