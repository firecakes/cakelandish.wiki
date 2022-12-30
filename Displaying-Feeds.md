Go to your main page and click on the "Add Feed" button. This is how you will subscribe to other feeds! Note that by default your own feed is included. Your local feed gets special permissions in that any posts you make are immediately updated on this page.

![Screenshot_20221221_225643](https://user-images.githubusercontent.com/33680184/209052466-441e819e-6ef0-49fa-9a75-1c766f42ed9a.png)

### Adding a Feed
Three fields are required. Firstly, you can name the feed you're about to add whatever you want. The important field is the URL. This is the location of the RSS or ATOM feed you want to subscribe to. Your local feed will be at `http://localhost:8000/feed.atom` by default.

![Screenshot_20221221_230541](https://user-images.githubusercontent.com/33680184/209053321-f4af173c-18b3-41c8-89c0-1abd5620264e.png)

The left side of the post has your title, link to the original post, and your RSS content. The right section shows metadata such as the name of the source feed, what tags the post has, and the date posted.

### Update Interval
The "Update Interval" field tells your server how often you want that feed to update. Feeds do not pull in the latest changes whenever you check the main page, except for your own feed. The server manages the updates for the browser to help prevent rate limiting or spamming the source URLs for their feeds. You can reduce the update time to as low as 1 minute. If you really want to force an update you can just click on "Save Edits" when selecting a feed and the server will perform a refresh.
