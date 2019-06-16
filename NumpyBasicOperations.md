#Arrays
array shape: array(rows, columns, levels) = array(axis 0, axis 1, axis x), axis z denotes 3D array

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

**6. create a mask using integer condition**
```
np.ma.masked_where(condition,  numpyArray, copy = True)
condition = numpyArray == "value"
numpyArray = array to mask
copy = boolean, True- create a copy in the result, False- modifies the array and returns the view 
```

**7. create a mask using integer condition**
```
np.ma.masked_where(condition,  numpyArray, copy = True)
condition = numpyArray == "value"
numpyArray = array to mask
copy = boolean, True- create a copy in the result, False- modifies the array and returns the view 
```

**8. create a mask using float condition**
```
np.ma.masked_values(numpyArray, value, copy= True)
value = masking value (float)
numpyArray = array to mask
copy = boolean, True- create a copy in the result, False- modifies the array and returns the view 
```