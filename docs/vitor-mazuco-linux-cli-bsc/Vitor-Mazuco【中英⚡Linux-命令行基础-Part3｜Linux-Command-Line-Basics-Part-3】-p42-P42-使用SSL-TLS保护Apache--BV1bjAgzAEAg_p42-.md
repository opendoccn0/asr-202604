# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p42-P42-使用SSL-TLS保护Apache--BV1bjAgzAEAg_p42-

Hello to all students How are you guys Well， in this class。

 we will learn how we can use our Apache with SSL or TLS protection。Basically。

 we will encrypt web traffic。And we're going to use SSL or the newer TLS。

 which is transport security。So this is how we can keep our website encrypted。

 which nowadays is practically almost。All websites should have this in order to protect your web traffic。

 which is the bare minimum。So we can do this in two ways。

We can install this type of encryption and we do our self validation。Let's say and our own machine。

Or we can still use and obtain a third party certificate from another company。

There are paid versions too， there are free versions。

 I think it will do everything for our own machine。Same， so we can configure it well。

 for those of you who don't know Apache， we installed it， it was only configured on port 80。

And it's not on port 403， which is the default port， that's where it listens。So。

 in order to do the tests， we will run this command here U Apache。

You can see that it is only listening on port 80， which is the default port。

 but in this case we will change it。To port 43 to leave it encrypted。We can configure it。

 so we have to install SSL on our machine， so give it a try。Apppt install we can do。In fact。

 you don't even need to install it， it comes by default， but we actually need to leave it enabled。

So give it a1 to2 SSL， it's not there。By default， so you have to enable it later。

 so this result comes out here， then you have to restart Apache。As it is a slightly deeper service。

 then it has to stop the Apache services and then。Start again。

So let's restart Apache2 and basically it was created there in Apache2 in the available sites。

That another file was created which is the default SSL。

This file is where some default encryption settings are。All settings actually related to TLS。

Let's go inside it so we can see the default and edit it。There are several comments。

 you can ignore a lot of things， it's a lot of information， but if we see it here。

It is very similar to the other file， there won't be that much difference， just a few options。

We have the IFF module here， so we have the SSL module here。If it is activated。In that case。

 how is he， then it will start working？Here we have our virtual host。U default， default。

It lists of here every time instead of an IP address。That is， it only applies to unspecified traffic。

 which in this case means any type。Of traffic entering Port 403 that has not been identified in any virtual host。

 it will enter。Settings。In addition， we have our root document here。

 where we have already seen the error log files as well。There's nothing new here。

 we have our SSL Engine1 that enables TLS traffic and then we have other optional ones， such as。

Example in the directory clause it is also， but down here we have our settings。

 our keys that we will create later。And then replace it here with the name。

But here we have all our keys， the certificate， and the key to that certificate。It's all here。

And in this configuration we also have here， a little further down， some other clauses。

 such as the directory。The directory which is where it allows us to specify， for example。

 our CGI bin， which has the settings。From our CGI binary CGI。We also have SSL options， the STD。

 which are the TLS settings， variables and defaults。And we also have match files here， that is。

 they are files that you find that have the extensions。CGI H， H and PHP that is。

 all files that contain one of these extensions they are。Found by default。

We also have a little bit here， but below it is no less important。

But you might not want to use the Match browser， which basically lets you set options。

For specific browsers。It's not interesting to use， but it also has this type of configuration。Well。

 this is a configuration here， it is not enabled， okay， then let's go。

 it was just created here in our file and enabled。So let's give1 to2 in default SSL Conference。

 which is the name of our file here。Then give our command。

Now it has been activated here enable activated， and we need to give it a reload。

We need to reload it to activate it here。But he still isn't。It's not working。

 let me give you a reload here。😡，It's not working， we don't have any type of TLS certificate installed yet。

 so we need to do the operation。As I said， we have two ways。

 either you sign or you create your certificate。The certificate authority on the machine itself is no longer secure。

If it's a machine， a website for you to distribute on the internet， for example， you'll need a。

Certifying company。There are paid and free ones， okay。

 you can do this because otherwise your customers will access the websites and see that error。

They will think the browser itself this too； he will not recognize。

 although it is safe as far as the security part is concerned， he will not lose。

But since it is not a third party certification body， let's say the browser recognizes that in。

The DNS servers are the ones who recognize the truth， they do the recognition and the navigator too。

So since you need a third party certificate authority， let's say。

We have a paid version and a free version。There is a website called EnCrypt。

 which is a popular and widely used service for web traffic。



![](img/979d5809e91d5db68ce54c0b92e9d6a1_1.png)

Let's encrypt， Can you log in here on the site？You can get the certifiers。Authority， in fact。

 is free and open。Several sites use it， it has sponsors here， so you can trust that it will work。

Here is the documentation section。How can you use it in another one？

I'll leave it for another class because it's a bit of a step by step process。Tirring。

 but it works very well， so I'll show you this website here。If you want to use it for free。



![](img/979d5809e91d5db68ce54c0b92e9d6a1_3.png)

