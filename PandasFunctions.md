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
pd.concat(dataframeList)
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
df = pandas.DataFrame(columns = ['a','b','c'])
```

