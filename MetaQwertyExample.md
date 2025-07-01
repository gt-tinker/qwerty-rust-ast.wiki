This page shows an example of expanding metaQwerty to Qwerty. The "steps" shown
here are arbitrary and just for the purposes of explanation.

MetaQwerty AST:

```python @qpu[[N]] def grover_iter(q: qubit[N]) -> qubit[N]: return (q |
oracle.sign | 'p'**N >> -'p'**N)

@qpu[[N]]
def kernel() -> bit[N]:
  return (
    'p'**N | (grover_iter
              for i in range(num_iter))
           | ({'0','1'}**N).measure])
```

(`num_iter` is some Python `int` variable and `oracle` is a classical function.)

Expands to... (`num_iter=3` and `N=4`)

Step 1: replace all dimension variables:

```python
@qpu
def grover_iter(q: qubit[4]) -> qubit[4]:
  return (q | oracle.sign
            | 'p'**4 >> -'p'**4)

@qpu
def kernel() -> bit[4]:
  return (
    'p'**4 | (grover_iter
              for i in range(3))
           | measure**4])
```

Step 2: expand macros (one round):

```python
@qpu
def grover_iter(q: qubit[4]) -> qubit[4]:
  return (q | oracle.sign
            | ('0' + '1')**4 >> -('0' + '1')**4)

@qpu
def kernel() -> bit[4]:
  return (
    ('0' + '1')**4 | (grover_iter for i in range(3))
                   | std.measure**4])
```

Step 3: expand macros (second round):

```python
@qpu
def grover_iter(q: qubit[4]) -> qubit[4]:
  return (q | oracle.sign
            | ('0' + '1')**4 >> -('0' + '1')**4)

@qpu
def kernel() -> bit[4]:
  return (
    ('0' + '1')**4 | (grover_iter for i in range(3))
                   | {'0','1'}.measure**4])
```

Step 4: expand repeat constructs/exponentiations (third round), producing a
Qwerty AST:

```python
@qpu
def grover_iter(q: qubit[4]) -> qubit[4]:
  return (q | oracle.sign
            | ('0' + '1')*('0' + '1')*('0' + '1')*('0' + '1')
              >> -('0' + '1')*('0' + '1')*('0' + '1')*('0' + '1'))

@qpu
def kernel() -> bit[4]:
  return (
    ('0' + '1')*('0' + '1')*('0' + '1')*('0' + '1')
    | grover_iter | grover_iter | grover_iter
    | {'0','1'}.measure * {'0','1'}.measure * {'0','1'}.measure * {'0','1'}.measure])
```
