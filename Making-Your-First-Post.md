On the main page, click on the "New Post" button to be taken to this webpage:

![Screenshot_20221221_223635](https://user-images.githubusercontent.com/33680184/209050272-07503733-0809-4355-a886-ec80ff3b4cca.png)

## Basics

The top left text area is where you make your post. HTML is supported, but remember that for the sake of safety not everything will be rendered properly in an RSS post. That is why there are two outputs on the right side of the screen. 

The top right view shows how your post looks if someone goes to your site to see the content, where there are no restrictions. The bottom right view shows how your post will look to someone viewing it through RSS, using this server. Other RSS readers may show slightly more or less of your post depending on how restrictive they are with including certain styling.

The important fields at the bottom left are the title and tags. Rename the title to something that summarizes your post. Or don't. Adding tags to your post helps you find it later if you ever want to search through your posts. It also helps other people search through your posts! So try and be consistent. It helps everyone.

## Uploading

You can also upload images. When you upload a file the server generates an `<img>` element for you in the text field that then renders the image. Multiple image selection is supported!!

The server places your content in a temporary folder, and it will smartly redefine your image URLs to be correct once it's properly posted. This process does look at what domain you're using, so be aware that the image linking will break if you decide to move your existing posts to a proper domain name, or if you change your domain name you're using.

Once you're done, click on "Submit Post" and the server will create a post! But you will not be able to just see your own posts. This is because your server needs to subscribe to your own feed first. Find out how to do that in the next section.