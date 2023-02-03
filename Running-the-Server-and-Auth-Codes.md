### Final Setup
Now you are ready to perform the final steps. Edit the `.env` file to include at least the following values below. Be sure to replace `mydomain.com` with your own domain. I provided what paths certbot should have stored the files to, but double-check with the certbot's output to be sure.

```
PORT=443
HTTPS=true
JWT=true
HOST=mydomain.com
HTTPS_CERTIFICATE_LOCATION=/etc/letsencrypt/live/mydomain.com/fullchain.pem
HTTPS_KEY_LOCATION=/etc/letsencrypt/live/mydomain.com/privkey.pem
```

The server will read your certificate and key files and automatically be setup for HTTPS connections. Port 443 is the default port for HTTPS connections so you will not need to specify the port when you connect through your domain. Now, run the server and point your browser to your domain. If everything is working correctly, you should see the following:

![Screenshot_20230112_005010](https://user-images.githubusercontent.com/33680184/211987939-3305c502-1c45-4096-91b0-b3b0392534d6.png)

If you see this page, congrats! This is the view a non-authenticated user would see when visiting your site. Any posts are indexed here for viewing and do not require an RSS reader to see.

You may be surprised (or relieved) to see that you cannot just start posting content like you could when running locally. This is because now your server is publicly accessible to everyone in the world, and now requires you to authenticate yourself before you can use it. You do not want anybody to also use your server to make posts on your behalf.

### Auth Codes
The server needs proof that you own the server in order to use it. It does this by requiring you to log into the virtual machine and run a special command to generate an auth code.

First, keep the server running in the background so that you can run other processes. This is done by adding `&` at the end of a command:
`./Cakelandish-linux-x86_64 &`. Press Ctrl + C to stop printing the server logs on your terminal.

Now run `./Cakelandish-linux-x86_64 code`. It will print out a large code for you to insert into the login webpage. The server needs to keep running in the background while you put the auth code in, or this will not work. Copy the large auth code and then navigate to `https://<your domain>/login.html`

![Screenshot_20221222_125102](https://user-images.githubusercontent.com/33680184/209195874-547f4c0a-4999-44f6-a1bb-d7111f36bd50.png)

Paste the code you copied into the browser and then click on "Authenticate". The webpage should say "You are now authenticated". If so, congrats! You can now navigate back to the main web page and start making posts like normal.

### Keeping the Server Running After Logging Off
The authentication will only be valid as long as the server is running. If the server has to restart, you will lose your authentication and have to redo the process. You may be disappointed to find out that once you leave your terminal, the server will probably die. Therefore, we need a better way to keep the server running even after you close the terminal.

For now you can use something like [this answer](https://askubuntu.com/a/220880). Or, something as simple as running this command:
```
nohup ./Cakelandish-linux-x86_64 &
```

Try closing your terminal and then seeing if your server is still running. Remember to authenticate yourself first!

### Stopping the Server
If your server is running in the background and you want to stop it, run this command: `ps -waux`. It will list all the processes running on the OS. Find the one in the list where you can see the command you ran, and note the PID (Process ID) number. Then kill it by running `kill -9 <PID>`

### Upgrading the Server
Let's say a new release comes out. How do you keep your current data and pull in the new changes? The easiest way to do this is if you have Git installed, because then you can run `git pull` to receive the new changes from the master branch. For the executable, simply download the new executable for your OS and then replace the old one you had in your directory with the new one. Pulling in the other changes through git covers things like new HTML and front-end JS that the executable does not bundle.
