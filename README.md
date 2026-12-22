# PortSwigger lab scripts

Python scripts for [PortSwigger Web Security Academy](https://portswigger.net/web-security) labs. Only run them against your own lab instance.

| Lab | Script | Flaw | Fix for developers |
|---|---|---|---|
| 01 | `lab01_sqli_hidden_data.py` | User input is placed directly in a SQL `WHERE` clause, so `' OR 1=1--` returns unreleased products | Use parameterised queries |

```
pip install requests
python lab01_sqli_hidden_data.py https://YOUR-LAB.web-security-academy.net "' OR 1=1--"
```

Add `--proxy http://127.0.0.1:8080` to send traffic through Burp Suite.
