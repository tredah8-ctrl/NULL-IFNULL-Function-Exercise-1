SQL NULL,IFNULL Functions EXERCISE

NULL

The NULL value represents missing or unknown data in a database. It is commonly used to identify incomplete records and requires special handling in SQL queries
IFNULL()

The IFNULL() function replaces NULL values with a specified value. It is useful for cleaning data and ensuring that calculations or reports do not return blank results..

EXAMPLE
SELECT
    review_id,
    product_id,
    IFNULL(comment, 'No Comment') AS comment_display,
    IFNULL(rating, 0) AS rating_display
FROM Reviews;  

SELECT
review_id,
product_id,
comment,
rating
FROM Reviews
WHERE comment IS NOT  NULL;

