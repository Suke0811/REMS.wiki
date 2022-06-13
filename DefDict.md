DefDict is an extension of a dictionary, but with definitions + typing like in TypedDict.

Key differences are:
* Many options to set the values
* Many ways to output values
* Filter out based on a subset of keys
* Convert compatible definitions to its own definitions
* Object-oriented structure and native nested DefDict handling


# Set values
```python
d = DefDict(dict(x=float,y=float,z=float))
# set value
d.set({'x': 1, 'y':2, 'z':3})
# or you can use equality, but not recommended to avoid typos (missing .data, i.e.) 
d.data = {'x': 1, 'y':2,'z':3}
# you can use tuple, list, ndarray, or just single value
d.set(('x',1))
d.set([1,2,3])          # positional assignment
d.set(np.array[1,2,3])  # positional assignment
d.set(1)                # positional assignment
# you can do like normal dict
d['x'] = 1
```

# Get values:
```python
d = DefDict(dict(x=float,y=float,z=float))  # this will enforce all values are float. Simply float(value) will be called at this moment.
d.set({'x': 1, 'y':2, 'z':3})

d.get() -> {'x': 1, 'y':2, 'z':3}
d.data() -> {'x': 1, 'y':2, 'z':3}
d.list() -> [1,2,3]
d.ndarray()  -> ndarray([1,2,3])
d.ndtall()  -> ndarray([[1],[2],[3]]) #tall vector
d.ndsquare   -> return square matrix if possible
d.ndarray((1,3))  -> reshaped ndarray

# You can do like normal dict
d['x'] -> 1

# Keys
d.list_keys()  -> ['x', 'y','z']

# you can use DefDict as if it is just a dictionary
d.values()
d.keys()
d.items()
d.update()      # same behavior as set()
d.setdefault()  # same behavior as set()
d.clear()       # also clear definitions
d.pop()         # re-initialize given key
d.popitem()     # re-initialize given key
```

# Print
You can see the contents by simply doing
```python
print(d) -> {'x': 1, 'y':2, 'z':3}
```

# Object-oriented: Prefixing/Suffixing and nested DefDict
## Prefixing
You want keys to be descriptive and using numbers as a key is not so great. So you can prefix the keys like
```python
print(d_j)  -> {'j.0': 1, 'j.1': 2,'j.2': 3}       # joint 0, 1, 2
# or 
print(d_ID) -> {'ID.11': 1, 'ID.12': 2,'ID.13': 3}    # Motor ID 11, 12,  13
```
But this is difficult to use because you always need to create a key. This is why DefDict has prefixing:
```python
d_j = DefDict({'j.0': 1, 'j.1': 2,'j.2': 3}, prefixes=j)
d_j.j() = {'0': 1, '1': 2,'2': 3}
# or you can specify a sub set of them
d_j.j([1,2]) = {'1': 2,'2': 3}
d_j.j(1) = {'1': 2}
```

```python
d_ID = DefDict({'ID.11': 1, 'ID.12': 2,'ID.13': 3}, prefixes=[ID]) # you can hand over list of prefixes
d_ID.ID() = {'11': 1, '12': 2,'13': 3}
# or you can specify a sub set of them
d_ID.ID([11,12]) = {'11': 2,'12': 3}
d_ID.ID(11) = {'11': 2}
```

## Suffixing
A similar thing is possible for the key itself
```python
d = DefDict({'pos': 1, 'vel':2, 'acc':3}, suffixes=['pos', 'vel', 'acc'])
d.pos -> 1
d.vel -> 2
d.acc -> 3
```
But this is more useful when DefDict is nested

## Nested DefDict
You can nest DefDict, but you can easily get or set the values using prefixing and suffixing:


