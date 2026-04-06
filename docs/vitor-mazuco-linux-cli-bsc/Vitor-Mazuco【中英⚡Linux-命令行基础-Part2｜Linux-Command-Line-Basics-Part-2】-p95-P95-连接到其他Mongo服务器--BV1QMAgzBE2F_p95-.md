# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p95-P95-连接到其他Mongo服务器--BV1QMAgzBE2F_p95-

Hello to all students。Well our class today is interesting。

 let's work with MongoDB Reote connections in our command here on Ar Uuntu。

You can use Uubuntu Ser or even Sos， it is already valid， well guys， so by default， guys。

 when you install MongoDB， you can't make the connection between MongoDB servers unless you are connecting via SSH。

Okay， but by default fault， people， MongoDB already blocks all remote connections by default。

 but we can change that for ourselves， can facilitate remote connection between MongoDB servers。

Well guys， said the first thing you have to do is join our MongoDB chat from the machine that we want to change。



![](img/392e16ad858ae6cc2ca7119d16815acf_1.png)

![](img/392e16ad858ae6cc2ca7119d16815acf_2.png)

Let's use the database with Underline DB； It's okay that we can make changes to user accounts。

 passwords and everything else。How can we create a user account or password。

 we can use the commandDB Create user， and we will use a user VDR password， which is PWD。

Your password for that user nothing， would it be a role？And here we have the usage permissions。

 so we have the permissions to read and write to the Couch DB database。

So let's actually create a user， just like you create users and passwords for MongoDB。All right。

 let's work through some more details about users and passwords， but it's here， look。

 and then it tells you if the username and password were successfully added。

Then we can leave here and we will make the configurations there and etc。

Let's see here the MongoDB Conference。

![](img/392e16ad858ae6cc2ca7119d16815acf_4.png)

We have to do what we said， here are the security interfaces。



![](img/392e16ad858ae6cc2ca7119d16815acf_6.png)

Well， here you will have to configure the IPs that can be accessed externally or。Even internally。

 then you have to configure your allow IP。Of origin， so here it is 000。

 you're going to leave it in a much more open way， this is not recommended in this case。

 you can network your local network， for example。If you want or even just a single external IP。

 if the case is a fixed IP， you can use that the IP too。People。

 and let's come here to the security field。Let's comment out this line here。

 security and let's add the word authorization enable here for us。

Be able to authorize the remote connection here。So security will be authorizing the remote connection through your MongoDB remotely。

It can be on another machine， leaving it much more open to connection All right guys。

 let's enter a security session Okay， let's talk more in detail about MongoDB's security best practices okay but。

Basically， it would be this， save and no。And now let's restart the Mongo DB service。

Let's do a system CTL， restart MongoDB。And let's see if it was here， the status is running。

 the MongoDB active Sta is running。So guys， there it is， our connection is authorized here。

Now we can do what we can do here， our attempt to connect to another machine。So now， guys。

 what are you going to have to do， you'll have to make the connection。

You will have to use another Linux machine OK remotely。

 and try to log into that one in this MongoDB way by external IP。So my IP here is 119280。15。



![](img/392e16ad858ae6cc2ca7119d16815acf_8.png)

I have my other machine here， which is an S； I'll try to get into it。



![](img/392e16ad858ae6cc2ca7119d16815acf_10.png)

My machine has another type of IP 92200210， and I'm going to try to make the connection remotely here。



![](img/392e16ad858ae6cc2ca7119d16815acf_12.png)

How do we connect Mongo？Except for VDR， which is the username we created less。

The password you put there in the user， the IP address and the database that belongs to the。

User you want， then you press enter。All done， MongoDB Shell version is already connected here to the MongoDB server。



![](img/392e16ad858ae6cc2ca7119d16815acf_14.png)

So guys， it's already here， it's already connected， okay， it's now fully functional。

So you are already directly from the database that belongs to the user VTorR in this case here。

So this is a practical way for you to make the connection remotely。

If you enable the connection to your Mongo DB remotely。Hey guys。

 we also have another way to make the connection。

![](img/392e16ad858ae6cc2ca7119d16815acf_16.png)

We enter our Mongo interface。

![](img/392e16ad858ae6cc2ca7119d16815acf_18.png)

This is already a local connection Start if you want to connect to another MongoDB inside a MongoDB shell。

 then you can use。The command with which to connect。New Mongo that is a new connection to MongoDB。

 then you put the IP address and port of that MongoDB。Then it shows you what has already been done。

 the connection。You give the DB， you create a DB variable with DB。

For you to connect the DB All done database connection has already been created and we are already in the MyDB database All right guys。

 so one way is two basic and easy ways for you to make the connection between。Servers in MongoDB。

 either through the Linux terminal that also serves as a port on Windows or。By himself。MongoDB。

 it is also valid in these cases here All right guys。

 so I'm going to leave the commands here for you to know。

But it is very easy for you to manipulate your MongoDB database remotely。How are you guys。

 Huugs tall？

![](img/392e16ad858ae6cc2ca7119d16815acf_20.png)