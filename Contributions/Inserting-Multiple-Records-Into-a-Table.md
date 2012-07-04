[[Category:Library::Database]]
[[Category:Contributions::Libraries::Database]]

Inserting multiple records into a database table at once is something that is not currently handled by CodeIgniter's database methods.

In the event that many records need to be inserted into a table, a significant performance increase can be gained by executing a large query with multiple rows being inserted instead inserting rows in individual queries. 

This article will document an extension of the CodeIgniter model with methods that allow for efficient insertion of data upwards of 1,000 rows.

-- Stub --