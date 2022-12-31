Imagine you lost SSH access to your server and you can no longer access anything inside your virtual machine. You have no option left but to delete the virtual machine and create a new one. All your posts will then be gone! This is why you need the exporting feature.

### Exporting Data

On the main page of your site, there is an "Export Data" button. If you click this button, the server will compact everything in the `/static/posts` folder, the `/static/files` folder, and the `database.json` file into a tar, and then offer the ability to download the file. This tar is generated outside the `/static` folder, and thus is not accessible to anybody except those who have authorization to use the server's API.

![Screenshot_20221227_150441](https://user-images.githubusercontent.com/33680184/209717027-e99a4931-ebe7-4779-b84c-2eedbd34fe0e.png)

The button's text should change once the tar is ready to "Click here to download your exported data". Click on it again to initiate the download. This is all the personal data you have created! If you made any other changes to your server such as editing HTML files or adding additional features you will not be able to get that data this way. Other changes should be available elsewhere such as through a fork of the cakelandish project.

### Importing Data
How do you use this tarball? When you create your new cakelandish server you will have to send this tarball to the remote virtual machine and then open it to reveal the posts and database.json. Then, simply move the posts folder to `/static/posts`, the files folder to `/static/files` and the `database.json` file to the root directory of the project. When you run the server, it should read the database and set everything back up for you, even the RSS files! Note that your domain name should at least be the same, as this server can't handle changing existing links in posts like that.