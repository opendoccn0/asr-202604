# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p138-P138-理解分片集群--BV1QMAgzBE2F_p138-

Hello to all students。Well， our class today is introductory， okay。

 let's learn a little about the concepts of how you can work with a shared cluster。



![](img/deb244284cff6b38cd1389b4a5672ba4_1.png)

![](img/deb244284cff6b38cd1389b4a5672ba4_2.png)

In your MongoDb， So I have here the official page here or in the image here。



![](img/deb244284cff6b38cd1389b4a5672ba4_4.png)

So guys how does it work MongoB Guys， it can also work in shared mode。

 instead of just using a single server， you can use multiple servers to balance。



![](img/deb244284cff6b38cd1389b4a5672ba4_6.png)

![](img/deb244284cff6b38cd1389b4a5672ba4_7.png)

To load， for you to balance data and loads across multiple servers。



![](img/deb244284cff6b38cd1389b4a5672ba4_9.png)

So you don't overload just one machine， one machine， no matter how much。Or as powerful as it is。



![](img/deb244284cff6b38cd1389b4a5672ba4_11.png)

Even so， it is possible that she will not be able to cope， so this， for example。

 avoids high query rates， right， which can quickly exhaust CPU capacity。



![](img/deb244284cff6b38cd1389b4a5672ba4_13.png)

![](img/deb244284cff6b38cd1389b4a5672ba4_14.png)

Each server and also people， if you want to work together， you reduce RAM consumption。

 input and output。

![](img/deb244284cff6b38cd1389b4a5672ba4_16.png)

Disk drives， so we prevent you from overloading just one machine。And there are two types of settings。

We have vertical scaling， which increases the capacity of a single server OK， itss horizontal scale。

 which is what we're going to work on here， which divides the load into。



![](img/deb244284cff6b38cd1389b4a5672ba4_18.png)

Several other servers and you can always add new servers to increase capacity as needed in your。



![](img/deb244284cff6b38cd1389b4a5672ba4_20.png)

![](img/deb244284cff6b38cd1389b4a5672ba4_21.png)

MongoDB All right guys， so here we have our Charets， which would be A。

 each server contains a subset of shared data。It can be implemented with a replica set。

Relica said We have the Mongos； it's okay that it acts as a query routing。

 providing an interface between client applications。And the shared cluster。

 and we have the Config servers which are configuration servers they store。

And store the data and configurations for the cluster This has been there since the desktop version of MongoDB Servers are cooperative。

 they can be implemented as a replica set as well。

![](img/deb244284cff6b38cd1389b4a5672ba4_23.png)

![](img/deb244284cff6b38cd1389b4a5672ba4_24.png)

![](img/deb244284cff6b38cd1389b4a5672ba4_25.png)

So it's quite interesting so you can have one， two，3，4，5 config servers as well。

 what is the advantage of this， read and write data will increase much more。

So this will put much less strain on the machines。The storage capacity。

So you won't be extremely restricted， just a single HD。No matter how big it is。

 no matter how great its capacity is， it will not overload the high end。



![](img/deb244284cff6b38cd1389b4a5672ba4_27.png)

High capacity。Because when you create a shared cluster， you can continue partial read operations。



![](img/deb244284cff6b38cd1389b4a5672ba4_29.png)

And writing， even if one or more servers are not available。

 then it automatically makes the distribution。

![](img/deb244284cff6b38cd1389b4a5672ba4_31.png)

![](img/deb244284cff6b38cd1389b4a5672ba4_32.png)

Of loads between one and the other。

![](img/deb244284cff6b38cd1389b4a5672ba4_34.png)

So we have this set here， simple and very easy for you to understand， we have other things too。

 here we will study what chunks would be。

![](img/deb244284cff6b38cd1389b4a5672ba4_36.png)

There are chunks， let's work forward and into more detail。



![](img/deb244284cff6b38cd1389b4a5672ba4_38.png)

What would it mean to work with chunks How you guys。

 so basically this is it I'll leave this link here for you to study。



![](img/deb244284cff6b38cd1389b4a5672ba4_40.png)

![](img/deb244284cff6b38cd1389b4a5672ba4_41.png)

But this is how it will work， All right guys， so here we have the chunks that we will learn in the next classes。



![](img/deb244284cff6b38cd1389b4a5672ba4_43.png)

![](img/deb244284cff6b38cd1389b4a5672ba4_44.png)

What would this be Okay， but let's go slowly， let's basically understand how we， as we。

 can create these types of clusters in a shared way。Ofload。



![](img/deb244284cff6b38cd1389b4a5672ba4_46.png)

Very interesting， and folks， that's it， Hus to all， let's go to the next class。

