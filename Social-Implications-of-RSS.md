### Intro
The unique RSS feature this server adds is the ability to reply to posts, and the server has the ability to fetch replied to posts and render it on the main page. But what does it mean to reply to a post? Who sees this reply? Can you have a conversation with a group of people who follow each other?

This is a server designed mainly to post your content online, and isn't meant as a replacement for social media. In fact, its design philosophy is centered around minimal social interaction. There is no way for anybody to contact you using RSS unless you are subscribed to that specific person already. This mitigates the risk of being targeted and harassed by mass groups of people as is common in other social media platforms. The downside of this is that you lose the ease of discoverability through some service: you would have to advertise your RSS server in other platforms. In the future there could be a discovery server project that aggregates all these RSS servers and lets you find other feeds that way. For now I will explain the current social implications of this feature.

### Replying

![social-1](https://user-images.githubusercontent.com/33680184/209720998-59bf6401-5475-4797-847d-d4abda03db91.png)
![social-2](https://user-images.githubusercontent.com/33680184/209721148-bccd3c09-fd9e-401c-900c-d49d97a9110a.png)
![social-3](https://user-images.githubusercontent.com/33680184/209721171-8e73021f-9b35-42a2-b60f-dc8e6e925753.png)

# Other Questions
**How can one request the attention of someone that isn't following them?**

There are two options. If you happen to know that someone else is following you, and that person is being followed by the person you want to contact, you can make a post to the someone else following you asking about the person you want. This would be very awkward.

The more realistic option is making a discovery server that a cluster of people subscribe to, which could let them receive posts from all other people posting to the discovery server. This is merely a concept and there is no such program that exists yet.

**How does one know how many followers they have?**

I don't believe this is possible using plain RSS, and I do not intend on hacking in custom features outside the RSS specification (the implementation of "replying" is not actually outside the spec. Standard links are used with certain attributes). Your server would have to inform you of recent accesses to your feed.atom file, but at best you could get a total number of unique IPs requesting those files over a period of time. You would not be able to know exactly who is accessing your files unless their IP can be traced back to their own feed server, which is possible if they're also running the cakelandish project, as the server is the one that reaches out for feed content and not the browser. I would rather not encourage the notion of amassing subscribers and judging one's self-worth off a number, so this feature will probably remain unimplemented.

**What is this feed discovery concept you keep talking about?**

The idea is an RSS aggregator, kind of like how a search engine works, but you submit your feed files to the server for it to parse through. The server then takes all the posts from all the feed files submitted to it, reads its tags and metadata, and offers an interface to search through all those posts with some basic filters, such as the filters that the cakelandish server comes with. You could search for a specific user's posts, search for certain tags, or time ranges, or just find everybody who submitted their feeds, and the server can return such results to you. You could also subscribe to the discovery feed server itself and it could act as a super feed, return posts made from every feed file submitted to it, or you could subscribe to a specific tag and the server could generate a feed file with only posts that include that tag. There is a lot of potential here and could allow for a truly distributed social media network that does not depend on weaker implementations such as ActivityPub/federated servers or private protocols. Imagine several discovery servers running with their own sets of feed files from different users. Maybe some of the discovery servers can cross-link the feeds they aggregated to amass a larger network. Exciting stuff.

Note that the introduction of such a server will start bringing out the natural weakness of discoverability, and that is targeted harassment. If you subscribe to such a feed and receive posts from everyone else, you open up your feed view to anyone that wants to contact you through RSS. The plus side of this is that subscribing to a discovery server is completely voluntary and you can cancel such a subscription at any time, and also there can be several discovery servers each with their own rules on what posts are allowed, which can offer up the possibility to have tight-knit communities that look out for each other.
