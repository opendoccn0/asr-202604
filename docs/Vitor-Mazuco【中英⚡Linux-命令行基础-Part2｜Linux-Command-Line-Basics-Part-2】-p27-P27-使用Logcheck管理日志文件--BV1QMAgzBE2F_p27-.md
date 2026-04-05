# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p27-P27-使用Logcheck管理日志文件--BV1QMAgzBE2F_p27-

Hello everybody， How are you all， guys？Today we are going to talk about how you can remotely secure your Linux server and our session。

Will be predominantly in the form of。Let's talk about SSH。Guys。

 we are going to work mainly with this type of widely used protocol。

 which is actually called Security Shell SSH It is widely used to log into remote systems in a very secure way and is the most widely used method。

To remotely access all types of Linux systems， So Linux uses Open SSH by default。

 which would actually be an open system in the SSH protocol。It is available for Linux， Soeris。

 free BSD， in short for several types of systems， so they use this type of protocol OK and some of the systems already come installed。

 including。O Rocky Linux， it even comes installed by default。This type of protocol。

 other systems we have to install separately， then you can run some commands to install it and allow access。

For example， here we have a public network that would be our internet network。E or SSH。

 it runs by default on port 22。Just like the Apache port of the engine runs on port 80。

Or this one running on port 22。We will look at this in more detail， so if you want， for example。

 to access a system and a server， a machine within a。Internal Network you can use SSH for this。

 not only the internal network， but remote access from your。Linux Server。

So to install it for Uuntu and Deian， just run the command app to get install open。

SSH Ser is for Red Hat feddoa。Finally， just give the command installs Open SSH server and start your service and the services。

SSH is now ready to use。So you can do as I came here to find out what his IP address is。

A 210 is to access the command SSH route at IP address and Pressent。

Enter your machine's password and that's it。Here you have correctly accessed your Stoos machine。

If you want to access only via root， you don't even need to put the root at sign， just put the。

IP address， which also goes directly to the root user。If you want to specify a user type。

 you can put user within its sign， for example。IP address Loin was done for both Ubutu from Uuntu to Santoos。

The commands are exactly the same。And if you want， for example， to change the door， which is。

 in my opinion， one of the first， SSH security things you have to know that you have to be aware of as you change。

The standard port， especially if you are going to work or if you are going to leave this type of machine or。

This type of server exposed to the internet， never use the default port 22 OK。

 that's an extremely forbidden thing do not use Port 22。

 do not use default port on your Linux server。So the first thing you have to do is edit the file there in SSHSSHD like this ConfigG TA then。

This here is a default file for you to edit。V SSHSSHD Config。

Here we will change the default port 22-22000， this is at people， and if you use high ports。

 it's up to you to use it in your own way， in your Linux， that's fine。

And since we're working with Sos， it's a little more annoying for you to change ports。

 it's not just a matter of changing the port and restarting your SSH。

You don't need to do anything else as the notice here tells you。So let's save it here。

Then we need to change the port only our Santos fedora。Anyway。

 you will have to install a little program from Python's policy corere U。

Remembering that all these commands are on our website， I already have them installed here。

 then we will run the port command and the port number that you change。

 which is also included in this command。There in the file。So let's enable port 22000 here。

 and let's also enable it on the firewall， we know that we know that sea has a slightly more advanced firewall system than Ubuntu itself。

Now let's reload our firewall and then go to the end and reload our file。SSH system。

Remembering that the port is port 2200， then we can come here and do the SSH test minus P2200 Route IP address。

Pressent。All right guys， you've been logged in here on a different port in Ubuntu， it's much easier。

You just need to edit the file， it's the same file we made on Stos， which is the SSH configd。

Changing the port here is fine， just press enter。Now restart the service， right？

From from your Uuntu and you can log in directly from any type of Linux on port 2200。For example。

 let's come here SSH Rootad。You will see that the default port is no longer connected。

 so it has already been changed less than P22000。Here look， once the connection is made， that's it。

 folks。The connection was made successfully we changed the port， this year， folks。

 is the first security step you have to work on in your Uuntu Linux。Anyway， so guys。

 we also have other types of configurations that are also interesting。

 such as if you want to disable as Ro user， then you can come here in your Uuntu here or in your。

Central， whatever， and come back here in the configuration file。And by default。

 the root user is enabled on all systems， including Sento Sububuntu。Debian。

 so you need to remove this enable by default。So you come here， allow root login in。So guys， guys。

 by doing this you will be blocking the root user and we will restart the service here as well。

All right， let's see here， give us service SSH restart tower System so we can restart the system。

Then you will no longer be able to log in as root He may even give you the password here。

 but you can see here that it will not be possible to log in as a user。Root no way。

 so you will be giving an extra layer of security to your Linux system。

So you have to come here using a common user， for example，001， for example。You come here。

 then you can enter the system。So， guys， you also have maximum security， do not use it。

 the root user as Loin is directly on your system from your SSH。And yes， common users with it。

 you will be adding an extra layer of security to your Linux system。And guys。

 one last important tip here is for you to come here。Let's go back there in the configuration file。

 use the commandHello hellello Use allow group。Let me see if it's here by default。

 it does not have then you can come here Always use two Guy Protocol2 like SSH。

 but it is already enabled by default， so I don't need to leave it change。So guys， if you want。

 for example， to allow it， if you have many user accounts or groups within your Linux system。

 you can allow。Remote access allow or deny only for some types of users or specific groups too。

Your system This is already common users， rootot user does not enter。

 there is already a specific field for this， they are only common users。

 and how do you manage to make this kind of modification you can use the Allow users's command。

 then you define here between spaces which users of your systems will be able to access your system。

So you can use both types of users or groups。Then you can use the Allow users and allow group system command so you can give permission。

Now for you to deny， so in addition to the Hello permission， you can useD users。If you want to。

 then you can come here and use the user's command。Between spaces， the names of your users。

 and also how you can deny users。You can deny groups which is more practical。

 you don't need to keep denying user by user， so an interesting way for you to manage your system from your SSH。

 making it increasingly。Save okay， guys， another type of security that is also important that I want to leave here。

Emphasized for you is to use the Listen address， that is， you restrict the interfaces that can use。

Your SSH so you can restrict what kind of IP address， what kind of range， right？

From IP address that can access your system from your Linux， both IPV4 and IPV6 as well。

So you come here and give a listen address。This one is a very permissive mode。It is full mode。

 but you can change it and set your network to 92。224 that would be my network。

Or some type of external network of your choice， DNS， No IP in short， some type of IP arrange。

Of your preferred IP address for you to block or restrict as well。So all of this。

 people combined will make your Linux system much more secure okay。

 it will make you much more invulnerable to attacks， denial of service attacks， etc。

 so all of this helps a lot in protecting your Linux system on a daily basis。So guys， that's it。

 let's move on to the next class with more tips and security settings on your Linux。



![](img/958e45a963fcf562b5a95a4308ce3438_1.png)

![](img/958e45a963fcf562b5a95a4308ce3438_2.png)