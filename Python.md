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

Random python things
```python

#covert an int into a string
num = 13
address = str(13) + " Boulevard"

#format method - kinda like printf in C++ 
print("The kid has {} ice creams".format(12))

new_string = "This is a string"
new_string.split()
```