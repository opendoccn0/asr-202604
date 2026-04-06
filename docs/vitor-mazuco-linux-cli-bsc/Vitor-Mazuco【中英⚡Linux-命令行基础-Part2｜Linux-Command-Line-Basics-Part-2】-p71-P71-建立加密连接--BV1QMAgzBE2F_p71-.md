# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p71-P71-建立加密连接--BV1QMAgzBE2F_p71-

Hello all students Well guys， this is a super important lesson here。

 We're going to leave our connections encrypted。By default。

 My SQL does not have any type of encrypted connection and unlike Postgress。For example。

 which already comes with encryption enabled by default My SQL。

 we don't have to do this in the settings after installation。Okay。

 so to see whether it is encrypted or not， just use the command show variables like SSL。

You can see that all of them are disabled by default and we don't even have any type of key。

Our authority certification nothing like that， so by default。

 never use my SQL without any kind of encryption。Yes， so never use it。

And one more security tip for your MySQL for your database。

So let's first generate the enabled keys enabled in mySQL there in the settings。

And then use and create a user with the required encryption authentication。So get your Uuntu server。

You can run the command here SQLline SSDline， set up as a command from MySQL itself。

Client that can now generate all my SQL encryptions for you。So you create this command here。

It already gives you a 2048 bit RSA key and a private key。Here is a client key and a server key too。

So it is already generated automatically， you can run the fine command to see where these keys are in our Uuntu and by default。

They stay there and live。So let's go inside that directory there and live。If we go in there。

So here are all the keys for your MySQL certifications。So these are the keys we're going to use。

So first， we obviously need to enable there in SQL debug CF。Okay。

 if you go here to the default file that it generates for you down there。

 there is already a session here。Of security。You can see it here。So what are we going to do。

 let's create some extra settings here。So let's generate the key configurations here。

 put the full path of the key。So we have the authority certification。We have the key。

 the server certification。The key is to require all client server connections to be secure。

So we obligatorally require all connections to be secure so that， if intercepted。For example。

 with a wire shark， for example， it may be difficult to discover。There are the commands， all right。

 so this is what we have to set up。Let's save， let's get out。Obviously， do a system CTL。

 restart my SQL and now enter required mode。So it's not like rootot and root。

 you will be able to log in without SSL。Another reason for you not to leave route accessible even on your local network。

 but only as。Local host itself， so here's another reason。So， for example。

 but at least Ru is being like this SSL mode。Let's enter the password here and press a slash。

S an inverted S， you can see the connection here。We are indeed using our connection。

What if we run that command that we ran there from the Va show and it is now authenticated？

It's already like this， our encryption keys are working perfectly。So look here at Open SSL， yes。

 the full path of certifications。So it's already working， including our current connection。Yes。

 and a connection encrypted with Shah 256 hash。So what are we going to do。

 let's create a common user， right， who has the obligation to authenticate an SSL mode。

So let's for example， create Use password。His domain is access and the word SSL will require him to access it in a mandatory way。

Secure， otherwise you will not be able to authenticate， let's create a database here。

 example as Grant or to the database。Example for the user we created now the SSL test。

 let's flush it and test it on a client。For example。

 let's give an IP space SIP Space 20 tower server machine。So what are we going to do。

 shall we run the SQL command in the tests？The SSL test username minus P we will put host on our server here IP20 minus P。

Zero6 and the Dash SSL。If we， for example， don't want to put it in and try to authenticate。

 it won't work at all。Access even with the authorized password。Why， because we need SSL connection。

It is a must have， it is required， then we were able to authenticate successfully。

If we use the SSL option here， you can press the backslash the S to check。

Encryption is thus being used。So guys， that's it。A simple。

 easy way for you to understand that secure connection is encryption， it is the basics of security。

In any type of system， including the database。So that's it， you guys liked it。

 Let's move on to the next lesson in our MySQL course。



![](img/7831e97db673205fab69e4b5a5d99fd2_1.png)

![](img/7831e97db673205fab69e4b5a5d99fd2_2.png)