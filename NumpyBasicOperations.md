**1. change array data type**
```
newArray = numpyArray.astype(int)
```

**2. change NA values to 0**
```
where_NAN = np.isnan(numpyArray)
numpyArray[where_NAN]=0
``` 

**3. calculate mean of a numpy array excluding NAs**
```
meanValue = numpyArray[~np.isnan(numpyArray)].mean()
```

**4. find unique values in an array**
```
np.unique(numpyArray, return_counts= True)
```

**5. loop through an array and applygin a condition**
```
for i in np.nditer(numpyArray, op_flags=['readwrite']):
if i ==2:
i[...] = i/2
```