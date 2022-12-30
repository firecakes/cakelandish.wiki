### Replying
One of the features that really make this project shine is the Reply option. Being able to reply to posts is not something normally done with RSS, but rest assured this is completely within the RSS spec. Clicking on a post's "Reply to post" button will allow you to make another post that has the source post as a reference. The source post will be viewable along with your reply. Try replying to your own post!

![Screenshot_20221230_090833](https://user-images.githubusercontent.com/33680184/210079050-7aad28a5-802a-409b-8672-5f111553b83a.png)

You are taken back to the upload page, and the only difference is the "Reply Feed URL" and "Reply Post ID URL" fields are now defined. The "Reply Feed URL" field requires a valid feed URL (your own, in this case) and "Reply Post ID URL" requires an id within the feed to search for. Your server IDs your posts automatically, and so it found that ID to use. These two fields let the server locate the specific post you are interested in replying to. Create your reply and then make the post!

You may have to select your feed in the list on the main page and force it to update by clicking "Save Edits"

![Screenshot_20221230_090912](https://user-images.githubusercontent.com/33680184/210079066-e190e93d-a8cc-4ff1-8348-c9cde0d4d450.png)

You should see your new post with a reply button attached to it. Clicking on it shows the original post you replied to! Note that this is not like a reply in social media where the original poster is informed of your reply. This reply is visible only to you, and to those that are subscribed to your feed.

You can even do nested replies. You can reply to a reply, and then view all of the parents that the replies reference. 

