**Question 1- What is the difference between Primary Key and Unique Key?**
<details><summary>Answer</summary>
<p>Both Primary and Unique Key is implemented for Uniqueness of the column. Primary Key creates a clustered index of column where as an Unique creates unclustered index of column. Moreover, Primary Key doesn’t allow NULL value, however Unique Key does allows one NULL value.</p>
</details>

***

**Question 2- How to store picture file in the database. What Object type is used?**
<details><summary>Answer</summary>
<p>Storing Pictures in a database is a bad idea. To store picture in a database Object Type ‘Blob’ is recommended.</p>
</details>

***

**Question 3- What is Data Warehousing?**
<details><summary>Answer</summary>
<p>A Data Warehousing generally refereed as Enterprise Data Warehousing is a central Data repository, created using different Data Sources.</p>
</details>

***
**Question 4- What are indexes in a Database. What are the types of indexes??**
<details><summary>Answer</summary>
<p> Indexes are the quick references for fast data retrieval of data from a database. There are two different kinds of indexes.

### Clustered Index
Only one per table.
Faster to read than non clustered as data is physically stored in index order.
### Non­clustered Index
Can be used many times per table.
Quicker for insert and update operations than a clustered index..</p>
</details>

***