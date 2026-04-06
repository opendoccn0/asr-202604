# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p119-P119-创建基本认证--BV1bjAgzAEAg_p119-

Hello， all students。Guys， in another class today， we are going to talk about a very important security issue。

 which is authentication， We created our certificate。



![](img/2fe35d2d7bd6d5929b33f80824e9b3fe_1.png)

To make our communication more encrypted， we need authentication， right？

Leaving it completely open will look great， so authentication is very important for this。

Let's create an authentication here。He needs our script。Prometheus uses the script。

 which is the hash mechanism it uses so we can do the encryption。And remembering， obviously。

 you have already taken our TLS class to make our communication encrypted。This is very important。

 we will use it here on our Linux system。

![](img/2fe35d2d7bd6d5929b33f80824e9b3fe_3.png)

We're going to use HTTPSWD， which is an Apache library and an Apache library that's used for this。

So let's go to U Buntu Debian an apt as Apache UTl's Apache2 UTils。This is for Uuntu， for Debian。

 for Stoos， Red Hat， fedora， Linux， and this one is DNF install。HTTPD tools。

The same thing is working there。As I said， it's an Apache program that provides this。

It is used for Apache servers which the web server and works very well。Okay， then just do it。

 our installation does not come installed by default。If you have already installed Apache。

 you may have already installed this program。If not， just install here。This is our little program。

Then we will create A A， a password。Remembering that this password，gu， it must be strong。

 must have at least minus8 characters between uppercase and lowercase， at least eight characters。

Even more so nowadays when security has to be constantly reinforced。Okay。

 so you have to pay attention to that I'm going to create a simple password 1， 2，3，4，5，6。

 a simple password in the user you create on the spot user we will also show you how to create a user and edit our files here。

We can do our basic authentication。Prometheus， from what I saw in the documentation。

 does not allow more advanced authentication， such as example the use of 121 out2。

Or using another server， for example， Windows A server。What is an authentication center？Oprametheus。

 from what I've seen， he doesn't allow it， at least for now， if there is any news。

 we may post it here。Okay， but for now it doesn't allow it。

 and for that we're going to use this simple Lail program4 we can do our password configuration here。

Let's finish our installation here， it's a simple little program。Done that。

It's ready Now let's do our configuration。The command is this one。

 even copying here is a bit of a long cuban。And the HTTPS is。That's the name of our program。

There you have the type of R， the type of encryption， okay， I'm not going to go into too much detail。

 but if you increase our number here it will be。More powerful。

 it will get a little stronger tar encryption。So 10 is the minimum。But I think number 12。

 I think is the minimum， nowadays， standards are recommended。So the higher the number。

 the more CPU computing power you need to have a lower value。A weaker cartography， a copy。

 a larger number and a number greater than 10， 12，14， anyway you can create a number。

 you can increase its power， but it requires a lot of CPU power。10 is the minimum value， so ideal。

Then press En it will ask you for the password。Be careful when typing the password。

 I'll put 123456123，456， obviously a much better password than that。

 a password much more powerful than that。And here is our created hash。Okay， you can see it was here。

 you can copy it all。And be careful， it's with， I think there was a problem with the output here and the root word of R backwards。

 it copies it all。Do you see it all？All this here was created。You can increase。

 including increasing the number 12 here。123，456。A slightly better recipe。But you can change too。

 you can put other numbers， 14。1F5 finally， 1，2，3，4，5，6，1，2，3，4，56， it just takes longer。

But it's safer。But anyway， so let's see here， look， copy here。Leave it here。

 safe and important and let's go。

![](img/2fe35d2d7bd6d5929b33f80824e9b3fe_5.png)

So now let's create our our file。Let's change our file that we created in the last class。

 which is ML we've already done this， our file， so let's create it here。

Here you will create a basic out along the same lines as TLS。I think out alt。

 here in S in the letter S， we will put our log in Victor。

Here you can put any type of login you want， any type of name right？Any kind of name。Okay， Vior。

 because it's easier for me here two points and now you're going to copy all your stuff here。



![](img/2fe35d2d7bd6d5929b33f80824e9b3fe_7.png)

Haash that has been generated so far。Be careful not to copy anything other than what is。

 what was generated。

![](img/2fe35d2d7bd6d5929b33f80824e9b3fe_9.png)

Right， it's really big。And paste it here， it's going to be exactly like this here， Look。

 so Vor is my username。But remembering again， you can create any type of user。

And here is our password network。So guys， that's it， that alone is enough。

 remembering that Victor here can use any type of name number。Save the file here。

Now let's restart our Prometheus。But before that， let's edit our Prometheus file。

 which is our monitoring and then we need。Configure here as well。In the last class our certificates。

 now we also have to configure our authentication， but you don't put it here， you put the rest。

The password itself。Then you put your necklace here， it will be like this。

 here is our username and password， it's1，2。3456 be careful not to this file must only be editable by the user。

So if someone wants to hack the file， they will know the password。

 they will discover the password or it will leak。This one， as it was once a simple password。

 certainly if you use a file， a system in。Internet or a script。

You if I take this hash and throw it there， he can crack the password easily because it is a weak password。

Just because it's encrypted doesn't mean it's completely secure， it can be broken easily。

So we have to configure here and here too。Be careful with our identification。

Here is the username and the PS must be below the letter S。That's right。That's all Sure。

 Now let's restart our Prometheus。

![](img/2fe35d2d7bd6d5929b33f80824e9b3fe_11.png)

Let's go， here's a restart on our restart。Prometheus， check if everything is really okay。

 you will see that the status is active running， it is green。Everything is fine here。Otherwise。

 you did something wrong。Then you go back and do it again now。And finally。

 you can test it using the kill command， Remember our kill command。We used it here in the last class。

We can use it， let me copy it here， let me go to our Prometheus director where our certificate is。

The assert command that minus U， which is the user Victor and two dots the password， 1，2，3，456。

Just for testing， this is the full URL of our Prometheus， which is our local host。9090 metrics nay。



![](img/2fe35d2d7bd6d5929b33f80824e9b3fe_13.png)

And press enter， it's in， it's working here。He generated our metrics information here。

So our curl command here in the browser is the same thing。Have you entered it yet。

 clear your browser cache。Control F5 is used to clear the cache。

Then when you request a new application， it will open this little window here with username and password。

 then you put the user VD we created here and the password is 1，2，3，4，56 log in。All done。

 then we managed to get in， so we have double security。

 authentication and password with the user and our photograph communication。

Which is the bare minimum nowadays this is nothing out of the ordinary； this is the minimum。

 at least the basics of the basics for us to be able to configure here。

 a basic security is our Prometheus， it has other security features like VPN。

Do not leave the server exposed on the internet either and the ideal is to leave it in a physically safe place。

Between others。Among other security issues that we will not address here。

 because it is another type of configuration。Okay， but the basics here， are Prometheus already has。

 which is authentication and encryption。So that's it。If you have any questions or concerns。

 you can ask them on our course forum to everyone and see you later。



![](img/2fe35d2d7bd6d5929b33f80824e9b3fe_15.png)