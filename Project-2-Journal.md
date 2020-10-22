###### OCT 20 2020 10:45 AM EDT
I've reviewed the videos and will begin to create the whole script in a skeletal form.  
Errors and particulars later.

***
###### OCT 20 2020 11:00 AM EDT
Implemented Checking for Root User.  
Added positional file input and created core loop - Probably need to start setting up account variables, cut the @email.com off.
***
###### OCT 20 2020 11:21 AM EDT
Got the email usernames, improved loop. Now I want to build out the rest of the loop without implementation. 
Lines like:"#Create Passwords here"
***
###### OCT 20 2020 11:28 AM EDT
I've got #commented sections for all the things I think I'll need to do.  
I will see about creating the password for each user.
***
###### OCT 20 2020 11:41 AM EDT
Got the password, <pre>openssl rand -base64 32</pre>  From [How To Geek: 10 ways to generate a random password from the command line](https://www.howtogeek.com/howto/30184/10-ways-to-generate-a-random-password-from-the-command-line/)  
Next, will create the user and group.
***
###### OCT 20 2020 12:53 PM EDT
Was looking at email, since it's apparently been tricky.  
Found an interesting strat for emailing on stackoverflow that claims to not need any thing like mailutils.  
Answering ["_How to send email from Terminal?_"](https://stackoverflow.com/questions/8260858/how-to-send-email-from-terminal), Aliaksandr Sushkevich says
```
curl --url 'smtps://smtp.gmail.com:465' --ssl-reqd \
  --mail-from 'from-email@gmail.com' \
  --mail-rcpt 'to-email@gmail.com' \
  --user 'from-email@gmail.com:YourPassword' \
  -T <(echo -e 'From: from-email@gmail.com\nTo: to-email@gmail.com\nSubject: Curl Test\n\nHello')
```
***
###### OCT 22 2020 9:54 AM EDT
Added check for existing user using simple ID command output, help from [https://superuser.com/questions/336275/find-out-if-user-name-exists](https://superuser.com/questions/336275/find-out-if-user-name-exists)  
Now looking to create user.
***
###### OCT 22 2020 10:23 AM EDT
Added add user using username and password, help from 
[https://linuxize.com/post/how-to-create-users-in-linux-using-the-useradd-command/](https://linuxize.com/post/how-to-create-users-in-linux-using-the-useradd-command/)  
and [https://stackoverflow.com/questions/714915/using-the-passwd-command-from-within-a-shell-script](https://stackoverflow.com/questions/714915/using-the-passwd-command-from-within-a-shell-script)
***
###### OCT 22 2020 10:33 AM EDT
Created CSI230 group and adding new users to it via 
```
usermod -a -G examplegroup exampleusername
```
from [https://www.howtogeek.com/50787/add-a-user-to-a-group-or-second-group-on-linux/](https://www.howtogeek.com/50787/add-a-user-to-a-group-or-second-group-on-linux/)
***
###### OCT 22 2020 10:40 AM EDT
Requiring password to be changed on login. The following website presented a passwd option as well as chage. passwd --expire is more readable to me, so I will use it for now.
[https://www.tecmint.com/force-user-to-change-password-next-login-in-linux/](https://www.tecmint.com/force-user-to-change-password-next-login-in-linux/)
***
###### OCT 22 2020 11:10 AM EDT
Trying to implement the curl smtp thing to distribute emails. I added a nice little prompt that hides the password by referencing this site [https://ryanstutorials.net/bash-scripting-tutorial/bash-input.php](https://ryanstutorials.net/bash-scripting-tutorial/bash-input.php).  
For now, the thing says curl: (67) Login denied. Debugging...
***
###### OCT 22 2020 11:42 AM EDT
I now know the value of '$var' vs "$var". Everything is working I think, now. I will create snapshots and verify the account creations.
***
###### OCT 22 2020 11:53 AM EDT
Everything seems correct. I will be looking to record the demo, now. I also need to add prof to emails.txt, and to make sure that I can ssh in
***
###### OCT 22 2020 12:48 PM EDT
I just did the final video, and realized I typo'd "passord". Fixed now in the script, but I'm not going to rerecord, unfortunately. Everything worked as intended. I made two videos, one of the big run, and one of the run to change the passwd of an existing user. Just need to scrape everything together for delivery, now.