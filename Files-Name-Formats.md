## Here is explained how to read file's names created by bkSQL

### XML:

XML files are stored in bkSQL's APPDATA folder, with the current name format:

**task_**[database name]**_**[year]**-**[month]**-**[day]**_**[hour]**-**[minute]**-**[second]**.xml**

E.G. **task_mydb_2019-01-01_12-30-30.xml**

<br/>

### EXE:

EXE files are stored in bkSQL's APPDATA folder, with the current name format:

[database name]**_**[year]**-**[month]**-**[day]**_**[hour]**-**[minute]**-**[second]**.exe**

E.G. **mydb_2019-01-01_12-30-30.exe**

<br/>

### SQL:

SQL files are backup results. They're stored on the specified Save Location, with the current name format:

[year][month][day]**-**[hour][minute][second]**.sql**

E.G. **20190101-123030.sql**