#  CSI-230-Proj2 Project Notes
## 10/22/2020
## 11:17am
mail.sh
* added check to see if root, reused the code for this from the hostlookup assignment
  * also reused code for reading from a file
* divided each part of the email for loop into its own function for ease of access and debugging
  * `getUsername()`, `createRandomPassword()`
* learned openssl rand from https://www.howtogeek.com/howto/30184/10-ways-to-generate-a-random-password-from-the-command-line/
  * tr removes special characters like `/` that are not accepted in most passwords
First push to github
*  includes `mail.sh` and `emails.txt`
  * `mail.sh` is the driver script that sends the emails
  * `emails.txt` contains a list of the users to email, current contains 2 fake emails and the school email

## 11:41am
* added a new function, `getUsername()`
  * renamed old `getUsername()` to `listUsername()`
  * get username now gets a specified username at a given line
  * `listUsername()` just lists all the usernames
  * sed https://stackoverflow.com/questions/6022384/bash-tool-to-get-nth-line-from-a-file/6022431
* added CSI230 group to popvm
* made a snapshot in vm before creating any users so that getting rid of them would be easier

## 12:06pm
* added new function `createUser()`
* takes two parameters, usern and pass
* creates a new user with username `usern` and password `pass`
  * user will have a home directory and default shell of /bin/bash
* checks if user exists https://stackoverflow.com/questions/14810684/check-whether-a-user-exists#:~:text=user%20infomation%20is%20stored%20in,%22no%20such%20user%22%20message.&text=Login%20to%20the%20server.
* have yet to implement the emailing of users or password reset

## 1:04pm
* `createUser()` now properly creates a user with all the given parameters

## 5:09pm
* used google's smtp server to properly set up email
  * Users will be emailed their temporary passwords which will be used to login for a password reset
    * used this source to figure out how to pipe the password into chpasswd: https://stackoverflow.com/questions/2150882/how-to-automatically-add-user-account-and-password-with-a-bash-script
* used `chage -d 0` to make it so user is immediately prompted to change their password
* added a while loop at the bottom of the script
  * this for loop reads through the entire file, and executes `createUser()` for each username given
  * I specifically made most of the functions in this program operate off of one line in the file for modularity. It also makes it easy to loop over every line in the file.

## 5:31pm
* set up the flag `-f` for mail.sh rather than using the constant `$filename`
  * this also checks to see if the file being input actually exists
  * used code from the hostlookup assignment to check whether or not a file exists, as well as the arguments for `./mail.sh`
## 5:59pm
* script now correctly update's the user's password to the temporary password if the user already exists on the system
  * previously, a new password was only generated for users that did not already exist.

## 6:09pm
* added professor's name into emails.txt
* added final comments

## 6:10pm
* Done.