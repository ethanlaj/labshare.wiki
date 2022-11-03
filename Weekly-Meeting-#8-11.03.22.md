This meeting, we will get the user session working.

## Other Needs
A) We will have to check to make sure a username is not taken before we assign it to the user. This would have to be a separate request to a different api, unfortunately. To ensure duplicate usernames don’t end up in the database, we should add a UNIQUE constraint to the username column in the users db

B) We have duplicate information stored in the profiles/users databases right now, Full name and age. (Since age can be calculated from the users table)
To prevent this, and to make our database fetching easier, we should create a view that will automatically calculate their age and their full name. Then, when we write our queries to fetch data from either table, we can just pull from that view