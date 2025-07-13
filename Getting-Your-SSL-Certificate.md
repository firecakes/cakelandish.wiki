If you use Porkbun you can get the SSL certificate and key for free from there. I don't believe automatic renewal will work unless you use their website hosting service. Regardless, let's assume you need to get a certificate and key from scratch. This is where [certbot](https://certbot.eff.org/) comes in.

### Certificate Authority
Domain registrars get you a domain, and service providers rent out virtual machines to you. SSL certificates come from another entity: certificate authorities. To put it simply, they are in charge of making sure that people own the domains that they say they own. 

You can generate your own certificates to encrypt your traffic using HTTPS, as that is one of the functions of a certificate. This is what is known as a self-signed certificate. However, getting one from a certificate authority means that your browser will be comfortable with trusting that the certificate was created from a trusted source, and that the domain the browser is attempting to connect to is secure. There is more to this but it is not important for this tutorial.

### Using Certbot
Certbot is a really nice tool that will help you get an SSL certificate for your domain. The certificate authority is Let's Encrypt. You will need to install some software onto your machine to facilitate the process of getting a certificate.

You can either [Go to the website's instructions](https://certbot.eff.org/instructions?ws=webproduct&os=ubuntufocal) or just follow these steps.

Run the following commands if you are using Ubuntu:
```
sudo snap install core 
sudo snap refresh core 
sudo snap install --classic certbot 
sudo ln -s /snap/bin/certbot /usr/bin/certbot 
sudo certbot certonly --standalone
```

Once you run the last command, it will prompt you for information. You will need to tell it what domain you want to validate. Now a while back when I went through this process I had to do some additional validation before receiving my cert and key files. I did not have to do that this time, so hopefully you won't have to either. If there is a step where certbot requires you to open a route on your server to serve some file to prove you own the domain, [please open an issue about it and describe what certbot is asking.](https://github.com/firecakes/cakelandish/issues/new) Otherwise, the process should be straightforward and the program will generate a certificate and key for you in some location on the virtual machine. **Record the two paths the program tells you where the information is saved.**
