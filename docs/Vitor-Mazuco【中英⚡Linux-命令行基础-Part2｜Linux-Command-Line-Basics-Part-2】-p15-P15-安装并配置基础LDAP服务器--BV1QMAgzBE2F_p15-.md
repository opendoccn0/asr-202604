# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p15-P15-安装并配置基础LDAP服务器--BV1QMAgzBE2F_p15-

Hello， everybody。How are you guys Well， in our class today。

 we are going to talk about how you can install and configure a server in a basic way。

So what is the advantage of using one type of IP on your network？😡。

The advantage is that you can manage access to your machines in a more centralized way。Okay。

 so you leave everything centralized， and obviously， if you're going to use Linux。

 it's much safer than using a Windows server for you。

Configure LDAP OK it's very similar to a type of database。

 but the information is much more expressive。And attribute based and the IP， as I said before。

 is mainly used for authentication in a centralized way。

Thus avoiding various types of problems from users who do not have the predefined password。

Privilege escalation Finally， so all this is way more avoided why because since Open is open up。

 it uses encryption。So it provides an extra level of security for user and password transmission on your computers。

For your Windows， it could be Linux， it could be MacOS， in short。

 any type of machine that is on the same network， so you create OpenU because it also uses Open SSL。

Okay， it integrates with open up and everything is transmitted in encrypted form， wear keys。

Cryptographic and digital certificates can be configured by your Linux system administrator。

If you want to know more about it open up and what are the benefits of using it in a network？

Corporate network you can see the information I left here on the Linux blog。

It is a very well explained article with all the main details of the benefits for you to use。

And open up on your network。Remembering that in our class today。

 we will not talk in a very specific or very sophisticated way。Of open up。

 because it is a very complex subject and so complex that it is possible to even create or already。

Are there several resources there specifically open up？

So what we're going to do here is install Open up so you can see how it works。

Seytting up a server on Linux。So the Linux， which is what I'm going to use here， is Uubuntu Ser。

 but it also works for Rocky Linux OK， so let's run Su app to get update here to update our repositories。

Remembering that it also applies to Deian servers， these commands too。

So we're going to do the installation here。From OpenU and Arubuntu Ser。

So once the installation is done， let's run app to get install。Give me ASS here。

 then it will even ask for your password。So you can put any password there for your configuration。

An admin password It would actually be an admin password for your open LDap server。

Then you will put here associating your administrator which user is admin？You can put a password 1，2。

3，45，6 Obviously you won't put weak passwords， so put passwords， strong passwords。

As we created in our password security policy， now we will install the utilities。Do open up。

So it will be apt to get install LAU Tls。This is already a smaller package and we will do a DPKG reconfigure。

It allows us to make several necessary configurations on our server， and then it will ask。

Whether you want to omit the server configuration or not。So the first answer is no。

 but you will put your DNS domain name here。So DNS is for you to build your tree， your directory。

 your server， for example。Here the org example。We can create a similar name as an example。

CV No Guy names like。org。com because it can cause problems with the original internet linked。Okay。

 so you can use this type of name or any type of DNS domain name you want。

You will be free to name your organization。I'm going to call the LDAP administratorr password MZ123456123。

456 Now it will come back to you here the types of similar formats that you want。

Then you will click OK and now you will choose the HDB option。All right。

 this is going to be our HDB backend。It will ask you here if you want the packages called Project to be removed。

So you will choose， the choice is not to move the old database。

 so you will choose to allow the protocol。From version 2。All done。

 our configuration has been created， we have set up some important steps。

 but if you want to set it up again， just do it。Run DPKG reconfigure S again now for us to be able to access this type of server graphically。

 so we can manage it。in a more， more practical， faster way。

 let's install a web interface on our Linux。We can have access to this web interface of our web server。

So let's run SuApp， get installed PHPL admin and just run the command and it will do the installation。

Once that's done， guys， we'll have to configure some values in our file。In our PP file， LDAP admin。

So here the installation here correctly。Now we need to set the values， as I said before。

 you can use your favorite text editor to do this。Nanno or vim or go。Anyway， I'm going to use Vim。

 which is my favorite editor as it's the most complete。So let's take the VIm command here。

CPHP RoApe admin PhP。So we need to configure the IP address here in case you don't know the IP address。

 just run the IP command。Space there is space for you to grab the IP address。

It's important for you to know。Okay， so it's a 92。8219。This is my IP address。

 but yours will probably be different with this number。It's okay， no problem at all。

So let's go Come here， let's configure the two values of your IP address here。

You can use the ESC key to search for the service type here。

So here is the name of your server that you want to use。And your host。So my host is 1928-1-219。

 correct？This is our value。Now our tree is ours。Our DNS directory is example CRV。

This was the domain we wanted to put here。Rl server。Then we need to configure it here too。

CRV or whatever name you put。Previously， I don't know where you must have put it， probably。😡。

But then you have to configure the DNS domain type that you said earlier。

Now let's configure one last step， which is the ID template warming。Because by default。

 it comes commented。And let's comment on this type of thing here so we can not hide it。True。

 he brought。So we can hide the warm template so we can make these types of important configurations。

Save and know。Now are you ready to enter your PhP admin site？Okay。

 so just enter your IP address on the website using your browser。Enter his IP address。PHP admin。

It's ready， it's fully operational。You can come here in the Connect tab， your login DN and username。

In the tree， your DNS directory。So here we have an example SRV user admin in the password here 12，3。

4，5，6 authenticates。He has successfully authenticated to your server。

This is where you can configure your user settings for your user。For your Windows。

 you can configure access to your Windows access in short to all the。Your machines。

To authenticate Windows， authenticate on Windows itself， authenticate here in the app。

This will give you more security， okay， so that everything is centralized and obviously Linux is much more secure than Linux itself。

Windows Server If you want to use the app on your Windows Ser， I think it is more insecure。Here。

 Linux is more stable and safer for you to authenticate。All right guys。

 so this is a super important tip that I leave for you to use， but obviously。

It's up to you to decide， but here's my tip for today's class How are you guys。

 so let's go to the next class。

![](img/04d40e095b86b1fc44707454ef2f2e7d_1.png)

![](img/04d40e095b86b1fc44707454ef2f2e7d_2.png)