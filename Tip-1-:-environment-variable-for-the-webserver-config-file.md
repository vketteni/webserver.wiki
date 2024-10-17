### Problem:
Everybody stores their Webserver Config File in a different place, so each team member changes it every time after pulling.

### Solution:
Use environment variables for that file! :)


#### Steps:

1. **Open Terminal**
2. Run the following command:
   ```bash
   ls -a -l
   There should be a file called .zshrc. If not, just create it. 
3. Open .zshrc in your favorite editor 
4. Add the following line (modify the path according to your preferences):\nexport MY_WEBCONFIG="/home/ohoro/webserver/conf/index_test.conf"
5. Restart Terminal (close and reopen)
6. Run the webserver with:


    ./webserv $MY_WEBCONFIG

    Have fun! 🙂



