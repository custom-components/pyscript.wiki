# Lambas and converters

Sometimes, we use functions with Voluptuous to convert variables into other types or mutate them in some way.

Here's a trivial example:

```python
SCHEMA = vol.Schema(
  vol.All(
    str,
    lambda x: "XXX " + x + " XXX"
  )
)

result = SCHEMA("abc")
print(result) # Does NOT return "XXX abc XXX"
```

This, however, doesn't work with Pyscript. This is because of the way pyscript wraps your script code in various functions and classes in order to work its magic. 

This doesn't work either:

```python
def addsomexes(x):
  return "XXX " + x " XXX"

SCHEMA = vol.Schema(
  vol.All(
    str,
    addsomexes
  )
)

result = SCHEMA("abc")
print(result) # Does NOT return "XXX abc XXX"
```

But there is a way to work around this: Use a Class!

```python

class AddSomeXes()
  def __call__(self, x):
    return "XXX " + x + " XXX"

SCHEMA = vol.Schema(
  vol.All(
    str,
    AddSomeXes()
  )
)

result = SCHEMA("abc")
print(result) # "XXX abc XXX"
```