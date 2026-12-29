<div align="center">

# 🔑 PASSWORD STRENGTH CHECKER

```text
$ python Task3.py
[+] length check      : 8+ characters
[+] case check        : upper + lower
[+] digit check       : numbers present
[+] special check     : symbols present
[+] verdict           : weak / medium / strong
```

**Most breaches start with a weak password.**
This tool tells you exactly how weak yours is.

</div>

---

## `> what_it_does`

- Scores a password against 4 criteria: length, mixed case, digits, special characters
- Classifies strength level from the criteria met
- Gives practical tips for building stronger passwords
- Simple, fast command-line interface

## `> criteria`

```text
[ ] length >= 8 characters
[ ] uppercase + lowercase letters
[ ] at least one digit
[ ] at least one special character  !@#$%^&*
```

4/4 = strong. Anything less, the tool tells you what is missing.

## `> run_it`

```bash
python Task3.py
```

No dependencies. Pure Python (`re` module).

## `> stack`

```text
language : Python 3
concept  : password policy, regex validation
origin   : Prodigy InfoTech cybersecurity internship task
```

## `> scope`

```text
mode : DEFENSIVE
```

Check your own passwords before an attacker does.

---

<div align="center">

```text
PASSWORD CHECKER :: weak passwords are open doors
```

</div>
