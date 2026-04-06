# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p24-P24-使用基于密钥的登录限制SSH远程访问--BV1QMAgzBE2F_p24-

Hello， everybody。Well， our class today is interesting。

 let's talk about how you can access your server or Linux machine in SSH based on keys。All right。

 guys， the keys we're talking about would actually be a token。

So you can now insert or log into your machine directly without having to enter。

The user address settings without putting the name of the password。You need to put password too。

 then you will be able to use this key more automatically to leave your connection。

People all in topography。So we're actually going to do a key exchange between the Linux machines and with that you already。

You can log in much faster and more conveniently to your system。So guys。

 to do this we need two Linuxes， two Linux machines In my case I'm going to do tests here with myubuntu and my Sos。

 which they are here， Uuntu。

![](img/8c5b355fd21e14f377f64e9e808ab7f4_1.png)

And my internet so we can exchange keys between them。So guys， this is much more practical。

 what are you wearing there， set specific username and password。

So let's see here people on our machine， here， Ar Uuntu。Let's use the command so we can；

 We have to generate the SSH key pair。So let's use the SSH Keegan minus TK command。

Would this command be here， are you going to press enter， are you， it will ask you some questions。

 such as what the path is or what the directory will be。

Will be saved the path of the RCA key if it is a root user， will it save in the root user directory。

 if it is， if you are using the home user， it is the common user。

 then it will save in the user that is。Being used， this command is here， Guys。

 the SSH file is a hidden file。And from Under RSA Pressent no need to change anything here， folks。

 he asks you a phrase that would actually be a password for that key。

So if you want to make your system more secure in a more sophisticated way， then you can。

Enter a password of your choice here in this case I won't put it， but if you want。

 you can put a password and you will have to remember it。Of that password。

 I cannot be changed later Okay， I'll leave it blank， just press enter， press enter。All done。

 the keyA 2048 B RRCA key was created， meaning it is a very strong key that can be cracked。Okay。

 a strong one is a strong key to use。And here is a randomly created image created by your Linux system。

Okay guys， you have to change the keys in your system。All right， so if you want to do that。

 we have our Sanos and Aubuntu here。I want to directly access my Sos from my Uuntu without having to create a user account。

And not even the default password that is used in SSH， so how can we do it？

It was talked about here in the directory， in the hiddenden directory。

So you can come here on your Uuntu and use the command SSH Tracingio copypy Tracingio ID。

 which would be this。Command here Then you can come here and use your Sto IP address。

Remembering that the IP address is also this one here， 192。68。1210。

So this one will be my target server Come here， That's all press enter will he log in as Ro user as root user？

You will be the root user， enter your Santos password， and that's it。

The key you created on your Uuntu is already stored on your Sto server。So guys。

 to do it or make sure it's really working， you can use the command。

SSH and the IP address of your Sos。Press enter。Look here， it was logged directly。So。

 without having to enter a password or username， you can go straight to your root user。

So this would be a really cool practice for you to make your day to day life easier so you can already do it。

The key exchange， and you can do this with any type of user。

So this will depend on which user you are going to store that key as。

So all of this will make changes to your system。Okay， so that's an easier trade。

Of encrypted connection， that's it， right people？You who wanted to put a password。

 wanted to put a password on your key。You just need to define it at the beginning of the command。

 we created the key there and put the password， so， guys， that's it， that's our class for today。

A very easy class， you can do this either on Uuntu for Sos or both to feel it on your Uuntu。

 it doesn't matter， don't change the commands， it's fine。

 you just need to pay attention to the port's IP address。The IP address of the server。

 the user you want to use， etc。Just that， so let's go。

 let's move on to the next lesson on security in remote connections。



![](img/8c5b355fd21e14f377f64e9e808ab7f4_3.png)