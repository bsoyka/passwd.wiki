The `PasswordGenerator` class allows you to generate a password based on options specified when creating the class instance.

## Arguments
- `length`: `int` - The length of the password
- `uppercase`: `bool` (default: `True`) - Whether to allow uppercase letters in the password
- `lowercase`: `bool` (default: `True`) - Whether to allow lowercase letters in the password
- `digits`: `bool` (default: `True`) - Whether to allow numerical digits in the password
- `special`: `bool` (default: `True`) - Whether to allow special characters in the password (uses [`string.puncuation`](https://docs.python.org/3/library/string.html#string.punctuation))

The constructor takes in various arguments, which are listed [above](#arguments). The only required argument is `length`.

The object's `generate` method takes no arguments and returns a freshly generated password.

---

To generate an 8-character password with all possible characters included:

```py
>>> pass_gen = passwd.PasswordGenerator(length=8)
>>> pass_gen.generate()
'@<~}xRjp'
```

To do the same but without any lowercase letters:
```py
>>> pass_gen = passwd.PasswordGenerator(length=8, lowercase=False)
>>> pass_gen.generate()
'M]P<5`;B'
```