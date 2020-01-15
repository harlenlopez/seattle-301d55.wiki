For this discussion I will be discussing SQLBolt. Structured Query Language (SQL) allows users of every  skill level to easily manipulate and transform data. Data from the database can be retrieved by using SELECT . it is not necessary to capitalize the clauses but it will help you see where the SQL is located. Below is an example of the select clause from https://sqlbolt.com/lesson/select_queries_introduction.
SELECT column, another_column, …
FROM mytable;
To search through a large list we can select just the sections we want by using the WHERE clause. This will make it more efficient searching through data if you have anything of significant size.  An example of this would look like this example from https://sqlbolt.com/lesson/select_queries_with_constraints
SELECT column, another_column, …
FROM mytable
WHERE condition
    AND/OR another_condition
    AND/OR …;
When looking through your data it may be unique but the stuff inside may not be, this can cause issues when searching through it. To minimize this, we can use DISTINCT keyword. Below you can see an example from https://sqlbolt.com/lesson/filtering_sorting_query_results
SELECT DISTINCT column, another_column, …
FROM mytable
WHERE condition(s);
