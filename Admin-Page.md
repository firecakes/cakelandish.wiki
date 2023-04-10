While on the main page, click on the Admin Tools button, and you'll be taken to the `/admin.html` page!

![Screenshot_20230112_005607](https://user-images.githubusercontent.com/33680184/211988869-8199c926-d117-4f7e-90f4-4655654c4de1.png)

## Exporting and Importing Data

Imagine you lost SSH access to your server and you can no longer access anything inside your virtual machine. You have no option left but to delete the virtual machine and create a new one. All your posts will then be gone! This is why you need the exporting feature.

### Exporting Data

On this page, there is an "Export Data" button. If you click this button, the server will compact everything in the `/static/posts` folder, the `/static/files` folder, the `/static/pages` folder, and the `database.json` file into a tar, and then offer the ability to download the file. This tar is generated outside the `/static` folder, and thus is not accessible to anybody except those who have authorization to use the server's API.

The button's text should change once the tar is ready to "Click here to download your exported data". Click on it again to initiate the download. This is all the personal data you have created! If you made any other changes to your server such as editing HTML files or adding additional features you will not be able to get that data this way. Other changes should be available elsewhere such as through a fork of the cakelandish project.

### Importing Data
How do you use this tarball? When you create your new cakelandish server you will have to send this tarball to the remote virtual machine and then open it to reveal the posts and database.json. Then, simply move the posts folder to `/static/posts`, the files folder to `/static/files`, the pages folder to `/static/pages` and the `database.json` file to the root directory of the project. When you run the server, it should read the database and set everything back up for you, even the RSS files! Note that your domain name should at least be the same, as this server can't handle changing existing links in posts like that.

### Domain Replacement
It's been stated that you should not make posts locally and then move the server to a place where it is accessible under a domain. Changing the domain names like this will mess up your RSS posts because their files are still pointed to localhost! But what if you needed to change domain names altogether? You export your data from your old server and port it over to a new server under a new domain name. That's what the two fields "Old Domain" and "New Domain" are there for. Once you plug in your information, a button should appear that will then start the string replacement process.

This feature makes an attempt to search through every post you have ever made, and replace the value you put in "Old Domain" with the value in "New Domain". It is not a smart algorithm and so it cannot understand if what it is replacing is actually a domain name for a URL. This is why you should export your data first before trying this procedure, as it could cause unexpected changes! Since this is actually a simple string replacement happening, you could replace any string with anything else you want through this. Hopefully you understand how this could mess things up. Use with caution.