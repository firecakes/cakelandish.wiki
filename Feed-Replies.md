### Replying
One of the features that really make this project unique is the Reply button. Being able to reply to posts is not something normally done with RSS, but rest assured this is completely within the ATOM spec (this server uses ATOM files for your feed). Clicking on a post's "Reply to post" button will allow you to make another post that has the source post as a reference. The source post will be viewable along with your reply. Try replying to your own post!

![Screen Shot 2024-09-19 at 00 28 08](https://github.com/user-attachments/assets/bfd30013-f909-436a-8846-145db46092d9)

You are taken back to the upload page, and the only difference is the "Reply Feed URL" and "Reply Post ID URL" fields are now defined. The "Reply Feed URL" field requires a valid feed URL (your own, in this case) and "Reply Post ID URL" requires an id within the feed to search for. Your server IDs your posts automatically, and so it found that ID to use. These two fields let the server locate the specific post you are interested in replying to. Create your reply and then make the post!

![Screen Shot 2024-09-19 at 00 29 10](https://github.com/user-attachments/assets/1495bceb-7150-4ae6-bec6-63e86d15d5e5)

You should see your new post with a reply button attached to it. Clicking on it shows the original post you replied to! Note that this is not like a reply in social media where the original poster is informed of your reply. This reply is visible only to you, and to those that are subscribed to your feed.

You can even do nested replies. You can reply to a reply, and then view all of the parents that the replies reference. 

### Embed Reply in Post Button?
Pressing this button involves understanding a [more advanced topic that will be covered later](https://github.com/firecakes/cakelandish/wiki/RSS-Overriding). But, it is important to understand what it does now. Basically, when you make a new post, two copies of it are stored. One of them is added to your `feed.atom` file. That feed post then links to another file on your server which has similar content to what you wrote. However, if you've made a post that is a reply, people who simply visit your site and don't use Cakelandish or RSS will be unable to see the reference to the post you replied to.

By baking in the reply to the post using the button, you make it so that that information is also included with your post so that a normal user can see what you are replying to! This works with chains of replies, where you can press the button multiple times and keep on getting more and more of the history of parent posts!

![Screen Shot 2024-09-19 at 00 30 13](https://github.com/user-attachments/assets/36ec4e4d-d858-4593-a4e9-f9bfbfa86375)

