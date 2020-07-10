The `check_password` function allows you to search for a specific password in data breaches using the [Have I Been Pwned](https://haveibeenpwned.com/) Passwords API.

The function takes in a `str` (the password to check) and returns an `int` representing the number of times the password was found.

This function encrypts passwords using [SHA-1](https://en.wikipedia.org/wiki/SHA-1) before sending them, so the raw password is never sent or received.

---

```py
>>> passwd.check_password("password")
3759315
```

```py
>>> passwd.check_password("totallyrandompasswordthatnoonewouldeveruse")
0
```