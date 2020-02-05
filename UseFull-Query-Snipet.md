
**Point 1:**

Use of USING keyword during the join its replacement of  ON lefttable.id = righttable.id 
```mysql
SELECT id,t2.id as s
FROM t1
inner join t2 using (id)
```
Note in the above example it shows join the table using Id column in both tables
***

