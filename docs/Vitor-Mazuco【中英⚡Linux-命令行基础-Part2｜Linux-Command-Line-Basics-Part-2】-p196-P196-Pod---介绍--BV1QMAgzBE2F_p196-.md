# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p196-P196-Pod---介绍--BV1QMAgzBE2F_p196-

Hello students， how are you？This time I will give an introduction to jars in our Kubernetes。

 but in more detail。Then we will create several classes with this type of subject， let's review some。

 some concepts， some various concepts。Let's review again。

 we will add some step by step classes about pods， including reviewing other types of subjects。Also。

 so we can go into more detail about Kubernetes here in our course。So some things I will repeat。

 I'm going to do it all again， some demonstrations， but it's necessary for us to be able to。

After I took several classes here， a little practical。

 but they are short and don't have much of a concept that we applied。

 but this time we'll start with pods， which is the most important part here。

Our whole concept is basically pods。As the name suggests。

 it is a group of one or more containers with shared storage。And with network resources。

 it also has a specification of how to run our containers in our cluster。So the name itself says it。

 he can't， it comes from the case of a group of whales， which is an allusion to the Docker symbol。

So when a PoOD's content is always co-hosted and cosuled in a shared context。That is。

 it models a logical host， a specific physical machine， and it contains one or more containers。

Obviously there is much more， because the point of creating is to have multiple application containers of multiple applications that are coupled together。

However， they are small applications with a small infrastructure， so they can， for example。

 divide resources and ensure the reliability of that system。

This is the main point of how or why this type of concept was created。In other words， we have one。

 two applications here， this is all a pot。Here we have an application for an FTP server。

 it's a web server， a website server， both are in the same pot using the same disk。The same volume。

 of course， here， however， when a container， for example。A web server。

 or the FTP server in short has some excessive memory problem， for example， and we have to ensure。

That application does not use all the memory allocated to it。

And we also need to ensure that this type of application does not harm another container that was created。

So if you have any kind of problem， memory problem， CPU problem， in short， any type of problem。

 it cannot affect the environment， so to speak。The macro is a macro， so the environment we have。

 it has to be just a local problem， and he can't even stop our entire service， that is。

 our entire pot。So he has to cause a problem here and remain isolated。

So this means we have greater reliability in our operation。

This ensures our reliability in our operation， because it does not affect other types of application。

And we can resolve it locally and punctually， without affecting any other type of。

Service that is in operation。This type of logic is basically the smallest implemented unit of computation that we can create in。

Manage within our Kubernetes。In other words， containers cannot always be on the same host。

 but they can create。Your O B group， which shares some Linux namespaces and also uses the resources of。

Isolation that Docker has such as IP addresses， road names， among others。Okay。

 obviously you can use pods on different physical servers。Obviously， this was also created for that。

Furthermore， in previous classes we also created our Po O U Po manifesto。



![](img/0d0a1caab6ce159139e453c4b46c4b72_1.png)

Template， which are those neon type files， which can also be made in JO type。

But we use practically the format that we can use， leaving it written， that is， leaving it。

It registered with all the details， making our system also more reliable and easier for。

It's administration In other words， we leave it in a declarative way， everything registered。

 we've already done it， but let's go over it step by step again。

We're going to go back over some concepts and add new commands as well and new techniques as well herein。

A Kubernetes。So that's it， let's continue in the next class we focus。

 let's talk in more detail about this type of subject。



![](img/0d0a1caab6ce159139e453c4b46c4b72_3.png)