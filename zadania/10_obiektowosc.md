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

```
