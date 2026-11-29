## zadania do napisania kodem z teorii
```python
order_ids = [order['order_id'] for order in orders]
print(order_ids)
```
```python
high_value_orders =  [
    order['order_id']
    for order in orders
    if order['status'] == 'paid' and order['amount'] >= 100
]
print(high_value_orders)
```
```python
countries = {
    order['country'].strip().upper()
    for order in orders
    if order['country'] is not None
}
print(countries)
```
```python
id_dict = {order['order_id']: order['amount']
           for order in orders
            if order['status'] == 'paid'
}
print(id_dict)
```
```python
paid_orders = [
    {'order_id': order['order_id'], 'is_paid': order['status'] == 'paid'}
               for order in orders
    ]
print(paid_orders)
```
