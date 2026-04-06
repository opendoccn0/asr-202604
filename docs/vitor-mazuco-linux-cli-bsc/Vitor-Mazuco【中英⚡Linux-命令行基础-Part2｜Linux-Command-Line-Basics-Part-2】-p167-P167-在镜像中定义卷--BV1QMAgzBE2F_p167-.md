# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p167-P167-在镜像中定义卷--BV1QMAgzBE2F_p167-

How are you all， Gu Well another class here， this time a comm class。

 let's learn how we can define volumes and images， in our docs， in our containers。So when we start。

In previous classes， when we use our file system， our container is made with our own immutable layers。

Images and also if we want to create a washable layer， we can do that too。

But there is a way for us to define the volumes。And our Docker with a change through our Docker file。

Remember our Docker file， so how does this work？You can use it within our file here。



![](img/8fbb2aaa896970c4f143007e8ae0440d_1.png)

I'll show you here。This is our kind of setup。So inside our Docker file。

 we can see or define the volumes that will be worked on。In other words， the volumes， the data。

 that persistent data that we created in previous classes。So our keyword is volume。

And put the directory you want here， but not only that。You can put the directory here。

 multiple directories separated by commas， in case you want to work with more than one directory。

 or between brackets as double quotesIt is also possible for you to work with this type of configuration。

Okay， so let's look at an example here。How does this work？If we work with MongoDB， for example。

 in our Docker， we can see that it uses。

![](img/8fbb2aaa896970c4f143007e8ae0440d_3.png)

More than one。And a directory。So let's see the Docker image Mongo here。

Let's use the lesss St version。You can use the latest version here。😡，And then we'll do it here。

 let's do an inspection， an inspection， a check on our image with our format parameter。

We can extract which volumes they are working with。

So let's wait for it to download our file to extract it。All done。

So we have now successfully downloaded it。Now let's see that by running this command。

 we will use the Docker imageage aspectpect In command。Let's leave it formatted with the type。Yes。

 and you can see we have two volumes that they're working on。One would be our MongoDB databases。

And another would be our Mongo DB database settings。

So there are two directories here that they are working on。If we come， for example。

 to run an instance of MongoDB， this in the background。So how do we do it？

Let's run our Docker Run name command。Let's create a name for our Docker here。Less than Mongo。

Now we can use the Docker Contain Exp command to get some information from our MongoDB。

That we created， so let's use our Docker command。Let's leave it in JO format to make it more readable and we'll visualize it here。

Well， we have two volumes， you can see here two volumes our ID and our name of R。Volumes。Where is he。

 inside our Docker data and Config DB？And the other one in the source is the real path， so to speak。

Inside our Linux， in this case I'm using Uuntu on my real machine， they are there in Docker volumes。

There are all these numbers here。Data this directory here in our database is from our MongoDB。

Let's visualize， let's go in the directory and。Here it is look， In fact。

 all of our content do you see here， so here are all of our contents from our databases。

This is where the configgged DB would be， which are the settings。They are here。

Within this path of our Linux， we will change here。Let me see， there's nothing here。

 we didn't make any changes， but it exists。So guys， that's it， so。

 just so you can visualize how our volumes work。In the next classes we will explore how we can configure our applications and executions。

Of containers and the process of building a container image itself。So we'll look at that later too。

 how can we change more things in our Docker？So folks， that's it。A simple class， a quick class。

 but quite functional here， with a lot of information。We will continue our course there。

 hugs to everyone。

![](img/8fbb2aaa896970c4f143007e8ae0440d_5.png)