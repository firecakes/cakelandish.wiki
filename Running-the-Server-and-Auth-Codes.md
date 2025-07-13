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

![Screenshot_20230112_005010](https://github.com/user-attachments/assets/63d1dbc1-608a-4e80-b6c3-28407e2c5439)

If you see this page, congrats! This is the view a non-authenticated user would see when visiting your site. Any posts are indexed here for viewing and do not require an RSS reader to see.

You may be surprised (or relieved) to see that you cannot just start posting content like you could when running locally. This is because now your server is publicly accessible to everyone in the world, and now requires you to authenticate yourself before you can use it. You do not want anybody to also use your server to make posts on your behalf.

### Auth Codes
The server needs proof that you own the server in order to use it. It does this by requiring you to log into the virtual machine and run a special command to enable authentication for a brief period of time.

When JWT is enabled, the server will default to using OTP style authentication. This means you will need a phone or some authenticator app such as Google Authenticator to scan the QR code that appears in the terminal where you ran Cakelandish. If you do not want to use this method of authentication you may fall back to simple code-based authentication by adding this in your `.env` file: `USE_BASIC_AUTH_CODE=true`

First, keep the server running in the background so that you can run other processes. This is done by adding `&` at the end of a command:
`./Cakelandish-linux-x86_64 &`. Press Ctrl + C to stop printing the server logs on your terminal.

Now run `./Cakelandish-linux-x86_64 code`. If `USE_BASIC_AUTH_CODE=true` it will print out a large code for you to insert into the login webpage. Otherwise, it will simply allow login attempts. This is where you would then go to your authenticator app and type down the code for Cakelandish into the login field. The server needs to keep running in the background while you put the auth code in, or this will not work. Copy the large auth code and then navigate to `https://<your domain>/login.html`

![Screenshot_20221222_125102](https://github.com/user-attachments/assets/99010649-2156-4f3c-a7f7-cf333483d247)



Paste the code you copied into the browser and then click on "Authenticate". The webpage should say "You are now authenticated". If so, congrats! You can now navigate back to the main web page and start making posts like normal.

### Keeping the Server Running After Logging Off
The authentication will only be valid as long as the server is running. If the server has to stop, you will lose your authentication and have to redo the process. Fortunately, there is a way to keep the server running and have it remember its authentication with your client if it crashes unexpectedly.

Go to the [releases page](https://github.com/firecakes/cakelandish/releases) and under the drop down for Assets for any release past 0.11.0 you should find a set of keepalive executables you can download. Copy the link for the one you want to download (probably the Linux one), and then run the following in the top directory inside your Cakelandish directory, for example:

`wget https://github.com/firecakes/cakelandish/releases/download/<VERSION>/keepalive-linux-x86_64`

Give it permission to execute:

`chmod +x keepalive-linux-x86_64`

Finally, it expects a `Cakelandish` executable in the same directory in order to manage its process. We have `Cakelandish-linux-x86_64` instead, so let's change the name of it:

`mv Cakelandish-linux-x86_64 Cakelandish`

Now instead of running Cakelandish you will run keepalive and put it in the background! This will start Cakelandish in a special mode that allows authentication to continue functioning if it crashes, and it will start right back up again.

`nohup ./keepalive-linux-x86_64 | grep -v std &`

`nohup` will make it so the process will keep running when you log out of the machine. `| grep -v std` pipes all the logs it produces to standard out, which is your terminal in this case. `&` puts the process in the background so you can run other things in the terminal. Now Cakelandish should be a constantly running process! Just remember if you want to shut down Cakelandish you will have to kill the process of the keepalive program first, and then kill the Cakelandish process.

You can run the same program with the same argument to generate a code to then authenticate yourself:

`./Cakelandish code`

### Stopping the Server
If your server is running in the background and you want to stop it, run this command: `ps -waux`. It will list all the processes running on the OS. Find the one in the list where you can see the command you ran, and note the PID (Process ID) number. Then kill it by running `kill -9 <PID>`

### Upgrading the Server
Let's say a new release comes out. How do you keep your current data and pull in the new changes? The easiest way to do this is if you have Git installed, because then you can run `git pull` to receive the new changes from the master branch. For the executable, simply download the new executable for your OS and then replace the old one you had in your directory with the new one. Pulling in the other changes through git covers things like new HTML and front-end JS that the executable does not bundle. 

If you are not using Git I recommend going to the admin page, exporting your data and downloading the export. You can then go through the setup again to download the project and executables in a different location, copy the .env file over to that new project location, and after logging in again you may import back in the data using the bundle you just downloaded.
