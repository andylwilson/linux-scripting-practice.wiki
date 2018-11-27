# How Our Script Works

Our script first initializes three variables, "whereiam" which uses the pwd command to display where the user currently is working from, "whoiam" which uses the whoami command to display the current user, and "myuid" which uses the id command to display the user's UID, combined with awk commands to drill into specifically the UID number.

Then we used the sudo command with -l to list the privileges the user has. Finally, we used top -U and specified the user with our "whoiam" variable to display the processes the current user is running.

From there we made echo commands to display the information to the user in a clean and readable format.