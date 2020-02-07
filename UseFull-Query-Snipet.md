
**Point 1:**

Use of USING keyword during the join its replacement of  ON lefttable.id = righttable.id 
```mysql
SELECT id,t2.id as s
FROM t1
inner join t2 using (id)
```
Note in the above example it shows join the table using Id column in both tables
***


**Point 2:**

Display create table statement for existing table
```mysql
SHOW CREATE TABLE pivo
```
OutPut
--------
| Table | Create Table                                                                                                                                                                                                                                                                                                                                                       |
|-------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| pivo  | CREATE TABLE `pivo` (,`id` int(11) NOT NULL AUTO_INCREMENT,,`name` varchar(25) COLLATE utf8mb4_general_ci NOT NULL,,`block` varchar(25) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NOT NULL,,`Value` varchar(25) COLLATE utf8mb4_general_ci NOT NULL,,PRIMARY KEY (`id`) ) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci |