# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p175-P175-Docker中的格式化与过滤--BV1QMAgzBE2F_p175-

Hello to all students Well guys， another lesson here This time we're going to learn how we can format the outputs of our Docker and do filtering so we can try to better locate our containers。

So imagine that we have hundreds of containers on our machine， so we need to know how。We can filter。

 so how do we do all this？So let's start here， for example。

 if we want to show only the note of our container or the name of the image or。

The state that container is in， so we've already used this， which is our command。PS right。

 which is our Docker container PS， which is a control we use so we can list our。

Containers but we have other options， for example， PS minus the1 that shows all。

 we also have the format table part as well， we can use it in a cooler way。

We have our for command or our format command， which is a command so we can try to format。Our exit。

So with this we can have several types of strings in a much more efficient way。

Because we can differentiate uppercase and lowercase letters。

 we can also make a more precise location， for example， include the minus option。

We can include stopped containers in our output。And we have here by names， let's separate by names。

 by image and by status。So here we have the name we created， the image it was based on in its status。

If she went， if it was extinct， how long ago or days ago was it turned off？

So we have these types of information here。Or if you want， for example。

 the output to be the named repository。The name of our repository， followed by the ID of that image。

 so you can use this kind of command Docker images uses format command as repository and at。



![](img/a90262ca2044746c0e561c61a519c473_1.png)

You're it to be able to locate our ID。So here we have the name of our Docker。Right， it's his ID。

 so we can filter our configuration in a much more interesting way here。

So here are listed all of our containers that we have worked with so far。So it was quite a lot。

 container types are fine。

![](img/a90262ca2044746c0e561c61a519c473_3.png)

And we also have other types of commands so we can filter in a more precise way。

So in addition to our format command， we have our filter command， which is filter and it works。

Basically with keys and values， that is the key； for example， we have the references options。

Let me show you the key here， we can use the words references。What would it be。

 which can be used to isolate an image with a given name or its tag？

We have our before command as well。We can use before。

 which would be to filter the images created before a specific point in a while。

That time is up to you to define that。So you can basically show all the containers created before that period that the value。

That you will deliver We also have the kidneys here too， which is a type of image filtering from。

 right， a certain。Moment， that is， from that moment onwards， so that's why it's gray。

 and we also have our label。Which is another type of filtering so we can create metadata in this image。

Okay， this is not used very much， but we have another option that is widely used， the DeM。

 the Dem as it were。Speak what we can isolate images that are no longer used in our container。

So this is also another option that we will show you step by step how it works。So let's start here。

 for example， if we want to isolate all images， starting with our node， then how？

That we would work with this。With the Docker Images Fs command， we use the node command。

So with this we can isolate all the images that use the image of our node that uses。

There is Docker in is Docker that uses node as a base。There we have Rs， R Alpine。

 the time it was created in the size of each one。So if you want or if you are not， for example。

 working with multiple images from the same repository。

So instead of just using the Docker Images command， which is what will show everything， we。

You can filter it with Docker images。And we can use our references， for example。

 to show all the lockers that use the Santos image。Com a tag listat， in other words。

 we only have one of the latest versions， but as you can see here。

 we can filter in a more interesting way。Or we can use our meta character。

 which would be the asteriskis colon。Le Sta， this way of configuration。

 we can show all the images that use the latest。Version。AnySo whether it's Unicode。

 whether it's a type of MongoDb， in short， all of them with the tag。

Le stack can then filter them with all these types of tags here。If you want， for example。

 to filter images set as pending。If you want to use it too， you can use it。

 remembering that everything we use， then we can use it as true mode， right， which we don't have。



![](img/a90262ca2044746c0e561c61a519c473_5.png)

None around here， false。Obviously they will all be， this is kind of obvious here。

 and we can do this too。Well， if we want to filter by date， for example。

 in some cases you want to list images from Docker。

 depending on their creation date or when they were first downloaded。Then use the before command。

 for example， if we want to use the image of Santos， which was the most recent， for example， then。

You can use our Docker image filter before command， a previous image， for example， A。

That were created before the seven。So we have all these repositories here that were created。

So there's at least four to eight weeks。

![](img/a90262ca2044746c0e561c61a519c473_7.png)

Until two years ago。So here we have all our dreams， our images created here in the past。



![](img/a90262ca2044746c0e561c61a519c473_9.png)

If you want， for example， to list Docker images created after an image。

 then we use the command since it is from D to the image onwards。For example， 200。

 there we have several here； it's the day it was created there in our Ruby Docker。

 the day it was created or last modified。Here we have all of our repositories and the dates they were created in the size of each one。

As you can see here， so guys， that's it。So this is a method for us to be able to filter and format our Docker here。

 using our commands。So I hope you enjoyed it and let's move on to our next class。



![](img/a90262ca2044746c0e561c61a519c473_11.png)