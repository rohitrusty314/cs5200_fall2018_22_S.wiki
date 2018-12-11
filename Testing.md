* A user related to another user

Steps for testing:
1. Log in as alice
2. navigate to profile page
3. Click on follow critics button
4. verify a list of critic unfollowed in the right section of the page.
5. Click on follow for a critic 
6. verify that the critic moves from unfollowed section on the right to followed section on the left

* A user searches for a list of domain objects that match a criteria
Steps for testing:
1. From the home page type a movie name and click search
2. The results are returned and the results are listed below
3. Data is retrieved to public Web Service from OMDB

* A user views details of a particular domain object listed in the search results
Steps for testing
1. Any of the search results can be clicked to view the details of the movie fetched from public web service
2. Critic Reviews of the movie are fetched from the application database if any
3. Critic Ratings are retrieved from the application database if any
4. Resident Reviews are retrieved from the application database if any

* A user views all domain objects related to the user, 
Steps for testing
Retrieve Watchlists:
1. log in as alice
2. navigate to watchlists using "go to watchlists" button from search/home page
3. Verify all the watchlists of alice are listed

* A user views all other users related to the user
Steps for testing
A resident (user) can follow a critic (another user)

Steps for testing:
1. Log in as alice
2. navigate to profile page
3. Click on follow critics button
4. verify a list of critic unfollowed in the right section of the page.
5. Click on follow for a critic 
6. verify that the critic moves from unfollowed section on the right to followed section on the left

7. log in as bob
8. navigate to profile page
9. click followers button
10. Notice bob in alice in the list of followers

Thus here A user Alice - refers to another user Bob

* A user related to a domain object
Steps for testing
A resident (user) can create a Watchlist(Domain object)

1. log in as alice
2. navigate to watchlists using "go to watchlists" button from search/home page
3. Fill out the name of the new watchlist in the next box to the left of "Create new Watchlist" button
4. Click on the "Create new Watchlist" button now
5. wait for the request to get completed
6. verify that the new watchlist created is now present in the list of watchlists below

* A domain object related to another domain object

Watchlist has Movies
Detailed steps for testing
1. log in as alice
2. search a movie
3. select a searched movie
4. clicl on add to watchlist button
5. on from the list of watchlists click on add movie to watchlist
6. verify that the movie gets added to the watchlist (watchlists may get reordered)

* An admin creates a user
Create a new User:
1. log in using credentials admin/admin
2. On the movie search/home page click on the "Admin" button in the top right corner of the page
3. Under 'Users' section on the right side of the page,  click on the "Add User" button
4. On the new page, fill out the User details form and click submit
5. Verify that the request gets completed successfully
6. Navigate back to the admin page, and verify that the new user is present in the retrieved list of all movies for this admin

* An admin lists all users
Retrieve all Users:
1.  log in using credentials admin/admin
2. from the search/home page click on admin button to go to admin page
3. Under 'Users' section on the left side of the page, scroll below to see the list of all 


* An admin edits/updates a particular user
Update a User:
1.  log in using credentials admin/admin
2. from the search/home page click on admin button to go to admin page
3. Under 'Users' section on the right side of the page, scroll below to see the list of all 
4. Verify there is an "Edit" button for every user
5. click on "Edit" button for a user
6. verify that on the new page opens with form filled with details of the user selected for edit
7. update the details as desired
8. click submit
6. Navigate back to the admin page, and verify that the updates are now present in the all users list with the updated user details


* An admin removes a user
Delete a User
1. 1.  log in using credentials admin/admin
2. from the search/home page click on admin button to go to admin page
3. Under 'Users' section on the right side of the page, scroll below to see the list of all 
4. Verify there is an "Delete" button for every user
5. click on "Delete" button for a user
6. Wait for the request to complete
7. Navigate back to the admin page, and verify that the deleted user is not present in the list of users any more.