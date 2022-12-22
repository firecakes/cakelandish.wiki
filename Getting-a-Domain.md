### Domains and Subdomains
If you're going to host a server nowadays, especially one you're accessing remotely, you should use HTTPS. The first step in reaching that goal is getting a domain for yourself. I will briefly describe the process here since it's not a topic many people understand.

Domain names are given out by domain name registrars. When you buy a domain name to own it, you are given the ability to point the domain name to an IP address, among other things. So the first step is to get a domain you can control where it will resolve to.

Now there are probably some services out there that will allow you to register for a _subdomain_ without you needing to purchase a domain. You would not be the owner of that domain though. 

Example: I'm given the address of `firecakes.freedomains.com`. I may be able to control what `firecakes.freedomains.com` points to, but "firecakes" is the subdomain, and that is all I control. The true owner is whoever owns the domain, which is `freedomains.com`. When you buy a domain, you get access to all subdomains as well. So if you own `mydomain.com`, you also get `chairs.mydomain.com`, `plants.mydomain.com`, etc.

It is up to you whether you want to use someone else's domain and just get a subdomain for yourself, or whether you buy a domain. As long as you are given the option to point that address to your web server, that is what matters.

### Getting the Domain
If you need a recommendation for a registrar, [Porkbun](https://porkbun.com) is a good option. You can shop for any domain name you want, usually for a yearly price to maintain the domain. They're mostly pretty cheap. Once you purchase a domain you will be given the ability to use it to point to some servers. If you're using Porkbun, [go here](https://porkbun.com/account/domainsSpeedy) to see your owned domains.

Find the DNS (Domain Name Server) link and click on it. For now you can just make an A (address) record. An A record maps a domain or subdomain to a specific IP address. This will be good enough for us.