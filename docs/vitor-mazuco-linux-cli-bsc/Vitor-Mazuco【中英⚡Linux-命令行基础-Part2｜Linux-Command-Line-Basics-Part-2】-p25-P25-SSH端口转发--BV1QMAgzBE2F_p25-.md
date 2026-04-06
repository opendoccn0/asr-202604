# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p25-P25-SSH端口转发--BV1QMAgzBE2F_p25-

Hello all students How are you all Wow， today is a very interesting class。

 so let's work with SSH port forwarding， or in Portuguese port forwarding。So guys。

 how can we use port forwarding？With SSH Gu， so this is very simple。

 this is for you to make a tunnel。From application ports from client machine to a server machine or vice versa。

So instead of you using the default port。Or you open ports on your server so you can access a type of system。

 a type of software， you。You can use Port 22 or the port you changed from your SSH。😡。

For you to tunnel applications， whatever they may be， VMC databasebase。Anyway， S， anyway。

 any kind of mechanism of your system。So you can， let's say cheat。

Your machine and instead of using your local port， you will use the local port of the other machine。

From the server machine。I even left a drawing here for you。

So I suggest you read more about the theory of SSH port forwarding in our slide。

But I'll show you how it basically works， we have a client program here， it could be， for example。

 that we are going to do a test on the Marty B clientient or the Marty B database。

So here we have a client program that accesses Port 330 by default。

 which is the default port from the Maria DB or MySQL database。

 and you have already used SSHL before， which is for you to use port forwarding。

So you use this command here on your Uuntu or some other type of machine。3306。

 Col Local Host 12 is your machine name or host name address。

IP of your server machine It would be our password before everything is running on port 22。

We didn't change it or if you changed it， then just use the minus P command。

But in this case we will not change in fact， if you use port 3，306 on your Uuntu。

 you will use local port 3306 from Stoos， so guys it would actually be a mechanism of let's say。

ex protection for your system， so you don't need to keep releasing ports on your server。

 thus avoiding some type of attack。A type of mechanism for you to cheat the system。So guys。

 let's do the tests with Maria DB so we can understand better， so we have two machines here。

 my S and my Uuntu here。

![](img/38cff22fa423866a5ed984b3439b1759_1.png)

So here we have it， Mayubuuntu is My Sos machine。Tomorrow will be my server。Okay。

 so I'm going to install a Mariety B Ser on it and through you， instead of me using it here。

In Mayuuntu that command for you to use on port 3306。Define or said your host。No。

 you will use it as if it were a local port with host local hosts。Then， with SSH already enabled。

 we will open another type of terminal and connect to the Stoos machine in this way。Locally， so guys。

 it's a very interesting resource， very interesting for us to use in our systems。Do SSH。

 and believe me， guys， it will provide much more protection for your system than you just releasing ports。

In your system， all right， so let's take our Sanos machine here。

Let's first put it in the Maria D B Reositories。Remembering that all these commands are on our slide。

 OK， let's edit the Stoos Repoitory file so we can install our Maria DB。

Let's actually create a file Okay， let's define Maria D B here， the IP address。

Let's install version 10 of DB。Let's save， let's go out。

 let's do an update and install both the Maria D B Ser and client so we can do it。Here are the tests。

 then he will install the action so we can save time。Let's go back here to A Uuntu。

 let's install A Uuntu， just the client。Okay， we are not going to install the database server。

 let's come here and Ubuuntu Maria DB clientient only。Okay。

 you can see it here if you are going to install MariaDB Server， I don't want a DB server。

 I just want a DB client which would be the client of our client application。

So let's press enterter here so we can run it。Let's do an app to get Upd here。First。

We can already save time while we are here installing， we already install it on our Uuntu。

Here we can also see if it is working or the client version。

And not the server version Let's test it here， My SQL P is already working， Do you understand？

Here is our Uunntu client。Let's wait here for our CSS to install Maria De B here。All done。

 you've finished installing it here。Now guys， let's make some settings on our machine。

 let's enable it。Because by default it doesn't come with a password。

 so let's enable a DB here so we can create a root password for our database。

So if we want to authenticate， we have to run the command。

You can see that he enters without a password， but he is less route。

 we need to set a password for it， because there is no password there either。

 that's also complicated。Let's run the update command， let's put a password here， 1，2，3，4，5。

6 This is our Maria D B Ro。Let's give a flash privilege。

Remembering that these commands are a little different from MySQL。

 MySQL sets the user in a different way。Let's mention here。

 let's see if it will ask for the password。123，456。 All right， I tried to log in without a password。

 it blocked me。Now with password， he entered。Remembering that only root users can log in via local host。

Don't forget that， In other words， if I want to access remotely as the root user I won't be able to because my port。

3300 it is not open， okay， it's not open for remote connections to my database。So， guys。

 here at 102 everything is fine now what we have to do， guys is open a tunnel。

Open an SSH connection on port 22。Then we change it again if you are using another port for your SSH。

You just have to define it with the IP， but in this case we will use the default Port 22。

 then you will run the command here SSH。Let in here。

I copied the command here so we can save timeSSHL。Here is the secret to port forwarding。3306。

 which would be the default Mariaty Bport for the local hostt database， that isM。Local IP address。

 33006es from our CS Local port。Source Port destination port is the IP address of my switchitch。

 then you will press enter。Enter the password all done I'm logged in Okay。

 so here it is You are already logged in directly Now what we need to do。

 guys is open another terminal for Arubuntu。Here let me open another terminal for Aruuntu。So guys。

 the door， the tunnel。It is already established。So what you need to do is log into your Ubutu and log in as if you were going to log into your database。

Data locally so you can see here my SQL。So you need to define that it is Local hostst 127001 minus root minus123456 All right。

 guys， the connection was established and I am in the Stos database and not my Uuntu1。

 because I don't。I have a database， I don't have a web server on my machine。I only have1 DB client。

 So guys， that's the secret to extra security in your systems。So you will be able to， let's say。

 bypass the applications without having to release them。Door and short， without needing any of that。

Then you can use this SSH command here with the keys， with the keys。

The RSA key exchange that we did in previous classes， or else configure a password here and leave it。

It connected directly。So that's it Okay， that works for any type of system。

 any type of application it could be in the VMC， it could be in the database， in short。

 any type of thing。So that's it， see you later， let's go to the next class。



![](img/38cff22fa423866a5ed984b3439b1759_3.png)