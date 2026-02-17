# Примеры

## Входные данные
```python
test_inputs = [
    "user@example.com",
    "https://github.com",
    "192.168.1.1",
    "2001:db8::1",
    "not-an-email",
    "ftp://example.com",  # не поддерживается
    "hello world"
]

Выходные данные

'user@example.com' → email
'https://github.com' → url
'192.168.1.1' → ip
'2001:db8::1' → ip
'not-an-email' → unknown
'ftp://example.com' → unknown
'hello world' → unknown