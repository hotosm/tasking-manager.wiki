(Not sure if these commands need to be done in the same venv as the running server, but I did it in the same venv as the running server by putting the running server in the background then running the gen_token command)


1. Run the command line manage.py with the gen_token option and -u OSM_User_ID_number
> venv/bin/python manage.py gen_token -u 99999999

This will generate a line that looks like this:
> Your base64 encoded session token: b'SWpFaS5EaEoxRlEubHRVC1DSTVJZ2hfalMc0xlalu3KRk5BUGk0'

2. In the Swagger UI, where it says 
> Token sessionTokenHere==

replace `sessionTokenHere==` with the string of characters between the apostrophes (' ') above so you end up with something that looks like this in that field:

> Token SWpFaS5EaEoxRlEubHRVC1DSTVJZ2hfalMc0xlalu3KRk5BUGk0

Your user must have logged in to the local testing instance once of course and have the needed permissions for the API call.

You can get your OSM user id number either by finding it in your local testing/dev database `select * from users` or from OSM by viewing the edit history of the user, selecting a changeset from the list, and then at the bottom link 'Changeset XML` and it will be in the XML returned.