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

We assume the following:
1. `num_iter` is some Python `int` variable
2. `oracle` is a classical function
3. `num_iter=3` and `N=4`

The remainder of this page shows how the metaQwerty code above is expanded to
Qwerty code.

Step 1: Replace all dimension variables:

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

Step 2: Expand macros:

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

Step 3: Expand more macros:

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

Step 4: Expand repeat constructs/exponentiations, producing a Qwerty AST:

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
