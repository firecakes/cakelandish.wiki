Once you are logged into your virtual machine, you are ready to begin setup of the Cakelandish server. You will need to use terminal commands to get around.

### Learn You Some Commands
I'm assuming you are using an Ubuntu machine. First, run `apt-get update` in the console to update the OS's packages. Generally that's a good idea.

You could install git `apt-get install git` and pull from this GitHub repository if you care about pulling in recent changes. But then you have to learn how Git works. So let's not do that.

`wget` is a command that lets you download files from web sources. The format we'll use is `wget <http address>`.

[Go to the releases page of this repository](https://github.com/firecakes/cakelandish/releases) and open the Assets dropdown. Download the source code (zip) and the Cakelandish Linux executable _on your virtual machine_.

Right click the link that you want and then copy that link. Then you can paste it into your terminal for the `wget` command.

Once you download the executable and the source code like this you will need to unzip the zip and move the executable into the unzipped folder.

### More Commands
- `ls` lists everything in your directory. Your zip and executable should be in that list
- `unzip <zip file>` ... unzips.. a file.. Use this to open the zip you downloaded.
- `mv <source> <destination>` lets you move a file to another place. Run `mv <your executable> <your unzipped folder>`.
- `cd <folder>` lets you change your directory by going into a folder. `cd ../` lets you back out of your current directory. `cd` takes you back to your home directory. Use `cd <unzipped folder>` to go into the cakelandish project code.
- `chmod +x <file>` gives permission to execute a file. Give permission to your executable file.

After doing all these steps, you should be able to run the executable and get the server running! `./<exec file>`

At this point you will want to learn how to configure the server to run how you need it to. That will be covered in the next section.