**1. convert pandas dataframe to an array based on a column**
```
np.array(dataframe["columnName"])
```

**2. stack arrays/create a 3D array**
```
np.dstack((listOfArrays))
```
**3. element-wise (axis=2-3rd dimension) percentile on a stacked array**
```
np.percentile(a= stackedArray, q=97.5, axis=2)
```
**4. element-wise (axis=2-3rd dimension) percentile on a stacked array ignoring NANs**
```
np.nanpercentile(a= stackedArray, q=97.5, axis=2)
```
**5. numpy array mask**
```
ar = numpyArray.ma.masked_where(array == 0)
ar.mask
ar.data
```