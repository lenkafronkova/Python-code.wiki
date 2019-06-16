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

**3. list unique names in a dataframe**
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


