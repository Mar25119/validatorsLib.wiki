```markdown
# Использование

Основная функция:

```python
from validator_tool import classify_input

result = classify_input("user@example.com")  # → "email"

Поддерживаемые типы

Функция classify_input распознаёт следующие форматы:
Email — строки, соответствующие стандартному формату адреса электронной почты (например, test@example.org).
URL — веб-адреса, начинающиеся с http:// или https:// и содержащие корректное доменное имя (например, https://github.com).
IP-адрес — как IPv4 (например, 192.168.1.1), так и IPv6 (например, 2001:db8::1).
Неизвестный формат — любые строки, не подходящие под указанные выше категории (например, hello, invalid@email, ftp://example.com).