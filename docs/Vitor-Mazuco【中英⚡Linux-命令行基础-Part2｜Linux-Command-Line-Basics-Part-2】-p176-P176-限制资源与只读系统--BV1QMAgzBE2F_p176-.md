# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p176-P176-限制资源与只读系统--BV1QMAgzBE2F_p176-

Hello to all students。 How are you all Well， today's class is going to show you how we can achieve or limit resources。



![](img/a8fb5aedbc76c7f30e8899d638453176_1.png)

Which are consumed， for example， with memory and CPU resources in Docker。

 this is very important because we can limit it and have better performance。Obviously。

 on our computers， on our servers。So you have multiple CPUs there。

 you have multiple dockers on a single CPU， on a single machine， so to speak。

 especially if it is a cloud machine where all memory and CPU resources are added to the costs。

For our client， so we can limit that。So a simple way for us to be able to limit our configuration is to filter。

 we can。Use our memory command here。So both for me and CPU as well， so， for example。

 let's upload a Docker here with the Ubuuntu image and the maximum amount of RAM memory that。

It can consume as 512 mebytes， okay， so let's see how we can do ours。First。

 let's do our installation， our machine's name。Stress test we can do the tests here。



![](img/a8fb5aedbc76c7f30e8899d638453176_3.png)

Let's download the latest version of Uuntu and install it inside our Docker that we just created Do here。

 our stress， we can do CPUU usage tests。

![](img/a8fb5aedbc76c7f30e8899d638453176_5.png)

![](img/a8fb5aedbc76c7f30e8899d638453176_6.png)

![](img/a8fb5aedbc76c7f30e8899d638453176_7.png)

Shall we do the installation let's app installall updatedate app install here on another machine in another terminal that is not in Docker。

But rather on the terminal of the real machine， on our Linux， we go。Let's visualize it here then。

 after we selected。We entered his little key。How can we do this？Here in our terminal。

 we will run our Docker stats command， so we limit Docker stats here。So we limit it here。

 you can see here the 512 megabytes， right， that's what we manage to limit here the memory that is being used now。

These numbers are updated on the spot。They are updated consistently or constantly。

Here is the percentage of usage in the memory used at this moment is approximately4。 half megabytes。

It's too little for 512。Shall we do a test， let me decrease it here。

 so here in our command I'm going to run a command here and you'll see that it doesn't。

Will never exceed this value of 512。So let's use the stresses4 command here and notice that it won't go above 512。



![](img/a8fb5aedbc76c7f30e8899d638453176_9.png)

511 has arrived。It never， ever went beyond 512， as you can see here。Our stress is still working。

 but we limited the RA consumption here to just 512。So as you can see。

 it will never go beyond this value。Here the memory is at 99% 9%9 finally。

 so we never reach our value and we never go beyond that。



![](img/a8fb5aedbc76c7f30e8899d638453176_11.png)

So this is very important for us to be able to visualize， that's fine if we want to。



![](img/a8fb5aedbc76c7f30e8899d638453176_13.png)

Just to finish this lesson here， create a container for reading only or the file system。



![](img/a8fb5aedbc76c7f30e8899d638453176_15.png)

Read only So， for example， if some kind of hacker manages to get into our container and change some kind of。

Of application maliciously， we can replace our binaries。So how would that work in this case here。

 so we use our Docker container that we created？A read only system， and we enter our key。

So we go in here in our configuration here， in our tests， and let's do it here。

Let's run a Docker exec， let's execute what here on the Read only machine。

We read here as the name of our machine that I need to write。She's just her whole system， she。

 only she， and for reading only， in other words， we cannot create anything within it。

And let's go into her little house and run an echo command， that is。

 createate a TXT file with this content here。You can see that it will give an error and here it cannot be created because the system。

 our Docker system。It is a read only system。So with this we can change this and leave it in Read only mode。

 that is。Read only the contents。For example， a Read only database。

 I don't know some type of information that you do not want to be changed in any way。

So you can change that， and in this configuration everything is fine， so guys that's it。

 so I hope you enjoyed it here。Questions， queries and suggestions on Docker topics can be made on our course forum。

Hugs to everyone。

![](img/a8fb5aedbc76c7f30e8899d638453176_17.png)