Well， coming back here， let's do ours let's create our own certification body。

 which won't dictate much of the steps。If you are going to use yours。

 we will create a specific directory here for our certificates， which there are four。

 if I'm not mistaken， let's create two here in Apache。Let's get into it， we created it here。

 let's go into it here。No， we have nothing and we will start creating a self science certificate。

So let's first create our key and our certificate。This command here is the Open SSL command Okay。

 let's create all of our certifiers here。The key will be 2048 B RSA key more sites。

The certifier is my key here。It asks you to fill in some information such as state， country。

 company name， city， etc。You can put whatever name you want here， but you don't have to。😡。

Sao Paulo is just to be able to identify。The name of the city。It's the name of the company。

The name of your company that will create your IT unit。

You as name Here you have to put your server name， address， IP， in short， your domain。

Email address and that's it。No， this one here was created two files。One is the certifier。And another。

 his key here。And with that， now what do we need to do。

 we need to create a certificate authority to be able to sign that something is really trustworthy。

Although browsers will never recognize this， but for practical reasons， we will create it。

We can configure it here， so let's configure it in our default SSL let's actually point out these two files here that are inside this directory。

Lno De SSL， Remember our file that we just left？Let's point out these two files。Let's go up here。

 these two fields here。We can create here， let's delete these two lines here。

 let me delete these two lines here。And insert new lines。So we can create here。

Remembering that it has to be the complete command。And the path is also complete。

I just want to copy and paste the complete path here。So here is my sights， The name also remainsAbs。

 our certificate and our key are the right path。From the beginning， it was part2。

Which is our folder in our directory that we created？Okay， then， and the certificate is another one。

 it's the key to that certificate。So let's save it here。

 let's reload our Apache so we can apply the changes。And now we're not done。

 because we need a configuration， we need our signed TLS certificates。

 we just created it but no one signed it， so we basically need a request。

Let's create a file called CSR。Which is a certificate signing request。

 which is basically a file that makes the request。Of a certificate that provides your certification authority。

 which are ourselves to start the process。Of Sign certificate。

So this is where that free website encrypt comes in。



![](img/979d5809e91d5db68ce54c0b92e9d6a1_5.png)

This is where you come in to make sure that it is really valid。



![](img/979d5809e91d5db68ce54c0b92e9d6a1_7.png)

So let's see here。Shall we use SSL， Let's create a key here， the server key is our CSR key。

You can ask the same questions； it is from the country City Company unit。Including a password， okay？

A password for you to use too， it also has your name here。It could be your domain Intering。

 in this case， an email and a password， because it is to be able to certify more guarantee。

 I'm not going to put a password and that's it。So here it is。

 we have four files and four files to know who your certificate is。

My key is certificateer in my website。The website， the certificate is your key。

So with this Week can request a signed certificate。Then we configured our configuration there。

We need to make sure whether or not it is actually configuring。So you can also put your website。

 your domain。So you can run here。Apache2 Deult SSL here below our virtual host default。

 put a server name right？What would be your domain， the domain of that website， right？

Then you have to point it to the DNS server anyway。So Ser name， your domain。It's your port 403。

 which is where it will run。So basically all the traffic that comes into the server on port 443 requesting this domain here and a test domain。

It will consult your configuration and will display that padlock icon with the address and that shows。

That section is protected。But as I said， we don't have any， no certificate of authority here。

 so probably。Will not work， let's give it a reload， but it's already working。

Let's take here the IP address 19-208-15。33。

![](img/979d5809e91d5db68ce54c0b92e9d6a1_9.png)

Let's get into the HTTPS part。It's working。But since it is not certified。

 coming here in advance is going to not save。He thinks it's not certified。

 it's not an invalid certificate， as I said， because the browser。Won't recognize it， but it works。

He has all the Schish 256H1 encryption arts here。So it works from encryption。The algorithm all works。

 but he is not recognized； it has signatures here and everything， but it works on port 403。

And that's how it is people so in case you want to host a website set up。

 we also have the configuration part as well。

![](img/979d5809e91d5db68ce54c0b92e9d6a1_11.png)

From virtual sites too。If you want to set up a website and a virtual host as well。

 you can do that too。Basically， it will use the same settings that we used here in the default SSL and will create another one。

Another module， but another file here with all these configuration files here。It won't change much。

 you can put an asterisk here and put our server name， right？Each one with its own domain。

To be able to indicate here that when it is consulted in that domain。

 it has these file configurations。Log are our root document。

 which is very important that each directory or each folder your site。

With all your files that your programmers made anyway。



![](img/979d5809e91d5db68ce54c0b92e9d6a1_13.png)

So guys， that's it。So it's working already， so here it is， if you want to use the script too。

 you can find all the configuration here。

![](img/979d5809e91d5db68ce54c0b92e9d6a1_15.png)

The step by step part OK， so that's it， hence the basis for everyone， if you have any questions。

 please ask them on our course forum。

![](img/979d5809e91d5db68ce54c0b92e9d6a1_17.png)

So hugs to everyone。