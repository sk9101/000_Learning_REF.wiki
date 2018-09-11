Houdini Python functions

```python
evalAsParm()
evalAsRamp()

#loop a fixed number of times
for i in range(10):
  print i
 
#accessing a key value pair
for key, val in dict.items():
  print(key, ": ", val)
```

Running python expression with hscript

`pythonexprs( split_cmd );`