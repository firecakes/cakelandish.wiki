### Intro
RSS overriding is the concept of differentiating the content you save on your web server and the content you show in your RSS feed.

When you create a post, two instances of the content in your post is saved. One of them is added to your RSS feed, after a pass through HTML sanitation. The second instance gets saved as an `index.html` file on your web server, after having the layout file injected into the post. 

The RSS reader limits what type of HTML is allowed to be rendered to a reader. If you want to get around this limit, you have someone go to the page on your web server instead of reading from your RSS feed. But then you need to make two different posts: one for your feed and one for your server. This is where RSS overriding comes in.

### How to Use

![Screenshot_20221226_141644](https://user-images.githubusercontent.com/33680184/209577799-d2b8af50-1c9e-47db-8e28-a0f4568230c1.png)

When making an new post, click on the Toggle RSS Override button. This brings up a new text edit window under the first one. The top window now is the content saved on your web server, and the bottom window is the content saved on your feed. Disable this by clicking the button again. Any future changes while this feature is disabled will make sure the content on your RSS post and the web server match.

### Do Not Abuse
This opens the opportunity to hide essential content from your post and force your users to go to your web server to view the rest of your content, or even show something completely different than what the RSS post describes. You should keep as much of the original content in your RSS post as possible. The `index.html` is there if something cannot be displayed via RSS.