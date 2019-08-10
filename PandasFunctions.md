**1. add a new column to pandas dataframe**
```
df["new_column"] = value
```

**2. mean, min, max of a data frame column**
```
df["column"].max()
df["column"].min()
df["column"].mean()
```

**3. list unique column names**
```
df.name.unique()
```

**4. subset pandas dataframe**
```
df[df.variable == 0]
```

**5. concatenate dataframes in a list**
```
pandas.concat(dataframeList)
```

**6. save pandas df to a csv**
```
df.to_csv("path"+"FileName.csv", sep=",")
```

**7. change a specific column name**
```
df.rename(columns={"oldName":"newName"})
```

**8. list unique values from a column**
```
df["column"].unique()
```

**9. merge 2 dataframes based on a column**
```
df = pd.merge(df1, df2, on = "column")
```

**10. copy index to a new column**
```
df["new_column"] = df.index
```

**11. pivot dataframe**
```
df = df1.pivot(index = "columnName", columns = "columnName", values = "value")
```

**12. create a new dataframe with specific column names**
```
df = pandas.DataFrame(columns = [listNameCharacters], index=[indexList])
df = pandas.DataFrame(np.random.randn(10,2), columns = ["l", "m"])
```

**13. subset pandas dataframe**
```
df = df[df['columnName'] == 'x']
```

**14. create a new value based on a different value from a column**
```
dictionary = {1:100, 2:200}
df['newColumn'].map(dictionary)
```

**15. subset pandas dataframe based on specific row characters**
```
l = ['x', 'b']
subset = df.loc[df["column"].isin(l)]

#df.loc - based on characters
```

**16. subsetting pandas dataframes with loc and iloc**
```
l = ['x', 'b']
subset = df.loc[df["column"].isin(l)]

#loc - gets rows (or columns) with particular labels from the index
#iloc - gets rows (or columns) at particular positions in the index (so it only takes integers)
#iloc[row selection, column selection] OR iloc[:, 2] (all rows, first 3 columns)
```
**17. read csv as a pandas dataframe and skip rows**
```
pandas.read_csv("path.csv", skiprows=1)
```

**18.add a column which is the sum of row (0) and column (1) axis
```
df.sum(axis=1, skipna = True)
df['sum'] = df[df.column].sum(axis=1, skipna = True)
df['avg'] = df['sum'] / len(df.column)-1
```
**19.get names of pands df columns
```
list(df.columns.values)
```
**20. convert pandas column to a list**
```
x = df.['column'].tolist()
```
**21. calculate difference with the previous column**
```
df['difference']=df.diff(axis=1)
```
**22.difference between row 1 and the next row**
```
df[difference'] = df['columnName'].diff()
df['difference'] = df['A']-df['A'].shift(-1)
```
**23. subset pandas dataframe based on list values**
```
df[df['columnName'].isin([3,6])
```
