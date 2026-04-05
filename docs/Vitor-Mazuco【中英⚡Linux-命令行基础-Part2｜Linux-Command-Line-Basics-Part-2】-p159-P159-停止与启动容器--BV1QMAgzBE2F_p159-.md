# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p159-P159-停止与启动容器--BV1QMAgzBE2F_p159-

Well guys， another lesson where this time we will learn how to stop and start our container here。

In our Docker。So how can we learn to stop？Okay， let's understand our command again。

 let's initialize our container here。Let's make it active again。And if we want to stop， for example。

 it can run the Docker command Stop Docker container stop is the name of our container that will take about 10 seconds。

To be executed。Why does this happen， Because our Docker sends a signal called term。

 this is the Linux term to the process。Main execution and if the process does not react。

It took a while。So if this process doesn't react to this signal and shuts down， for example。

 Docker will wait， it will wait for 10 halves by default and will send a QMS。

So it can be forcibly terminated and the process will terminate the container anyway。

So when it takes a little while， it's not a memory problem， processing problem， is that so， okay。

 it's a process that Docker handles on Linux。So if we wanted， for example。

 to have used the Docker ID， so it's really interesting for us to be able to get an ID。

 how do we get an ID？Just use our export container Ed command here。Here we have a print。

 the Docker container LS minus A。If we have， for example， a Docker and with that we can export。

 create a variable in。Use a container stop。Our dollar here。

 our variable here already works a bit with She script， regular expressions。

That we have already studied， including in past sessions。So after we stop our container。

 our status changes。You can see it changes like this。And if we want to leave it running again。

 just run the Docker container star container and。His name is there。

If you want to run the LS command so we can see LSL。At least the time it will be active again。

As you can see here， so this is a way for us to recover， let's say our container for us。

Be able to remove our container by ID。We have to What can you do？Erm containertain and its ID。

 which is this one too。It's also a way for you to remove not only the ID but also the name itself。

 which is trivial。So you can also remove it by this type of command。

So does Docker it has other interesting information as well， other commands that I find interesting。

You can obtain information from it， such as obtaining specific information using the Exp command。

It usually provides the ID， but if we want to use it， for example， we will show it to you here。

He's going to have an interesting exit。I expect it has a lot of information here。

 a lot of information。

![](img/667e85d31f30d47aa1d985490ec7922c_1.png)

Here we have， for example， our container ID， our Comple Id， the date and time when。



![](img/667e85d31f30d47aa1d985490ec7922c_3.png)

It was created， its test here are shish， its arguments， its status， if it is running。



![](img/667e85d31f30d47aa1d985490ec7922c_5.png)

If it is running， whether or not it is running， it is paused， restart， is it closed？Died， I wanted。



![](img/667e85d31f30d47aa1d985490ec7922c_7.png)

When did it start or when did it end？We also have our images here。

 our shish is an image so we can compare。Or part of it， noob bar a Docker do Docker。



![](img/667e85d31f30d47aa1d985490ec7922c_9.png)

All our tests here。His name，We have our restart count， How many times did he restart our Docker？



![](img/667e85d31f30d47aa1d985490ec7922c_11.png)

![](img/667e85d31f30d47aa1d985490ec7922c_12.png)

The platform it is running on is a Linux platform。Among several other types of settings。

 such as host settings， network settings。

![](img/667e85d31f30d47aa1d985490ec7922c_14.png)

![](img/667e85d31f30d47aa1d985490ec7922c_15.png)

We have other DNS information here。Of volume。

![](img/667e85d31f30d47aa1d985490ec7922c_17.png)

Finally， several other types of interesting information。



![](img/667e85d31f30d47aa1d985490ec7922c_19.png)

Here is a lot of other interesting information that we can use。

So we have a lot of interesting things here。If we want， for example， to filter a message。

 for example， use a filter。Let's filter his status。

So the less FF filter option so we can define an expression filter here and collect some。

Specific information， such as its status and the status of our Docker。If he is with us。

 he has already shown whether he is running， start running， whether it is correct。Okay。

 either it is paused or request a restart or if it is dead。If it is closed， then finally。

 so we can filter what we want， what we desire。So， this is a way for us to be able to filter and take better care of our status。

 of our Docker。So guys that's it， then we learned how to shut down。

 how to pause and how to initialize an image in Docker。



![](img/667e85d31f30d47aa1d985490ec7922c_21.png)

So let's continue our course here in the next classes。

