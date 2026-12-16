## Zadanie 1
```python
class Customer:
    def __init__(self, customer_id: int, name: str, country: str = 'UNKNOWN') -> None:
        if type(customer_id) is not int:
            raise TypeError('ID must be int, not bool')
        if customer_id <= 0:
            raise ValueError('ID must be positive!')
        if not isinstance(name, str):
            raise TypeError('Name must be string!')
        normalized_name = name.strip()
        if normalized_name == "":
            raise ValueError('Name cannot be empty!')
        if not isinstance(country, str):
            raise TypeError('Country must be string!')
        self.customer_id = customer_id
        self.name = normalized_name
        self.country = country.strip().upper() or 'UNKNOWN'

    def __repr__(self):
        return  f'Customer(customer_id ={self.customer_id}, name ={self.name!r}, country ={self.country!r})'

    def is_core_market(self) -> bool:
        if self.country in {'PL','DE'}:
            return True
        else:
            return False

customer = Customer(1001, 'Jan', ' pl ')
customer2 = Customer(1002, 'Antoine', ' fr ')
print(customer)
print(customer2)
print(customer.is_core_market())
print(customer2.is_core_market())

customer.country = 'DE'
print(customer)
print(customer2)
```
## Zadanie 2
```python
from decimal import Decimal


class Product:
    def __init__(self, sku: str, unit_price: Decimal) -> None:
        if not isinstance(sku, str):
            raise TypeError('SKU must be string!')
        normalized_sku = sku.strip().upper()
        if normalized_sku == "":
            raise ValueError('SKU cannot be empty!')
        if not isinstance(unit_price, Decimal):
            raise TypeError('Unit price must be Decimal!')
        if not unit_price.is_finite() or unit_price < 0:
            raise ValueError('Unit price must be finite and non negative!')
        self.sku = normalized_sku
        self.unit_price = unit_price


    def line_value(self, quantity: int) -> Decimal:
        if type(quantity) is not int:
            raise TypeError('Quantity must be int, not bool')
        if quantity <= 0:
            raise ValueError('Quantity must be positive')
        return quantity * self.unit_price


    def __repr__(self) -> str:
        return f'Product(sku={self.sku!r},unit_price={self.unit_price})'

product = Product('SQL',Decimal('49.90'))
print(product)
print(product.line_value(2))
product2 = Product('Python',Decimal('0'))
print(product2)
print(product2.line_value(2))
try:
    product3 = Product('PySpark',Decimal('-29.99'))
    print(product3)
except(ValueError) as e:
    print(e)
try:
    print(product.line_value(True))
except(TypeError) as e:
    print(e)
```
## Zadanie 3
```python
from decimal import Decimal


class PaymentOrder:
    def __init__(self, order_id: int, amount: Decimal, status: str) -> None:
        if type(order_id) is not int:
            raise TypeError('Order id must be int, not bool')
        if order_id <= 0:
            raise ValueError('Order id must be positive')
        if not isinstance(amount, Decimal):
            raise TypeError('Amount must be Decimal type')
        if not amount.is_finite() or amount < 0:
            raise ValueError('Amount must be finite and non-negative')
        if not isinstance(status, str):
            raise TypeError('Status must be string!')
        normalized_status = status.strip().lower()
        if normalized_status not in {'paid', 'pending', 'cancelled'}:
            raise ValueError('Unsupported status')
        self.order_id = order_id
        self.amount = amount
        self.status = normalized_status

    def is_paid(self) -> bool:
        return self.status == 'paid'

    def mark_paid(self) -> None:
        if self.status == 'cancelled':
            raise ValueError('Cancelled order cannot be paid')
        self.status = 'paid'

order = PaymentOrder(1001, Decimal('300'), 'pending')
print(order.is_paid())
order.mark_paid()
print(order.is_paid())
print(order.status)

print(order.mark_paid())
print(order.status)

cancelled_order = PaymentOrder(1002, Decimal('500'), 'cancelled')
try:
    cancelled_order.mark_paid()
except ValueError as e:
    print(e)
print(cancelled_order.status)
```
## Zadanie 4
```python
class PaymentBatch:
    def __init__(self, source: str) -> None:
        if not isinstance(source, str):
            raise TypeError('Source must be string!')
        self.source = source
        self.orders = []


    def add(self,order: PaymentOrder) -> None:
        if not isinstance(order, PaymentOrder):
            raise TypeError('Order must be from payment order!')
        self.orders.append(order)

    def paid_revenue(self) -> Decimal:
        total_amount = Decimal('0')
        for order in self.orders:
            if order.is_paid() is True:
                total_amount += order.amount
        return total_amount
```
## Zadanie 5
