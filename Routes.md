|	Verb	Path	|	Meaning	|
|	GET	/	|	Get an HTML-based list of all questions	|
|	GET	/questions/13	|	See the details of question with id of 13	|
|	GET	/questions/new	|	Show a form to create a new quesiton	|
|	POST	/questions/	|	Create a new question	|
|	GET	/questions/13/edit	|	Show the edit form for your question with the id of 13	|
|	POST	/questions/13	|	Update the question with the submitted details	|
|	POST	/questions/13/delete	|	Deletes a question with the id of 13	|
|	GET	/users/22/questions	|	Gets an HTML based list of questions for user with id of 22	|
|			|		|
|			|		|
|	GET	/questions/13/answers	|	Get an HTML-based list of all the answers for question 13	|
|	GET	/questions/13/answers/new	|	Shows a form to create a new answer for question with id 13.	|
|	POST	/questions/13/answers	|	Creates a new answer for question 13	|
|	GET	/questions/13/answers/1/edit	|	Shows a form to edit your answer for question 13.	|
|	POST	/questions/13/answers/1	|	Update the answer with the submitted details.	|
|	POST	/questions/13/answers/1/delete	|	Deletes the answer with the id of 1 on the question with the id of 13.	|
|	GET	/users/22/answers	|	Gets an HTML based list of answers for user with id of 22	|
|			|		|
|			|		|
|			|		|
|	GET	/questions/12/answers/13/comments	|	Get an HTML-based list of all the comments for answer with id 13 on question with id of 12.	|
|	GET	/questions/13/answers/12/comments/new	|	Shows a form to create a new comment for answer with id 12 on question with id of 13.	|
|	POST	/questions/13/answers/12/comments	|	Creates a new comment for answer 12 on question 13	|
|	GET	/questions/13/answers/12/comments/1/edit	|	Shows a form to edit your comment for answer 12 on question 13.	|
|	POST	/questions/13/answers/12/comments/1	|	Update the comment with the submitted details.	|
|	POST	/questions/13/answers/12/comments/1/delete	|	Deletes the comment with the id of 1 on the answer with the id of 12 on the question with id 13.	|
|			|		|
|			|		|
|	GET	/api/questions/12/votes	|	Get the vote count for question with id 12 (Upvote - Downvote)	|
|	POST	/api/questions/12/votes/	|	Add a vote to question with id 12	|
|	DELETE	/questions/12/votes/12	|	Deletes vote on question 12 with id of 12	|
|	PUT	/questions/12/votes/12	|	Edit the vote on question 12 with id of 12	|
|	GET	/users/22/votes	|	Gets an HTML based list of all upvoted questions	|
|			|		|
|			|		|
|	GET	/questions/12/answers/13/votes	|	Get the vote count for answer with id 13(Upvote - Downvote)	|
|	POST	/questions/13/answers/12/votes/	|	Add a vote to answer with id 12	|
|	DELETE	/questions/13/answers/12/votes/1/delete	|	Deletes vote on answer with id of 12	|
|	PUT	/questions/13/answers/12/votes/12	|	Edit the vote on answer 12 with id of 12	|

| Verb|   Path               | description|
| ----|----------------------|-------------|
| GET |/| Get an HTML-based list of all questions|
| GET |/questions/13|See the details of question with id of 13|
| GET |/questions/new|Show a form to create a new question|
| POST|/questions/|Create a new question|
| GET |/questions/13/edit|Show the edit form for your question with the id of 13|
| POST|/questions/13|Update the question with the submitted details|
| POST|/questions/13/delete|Deletes a question with the id of 13|
| GET |/users/22/questions   |Gets an HTML based list of questions for user with id of 22|

| Verb|   Path               | description|
|GET| /questions/13/answers|Get an HTML-based list of all the answers for question 13|
|GET|/questions/13/answers/new|Shows a form to create a new answer for question with id 13|
|POST|/questions/13/answers|Creates a new answer for question 13|
|GET|/questions/13/answers/1/edit|Shows a form to edit your answer for question 13|
|POST|/questions/13/answers/1|Update the answer with the submitted details|
|POST|/questions/13/answers/1/delete|Deletes the answer with the id of 1 on the question with the id of 13|
|GET|/users/22/answers|Gets an HTML based list of answers for user with id of 22



/	                              GET	Get an HTML-based list of all questions
/questions/13	                      GET	See the details of question with id of 13
/questions/new	                      GET	Show a form to create a new quesiton
/questions/	                      POST	Create a new question
/questions/13/edit	              GET	Show the edit form for your question with the id of 13
/questions/13	                      POST	Update the question with the submitted details
/questions/13/delete	              POST	Deletes a question with the id of 13
/users/22/questions	              GET	Gets an HTML based list of questions for user with id of 22
		
		
/questions/13/answers	              GET	Get an HTML-based list of all the answers for question 13
/questions/13/answers/new	      GET	Shows a form to create a new answer for question with id 13.
/questions/13/answers	              POST	Creates a new answer for question 13
/questions/13/answers/1/edit	      GET	Shows a form to edit your answer for question 13.
/questions/13/answers/1	              POST	Update the answer with the submitted details.
/questions/13/answers/1/delete	      POST	Deletes the answer with the id of 1 on the question with the id of 13.
/users/22/answers	              GET	Gets an HTML based list of answers for user with id of 22
		
		
		
/questions/12/answers/13/comments	      GET	Get an HTML-based list of all the comments for answer with id 13 on question with id of 12.
/questions/13/answers/12/comments/new	      GET	Shows a form to create a new comment for answer with id 12 on question with id of 13.
/questions/13/answers/12/comments	      POST	Creates a new comment for answer 12 on question 13
/questions/13/answers/12/comments/1/edit      GET	Shows a form to edit your comment for answer 12 on question 13.
/questions/13/answers/12/comments/1	      POST	Update the comment with the submitted details.
/questions/13/answers/12/comments/1/delete    POST	Deletes the comment with the id of 1 on the answer with the id of 12 on the question with id 13.
		
		
/api/questions/12/votes	        GET	Get the vote count for question with id 12 (Upvote - Downvote)
/api/questions/12/votes/	POST	Add a vote to question with id 12
/api/questions/12/votes/12	DELETE	Deletes vote on question 12 with id of 12
/api/questions/12/votes/12	PUT	Edit the vote on question 12 with id of 12
/api/users/22/votes	        GET	Gets an HTML based list of all upvoted questions
		
		
/api/questions/12/answers/13/votes	           GET	   Get the vote count for answer with id 13(Upvote - Downvote)
/api/questions/13/answers/12/votes/	           POST	   Add a vote to answer with id 12
/api/questions/13/answers/12/votes/1/delete	   DELETE  Deletes vote on answer with id of 12
/api/questions/13/answers/12/votes/12	           PUT	   Edit the vote on answer 12 with id of 12