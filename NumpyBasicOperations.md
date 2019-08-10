# Arrays
* array is a structure that stores values of the same data type, it can have N dimensions
* vector is a 1 dimensional array
* matrix is a 2 dimensional array
* array shape: numpyArray(rows=axis 0, columns= axis 1, levels= axis 2)  axis 2 denotes 3D array dimension

```
x1 = np.random.randint(5, size=6) # One-dimensional array
x2 = np.random.randint(5, size(3, 4)) # Two-dimensional array, 3 rows and 4 columns)
x3 = np.random.randint(5, size(3, 4, 5)) # Three-dimensional array

numpyArray.shape - the size of each dimension
numpyArray.ndim - the number of dimensions
numpyArray.size - the total size of the array
numpyArray.dtype - returns the type of the array (e.g int64)
```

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

**5. loop through an array and apply a condition**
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

**9.remove the last element from an array**
```
array = numpyArray.pop()
```

**10. remove values based on index**
```
np. delete(numpyArray, index0)
```

**11. return dimensions of an array**
```
numpyArray.shape()
#returns (rows, columns)
```
**12. convert 2D array to 1D array**
```
numpyArray.ravel()
```
**13. reshape an array**
```
numpy.reshape(oldNumpyArray, (rows cols))
```
**14. element wise operations on an array**
```
array = numpyArray\2
```