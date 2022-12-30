### Intro
The layout is an HTML file that gets injected into every post you make. This is not relevant to RSS posts, but if people navigate to your server link from the RSS post it will then be used.

Navigate to this screen by either going to the `/layout.html` URL or being at the main page and clicking on "Edit Post Layout".

![Screenshot_20221226_140653](https://user-images.githubusercontent.com/33680184/209577279-b09381ed-3942-4a9d-b854-100faaa93ac1.png)

The main things this layout does is make sure your RSS feed is linked in each post, and that they all have a consistent styling of the light blue background. If you edit this file, any existing and new posts will be updated with the new layout.

This layout is useful if you want each post to contain some extra information about your feed or yourself. Imagine creating a sidebar with your other links, or loading additional JS libraries for some interactivity for your posts. Just make sure you include `%%%content%%%` somewhere! This string will get replaced with your post content for each post. You can even include this string multiple times in the layout file and all instances will get string replaced. Do not mind that it still shows `%%%content%%%` on the rendered page on the right. It will be replaced by your post content.

### Extra Metadata
There is more than just `%%%content%%%`! Posts come with all sorts of metadata, and most of them can also be injected into the page. See below.

- `%%%published%%%` - A string that is the date the post was originally created.
- `%%%updated%%%` - A string that is the date of the most recent changes. 
- `%%%categories%%%` - A string that is a comma separated list of categories / tags.
- `%%%title%%%` - A string that is the title of this post.
- `%%%localUrl%%%` - A string that is the local URL of this post.
- `%%%replyFeedUrl%%%` - A string that is the URL of the feed this post replied to.
- `%%%replyPostIdUrl%%%` - A string that is the ID of the post inside the feed this post replied to.

