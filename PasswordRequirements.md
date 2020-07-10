The `PasswordRequirements` class allows you to specify password requirements and check passwords against them later on.

## Arguments
- `min_length`: `int` - The minimum length of the password
- `min_digits`: `int` - The minimum number of digits in the password
- `min_special`: `int` - The minimum number of special characters in the password (uses [`string.puncuation`](https://docs.python.org/3/library/string.html#string.punctuation))

The constructor takes in various keyword arguments, which are listed [above](#arguments).

Its `check` method takes in a `str` and returns a `bool` representing if the input meets all the requirements.

---

To check that a password has at least 8 characters with at least 2 being digits:

```py
>>> checker = passwd.PasswordRequirements(min_length=8, min_digits=2)
>>> checker.check("password123")
True
```

If the password being checks doesn't meet all the requirements (even if it does meet some), the `check` method will return `False`.

```py
>>> checker.check("password") # Doesn't have a minimum of 2 digits
False
```