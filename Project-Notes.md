###  CSI-230-Proj2 Project Notes
## 10/22/2020
## 11:17am
# mail.sh
* added check to see if root, reused the code for this from the hostlookup assignment
 * also reused code for reading from a file
* divided each part of the email for loop into its own function for ease of access and debugging
 * getUsername(), createRandomPassword()
* learned openssl rand from https://www.howtogeek.com/howto/30184/10-ways-to-generate-a-random-password-from-the-command-line/
 * tr removes special characters like `</>` that are not accepted in most passwords
# First push to github
*  includes `<mail.sh>` and `<emails.txt>`
 * `<mail.sh>` is the driver script that sends the emails
 * `<emails.txt>` contains a list of the users to email, current contains 2 fake emails and the school email


