### Intro
The layout is an HTML file that gets injected into every post you make. This is not relevant to RSS posts, but if people navigate to your server link from the RSS post it will then be used.

Navigate to this screen by either going to the `/layout.html` URL or being at the main page and clicking on "Edit Post Layout".

![Screen Shot 2024-09-19 at 01 06 34](https://github.com/user-attachments/assets/7bbeb6d1-b5d4-4088-84ab-68e05d34aa52)

The main things this layout does is make sure your RSS feed is linked in each post, include some metadata, and that they all have a consistent styling of the Cakelandish colors. If you edit this file, any existing and new posts will be updated with the new layout.

This layout is useful if you want each post to contain some extra information about your feed or yourself. Imagine creating a sidebar with your other links, or loading additional JS libraries for some interactivity for your posts. Just make sure you include `%%%content%%%` somewhere! This string will get replaced with your post content for each post. You can even include this string multiple times in the layout file and all instances will get string replaced.

### Extra Metadata
There is more than just `%%%content%%%`! Posts come with all sorts of metadata, and most of them can also be injected into the page. See below.

- `%%%published%%%` - A string that is the date the post was originally created.
- `%%%updated%%%` - A string that is the date of the most recent changes. 
- `%%%categories%%%` - A string that is a comma separated list of categories / tags.
- `%%%title%%%` - A string that is the title of this post.
- `%%%localUrl%%%` - A string that is the local URL of this post.
- `%%%replyFeedUrl%%%` - A string that is the URL of the feed this post replied to.
- `%%%replyPostIdUrl%%%` - A string that is the ID of the post inside the feed this post replied to.
- `%%%link%%%` - A URL that points to your website's root.
- `%%%description%%%` - A description of the post you provide within OGP metadata.
- `%%%media%%%` - A list of `<meta>` HTML injected media metadata that is meant to go in your HTML's `<head>` tag. You provide this within OGP metadata.

