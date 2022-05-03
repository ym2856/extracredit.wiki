
* ym2856 Yue Ma
  * wrote the template 
* sw3509 Shuo Wang

## SQL Window Function

### The Problem and Solution

* Explain the problem that it solves.
* How does the technology solve the problem?
* What are the alternatives, and what are the pros and cons of the technology compared with alternatives?  (what makes it unique?)
* How it relates to topics from 4111

Remember, the more detailed and thorough you contrast the technology with the topics in class the better.
We've discussed the relational model, constraints, SQL features, transactions, query execution and optimization, and recovery.   Pick a subset of topics to really dive deep and compare and contrast the similarities and differences between our discussion in class and the technology.

### Tutorial

 * What is Window Function?

The window function is also known as OLAP function. This is an easy-to-understand name to give you a visual impression. OLAP is abbreviated form for OnLine Analytical Processing, which means real-time analytical processing of database data, for example, market analysis, creating financial statements, creating plans, and other routine business tasks.

 * Basic syntax of window functions

```
<window function> over (partition by (Column names for grouping) order by (Column name for sorting))
```

 * Rank Function: rank()

The RANK() function is a Window function that assigns a ranking to each row in a partition of the result set.
Rows in the partition with the same value will receive the same rank. The rank of the first row in the partition is 1. The RANK() function adds the number of bound rows to the bound rank to calculate the rank of the next row, so the ranks may not be consecutive.


```
RANK() OVER (
    [PARTITION BY partition_expression, ... ]
    ORDER BY sort_expression [ASC | DESC], ...
```
The PARTITION BY clause divides the rows of the result set partition to which the function is applied. The ORDER BY clause specifies the logical sorting order of the rows in each partition to which the function is applied.


 * dense_rank()

DENSE_RANK() assigns a ranking to each row in the partition of the result set. Unlike the RANK() function, the DENSE_RANK() function returns consecutive ranking values. If the rows in each partition have the same value, they will receive the same ranking.

```
DENSE_RANK() OVER (
    [PARTITION BY partition_expression, ... ]
    ORDER BY sort_expression [ASC | DESC], ...
```
The DENSE_RANK() function is applied to the rows of each partition defined by the PARTITION BY clause in the specified order defined by the ORDER BY clause. It resets the rank when partition boundaries are divided.
The PARTITION BY clause is optional. If it is omitted, the function will treat the entire result set as a single partition.

 * ROW_NUMBER()

ROW_NUMBER() assigns a consecutive integer to each row in the partition of the result set. The line number starts with the line number of the first line in each partition.

```
ROW_NUMBER() OVER (
    [PARTITION BY partition_expression, ... ]
    ORDER BY sort_expression [ASC | DESC], ...
)
```
In the above syntax, the
PARTITION BY clause divides the result set into partitions. The ROW_NUMBER() function is applied to each partition separately and reinitializes the row number of each partition.The PARTITION BY clause is optional. If not specified, the ROW_NUMBER() function treats the entire result set as a single partition.The ORDER BY clause defines the logical order of the rows in each partition of the result set. The ORDER BY clause is required because the ROW_NUMBER() function is order-sensitive.


 * NTILE()

NTILE() assigns the rows of an ordered partition to a specified number of roughly equal groups or buckets. It assigns a bucket number to each group, starting with one. For each row in a group, the NTILE() function assigns a bucket number that indicates the group to which the row belongs.

```
NTILE(buckets) OVER (
    [PARTITION BY partition_expression, ... ]
    ORDER BY sort_expression [ASC | DESC], ...
)
```
buckets - The number of buckets into which the rows are divided. A storage bucket can be an expression or a subquery whose calculation results in a positive integer. It cannot be a window function. the PARTITION BY clause assigns the rows of the result set to the partition to which the NTILE() function is applied. the ORDER BY clause specifies the logical order of the rows in each partition to which NTILE() is applied.







* 不知道要不要写
专用窗口函数：rank、dense_rank、row_number 等
聚合函数：sum、avg、count、max、min


#### Example

Construct and describe a compelling example for the technology that is motivated by one member's project 1 application.  The example and tutorial must be original.

#### Tutorial

Write a short tutorial on how to use the technology to solve the example.  It may help to link to a working example (github repo or colab notebook), or a Loom tutorial video.