## First Time Setup

Before worrying about hosting and domains and SSL certs you should run the project on your own computer to see if it is right for you.

For those who know how to use Git and Deno, you can just clone the project and run the `main.ts` file using Deno with the appropriate permissions:
```
deno run --allow-net --allow-read --allow-write=./ --allow-env main.ts
```

For those who don't, [go to the releases page](https://github.com/firecakes/cakelandish/releases) and open the assets folder. Download both the source code (zip) and the Cakelandish executable for whatever operating system you are using (the binaries are large, sorry).

Once downloaded, unzip the contents out and move your Cakelandish executable file inside the unzipped folder. You may have to give it executable permissions first (ex. `chmod +x Cakelandish-linux-x86_64`). Try executing the file in your terminal, and if you see the following then the server is working!

```
Starting server
Initializing database...
Database ready. Generating feeds...
Feeds ready. Synchronizing database with static contents...
Synchronization complete. Cakelandish ready for use!
```

## The Server is Running
Once it's running, open your browser and go to `http://localhost:8000`. You should see the following webpage:

![Screenshot 2024-03-01 00-49-05](https://github.com/firecakes/cakelandish/assets/33680184/58d75401-cc18-4ffc-9365-9b7ab30a7faf)

You're ready to test out the project's features!
