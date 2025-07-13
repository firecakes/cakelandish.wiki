On the main page, click on the "New Post" button to be taken to this webpage:

![Screen Shot 2024-09-19 at 00 17 21](https://github.com/user-attachments/assets/4240dd6d-2487-4697-8e2c-8e0e8ca6e40e)

## Basics

The top left text area is where you make your post. HTML is supported, but remember that for the sake of safety not everything will be rendered properly in an RSS post. That is why there are two outputs on the right side of the screen. 

The top right view shows how your post looks if someone goes to your site to see the content, where there are no restrictions. The bottom right view shows how your post will look to someone viewing it through RSS, using this server. Other RSS readers may show slightly more or less of your post depending on how restrictive they are with including certain styling.

The important fields at the bottom left are the title and tags. Rename the title to something that summarizes your post. Or don't. Adding tags to your post helps you find it later if you ever want to search through your posts. It also helps other people search through your posts.

## SunEditor

For those that are not experienced in writing raw HTML or would rather work with a feature-rich editor, you may click on the "Switch to SunEditor" button, which will replace the view on the left with something more user friendly. This is [its own project](https://github.com/JiHong88/SunEditor) installed into Cakelandish with its own nice set of features, including LaTeX support!

![Screen Shot 2024-09-19 at 00 17 21](https://github.com/user-attachments/assets/25f67f5c-709a-495a-8093-327918dd216a)

Notice it will not immediately overwrite what was written in the other view. To insert those changes, click on the "Code view" (</>) icon in the toolbar, the last one, which will switch to showing all the HTML used to render the text. You may then copy all of that HTML, switch back to the original view with the "Switch to raw HTML" button, then paste it in the text view!

![Screen Shot 2024-09-19 at 00 17 21](https://github.com/user-attachments/assets/27375234-7981-4f90-9153-ffc9c14dea3c)

## Uploading

![Screen Shot 2024-09-19 at 01 01 49](https://github.com/user-attachments/assets/13418a02-3f62-4114-86a5-c58591d8d9bd)

You can also upload image, video, and audio files! When you upload a file the server generates the appropriate element for you in the text field that then renders the media. Multiple file selection is supported!!

All files that are uploaded will remain in this post's folder, and also will appear in a list to the bottom left. If you accidentally delete the location of it in your HTML input you can simply click on one of the uploaded list items to inject the file back into the input! You may also delete each of the uploaded files.

The server places your content in a temporary folder, and it will smartly redefine your file URLs to be correct once it's properly posted. This process does look at what domain you're using, so be aware that the linking will break if you decide to move your existing posts to a proper domain name, or if you change your domain name you're using.

Once you're done, click on "Publish Post" and the server will create a post!