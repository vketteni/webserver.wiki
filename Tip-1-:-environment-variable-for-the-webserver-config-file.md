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
4. Add the following line (modify the path according to your preferences):
export MY_WEBCONFIG="/home/ohoro/webserver/conf/index_test.conf"
Restart Terminal (close and reopen)
Run the webserver with:

bash

    ./webserv $MY_WEBCONFIG

    Have fun! 🙂

python


This format is optimized for readability in GitHub Markdown.


