**create an empty dictionary**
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