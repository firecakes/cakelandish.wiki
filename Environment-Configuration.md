Before doing the final steps of getting your server working with HTTPS, you should learn all the configuration options available to you. The server reads configuration options from a file called `.env` that it expects in the same directory you placed your executable.

### .env File
While in the same directory as the executable and code, run `nano .env` in the terminal. This opens up a text editor in your terminal which you can then use to add in configuration options. You can save the changes by the key combination `Ctrl + X`, and edit the file later by running `nano .env` again. Your executable will read from this file the next time it starts up.

### Configuration Options
Below are the configuration options. Let's say you wanted to add a custom title to your server's feed. You would open the `.env` file and add this:
```
TITLE="My Custom Feed"
```

Or if you want the server to run on the HTTPS port, you do:
```
PORT=443
```

- TITLE: Title of your feed
- SUBTITLE: Subtitle of your feed
- AUTHOR: Who made the feed. Put your name or username here
- CONTRIBUTORS: A comma-separated array of names you want to shoutout for helping with your feed
- CATEGORIES: A comma-separated array of keywords or tags to categorize the type of content you post
- HOST: The host name of the server. Defaults to localhost
- PORT: The port the web server should run on. The default is 8000
- HTTPS: Whether HTTPS is enabled. Defaults to false
- JWT: Whether JWT is enabled. Required for using HTTPS or a domain other than localhost. Defaults to false
- REFRESH_TOKEN_DAYS: How many days until another code needs to be generated on the server for authorization. Defaults to 120.
- SERVER_CODE_LENGTH: Determines how many characters the generated server code is for initial authorization. Defaults to 256.
- HTTPS_CERTIFICATE_LOCATION: An SSL cert path used to enable HTTPS connections with the server. HTTPS_KEY_LOCATION also needed.
- HTTPS_KEY_LOCATION: An SSL key path used to enable HTTPS connections with the server. HTTPS_CERTIFICATE_LOCATION also needed.
- ENABLE_TRAFFIC_LOGS: Whether the server will start tracking IPs and HTML files accessed over time, viewable in the admin page. Defaults to false.

You can add the configurations for TITLE, SUBTITLE, AUTHOR, CONTRIBUTORS, CATEGORIES now or later. The other options will be configured after you get your SSL certificate and key.