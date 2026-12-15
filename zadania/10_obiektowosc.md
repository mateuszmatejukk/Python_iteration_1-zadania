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
