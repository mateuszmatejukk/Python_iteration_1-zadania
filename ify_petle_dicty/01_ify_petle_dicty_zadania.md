## Zadanie 1
```python
orders = [
    {"id": 1, "status": " PAID ", "amount": "120,50", "country": " pl "},
    {"id": 2, "status": "pending", "amount": "80.00", "country": "DE"},
    {"id": 3, "status": "paid", "amount": "0", "country": None},
    {"id": 4, "status": "paid", "amount": None},
]


def clean_country(country: str | None) -> str:
    if country is None or country.strip() == '':
        return 'UNKNOWN'
    return country.strip().upper()


def clean_order(order: dict) -> dict | None:
    cleaned_status = order['status'].strip().lower()
    amount_as_str = order.get('amount')
    if (
            cleaned_status not in {'paid', 'pending', 'cancelled'}
            or amount_as_str is None
            or amount_as_str.strip() == ""
    ):
        return None

    return {
        'id': order['id'],
        'status': cleaned_status,
        'country': clean_country(order.get('country')),
        'amount': float(amount_as_str.strip().replace(',', '.'))
    }


def group_by_country(orders: list) -> dict:
    summary = {}

    for order in orders:
        if order["status"] == "paid":
            country = order["country"]

            if country not in summary:
                summary[country] = {"orders_count": 0, "total_amount": 0.0}

            summary[country]["orders_count"] += 1
            summary[country]["total_amount"] += order["amount"]
    return summary


def clean_orders(orders: list) -> list:
    cleaned_orders = []
    rejected_ids = []
    paid_by_country = {}
    for order in orders:
        cleaned_order = clean_order(order)

        if cleaned_order is None:
            rejected_ids.append(order['id'])
        else:
            cleaned_orders.append(cleaned_order)

    paid_by_country = group_by_country(cleaned_orders)

    return cleaned_orders, rejected_ids, paid_by_country


cleaned_orders = clean_orders(orders)
print(cleaned_orders)
```
