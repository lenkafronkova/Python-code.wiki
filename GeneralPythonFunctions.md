# Basic functions:
**type()**- returns the data type

![image](https://user-images.githubusercontent.com/23084713/59437267-8769bf80-8df1-11e9-89b2-3c3dada2e0de.png)

**glob()**- lists data pointed to a path
```
data = glob.glob("path\*.dbf")
```
**split()**- splits a character on a symbol
```
characterVariable.split(".")
```
**os functions**
```
#change directory
import os
os.chdir=('folder')
```
```
#create a new directory
directory = 'path'
if not os.path.exists(directory):
       os.makedirs(directory)
```
```
#extract filename from os pathname
str.split(os.path.basename('path'),'.')[0]
```
**change string to lower case**
```
x = 'z'
x.lower()
```
**split a character on a symbol**
```
characterVariable.split(".")
```



# Iterations:

**zip()**- iteration over two or more lists in parallel:

![image](https://user-images.githubusercontent.com/23084713/59429058-34870c80-8ddf-11e9-852b-f09343e4a857.png)

**enumerate()**- iteration over indices or items in a list:

![image](https://user-images.githubusercontent.com/23084713/59429355-eaeaf180-8ddf-11e9-92bb-03d02db80ac9.png)

**zip() and enumerate()**- use both functions together:

![image](https://user-images.githubusercontent.com/23084713/59429725-a7dd4e00-8de0-11e9-9bd5-c7106da74061.png)

**loop through a list starting with a specific value(in this case 1)**
```
names = ["0", "1", "2"]
for z in range(1, len(names)):
         print(z)
```
# Lists

**keep elements of a list between index 0-9, the rest of them are deleted**
```
del list[-0:9]
```

** read every line of a csv s a list**
```
with open('csvFile', 'v') as p:
         d = list(csv.reader(p))
```

**get an item from a list of lists (list 1, item1)**
```
list[1][1]
```
**insert a list of values to a specific row index**
```
dataFrame.loc[i] = list








