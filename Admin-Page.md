While on the main page, click on the Admin Tools button, and you'll be taken to the `/admin.html` page!

![Screen Shot 2024-09-19 at 01 19 02](https://github.com/user-attachments/assets/7f60ee33-c19c-422d-9ee9-045409c3998d)

## Exporting and Importing Data

Imagine you lost SSH access to your server and you can no longer access anything inside your virtual machine. You have no option left but to delete the virtual machine and create a new one. All your posts will then be gone! This is why you need the exporting feature.

### Exporting Data

On this page, there is an "Export Data" button. If you click this button, the server will compact everything in the `/static` folder and the `database.json` file and the `traffic.json` file into a tar, and then offer the ability to download the file. This tar is generated outside the `/static` folder, and thus is not accessible to anybody except those who have authorization to use the server's API.

The button's text should change once the tar is ready to "Click here to download your exported data". Click on it again to initiate the download. This is all the personal data you have created through the webpage! If you made any other changes to your server such as adding new API you will not be able to get that data this way. Other changes should be available elsewhere such as through a fork of the Cakelandish project.

### Importing Data
How do you use this tarball? When you create your new Cakelandish server you can go back to this page and click on the "Import Data" button. If you pass in your exported tar the server will read the `database.json` file and the `traffic.json` file and the `static` folder inside of it and do a full replacement with its own database and static folder! If for some reason you are on a version less than 0.9.0 do note that what gets exported is slightly different, and you should not try to import that tar to a 0.9.0+ version of Cakelandish.

### Domain Replacement
It's been stated that you should not make posts locally and then move the server to a place where it is accessible under a domain. Changing the domain names like this will mess up your RSS posts because their files are still pointed to localhost! But what if you needed to change domain names altogether? You export your data from your old server and port it over to a new server under a new domain name. That's what the two fields "Old Domain" and "New Domain" are there for. Once you plug in your information, a button should appear that will then start the string replacement process.

This feature makes an attempt to search through every post you have ever made, and replace the value you put in "Old Domain" with the value in "New Domain". It is not a smart algorithm and so it cannot understand if what it is replacing is actually a domain name for a URL. This is why you should export your data first before trying this procedure, as it could cause unexpected changes! Since this is actually a simple string replacement happening, you could replace any string with anything else you want through this. Hopefully you understand how this could mess things up. Use with caution.

### Traffic Tracking
If you set `ENABLE_TRAFFIC_LOGS=true` in the `.env` file, the server will start tracking accesses to HTML pages all over the site. The data will be updated and stored on the server every minute and processed when visiting this page. You will see three types of data: total accesses over time, most popular pages visited, and IPs most frequently using the site. You can even filter out IP addresses (your own IP address, for example), and change the data range in which to analyze the data.

Do note that this tracking assumes the server is running as is, without anything sitting in front of it, such as a proxy or a load balancer. There are environment variables made to preserve IP information behind proxies.