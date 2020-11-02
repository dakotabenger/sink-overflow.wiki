# Users
|column name	|data type	|details|
|---------------|---------------|--------|
|id	|integer	|not null, primary key|
|username	|string	|not null, indexed, unique|
|email	|string	|not null, indexed, unique|
|hashedPassword	|string	|not null|
|createdAt	|datetime	|not null|
|updatedAt	|datetime	|not null|

* unique index on username
* unique index on email
* User has many  
 questions  
 answers  
 comments  
 votes  

# Questions
|column name	|data type	|details|
|---------------|---------------|--------|
|id	|integer	|not null, primary key|
|title| text| not null|
|content| text| not null|
|userId|integer	|not null, foreign key|

* Questions belong to user  
* Questions have many  
answer    
votes    

# Answers
|column name	|data type	|details|
|---------------|---------------|--------|
|id	|integer	|not null, primary key|
|content| text| not null|
|userId|integer	|not null, foreign key|
|questionId|integer|not null, foreign key|

* Answer belongs to     
question    
user    
* Answer has many     
votes    
comments    

# Comments
|column name	|data type	|details|
|---------------|---------------|--------|
|id	|integer	|not null, primary key|
|comment| text| not null|
|userId|integer	|not null, foreign key|
|answerId|integer|not null, foreign key|

Comment belongs to     
user     
answer     

# Votes
|column name	|data type	|details|
|---------------|---------------|--------|
|id	|integer	|not null, primary key|
|isDownVote| boolean| |
|userId|integer	|not null, foreign key|
|answerId|integer|not null, foreign key|
|questionId|integer|not null, foreign key|

Vote belongs to     
answer     
question     
user     
