### Problem:
Everybody stores their Webserver Config File in a different place, so each team member changes it every time after pulling.

### Solution:
Use environment variables for that file! :)


#### Steps:

1. **Open Terminal**
2. Run the following command:
   ```bash
   ls -a -l




Problem: Everybody stores their Webserver Config File in a different place. So each Team member changes it everytime after pulling.
Solution: using environment variables for that file :)

Step 1 -> open Terminal
Step 2 -> ls -a -l  _there should be file called .zshrc if not, just create it_
Step 3 -> open .zshrc in your favorite editor
Step 4 -> put the following line inside (depending on your preferences)
          export MY_WEBCONFIG="/home/ohoro/webserver/conf/index_test.conf"
Step 4 -> restart Terminal (close, open)
Step 5 -> ./webserv $MY_CONFIG
Step 6 -> have fun :)

