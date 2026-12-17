## Zadanie 1
```python
customers = [
    {"customer_id": 1, "name": " Anna ", "country": "pl", "email": "anna@example.com"},
    {"customer_id": 2, "name": "Jan", "country": "DE", "email": None},
    {"customer_id": 3, "name": "Marta", "country": " fr ", "email": "marta@example.com"},
]

cleaned_customers = []

for customer in customers:
    if customer['email'] is None:
        email = "missing email"
    else:
        email = customer['email'].strip().lower()
    clean_customer = {
    'customer_id' : customer['customer_id'],
    'name' : customer['name'].strip(),
    'country' : customer['country'].strip().upper(),
    'email': email
     }
    cleaned_customers.append(clean_customer)

print(cleaned_customers)
```
## Zadanie 2
```python
orders = [
    {"order_id": 1001, "customer_id": 1, "amount": 120, "status": "paid"},
    {"order_id": 1002, "customer_id": 2, "amount": 80, "status": "cancelled"},
    {"order_id": 1003, "customer_id": 1, "amount": 200, "status": "paid"},
]
paid_revenue = 0

for order in orders:
    if order['status'] == 'paid':
        paid_revenue += order['amount']

print(paid_revenue)
```
## Zadanie 3
```python
def get_customer_orders(customer_id: int, orders: list[dict]) -> list[dict]:
    customer_orders = []
    for order in orders:
        if customer_id == order['customer_id']:
            customer_orders.append(order)
    return customer_orders
print(get_customer_orders(1, orders))
```
## Zadanie 4
```python

```
