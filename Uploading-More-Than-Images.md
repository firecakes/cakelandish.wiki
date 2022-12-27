In the webpage for creating a new post, it may seem like only images can be uploaded to the server. However, it really just supports automatically embedding images, as this is the most common use case. You can actually use the "Upload Images" button to upload whatever file you want! RSS may only support the rendering of images, but you could at least attach other media that are accessible from your web server.

### Uploading Sounds and Music
Click on "Upload Images" and select your sound files like you would an image. The UI will attempt to parse it as an image and it will fail. Note the src attribute in the image and the URL it generates. Copy that URL and paste it into the follow code snippet's `<URL>`:

```
<audio controls>
  <source src="<URL>">
</audio>
```

If you did it right, your audio file should be showing on the top right window! You can play the audio from the create post webpage.

### Uploading Videos
This is a very similar process. Use the "Upload Images" button like before and select your video. Copy the URL in the src attribute and paste it below. I'm assuming it's an MP4 here, so you may want to change the type attribute to match your file's extension.

```
<video controls>
  <source src="<URL>" type="video/mp4">
</video>
```

If you did it right, the video should render in the top right window.