**1. create an empty dictionary**
```
d = {'l':2, 'b':3}
```
**2. print keys and values of a dictionary**
```
for key, value in dictionary.items():
    print(key, value)
```

**3. convert a dictionary to a pandas dataframe**
```
df = pandas.DataFrame.from_dict(dictionary, orient='index)
df.to_csv("FileName.csv", index=True)
```

**4. get a value from a dictionary based on the key**
```
x = dictionary.get['key']
```

**5. return a list of dictionary keys**
```
dictionary.keys()
```
**6. return a list of dictionary values**
```
dictionary.values()
```

**7. looping through keys and values**
```
for key, value in dictionary.items():
     pint(key, values)
```