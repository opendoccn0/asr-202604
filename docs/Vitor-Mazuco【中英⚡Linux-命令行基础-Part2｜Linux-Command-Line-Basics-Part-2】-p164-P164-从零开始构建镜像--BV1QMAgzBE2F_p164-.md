# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p164-P164-从零开始构建镜像--BV1QMAgzBE2F_p164-

Hello to all students Well， one more lesson here This time we are going to build an image from scratch。

 You are using our Docker file here。Since it is a file that we have already studied in class in the last class1 gave a step by step guide on how it works and this time we will show you in practice how is that it works here。

 wanting multiple custom images and multiple different commands。

So let's start here by creating our file。Let's actually create a test directory so we can work。

Create a directory， any directory， a test so we can change here。

 we don't confuse our Docker file files and we will create。Here another directory or MKDIR1。

 so we can create here so we can not use any type of。Problem with it let's create a Docker file。

 our first Docker file， so the name is this one Docker file with a capital D and it doesn't have any type of extension Let's not go your favorite text editor。

You can use any text editor， I'm going to use ViIm so we can create。

 so it will be very simple to be able to test ours here。DockerFile， What are we going to do。

 let's use from。If you were seven or eight？Anyway， or any other type of Linux image you want to test here。

 Uuntu， for example。

![](img/3177d0b59da2091376a96e4397c31833_1.png)

![](img/3177d0b59da2091376a96e4397c31833_2.png)

Anyway， Debian OK anyway， you can create whatever type of system you want。

 and let's make it run a command right here on Linux。In this case here it is from S。

 so let's do aW get installed here。That's all， let's save， let's leave an LS here。

Our Docker file is here， and how can we execute it。

 Just run the Docker Iage build command and we will be able to create it。

 we will first create the name that we will put minus T as the name that we want with。

A full stop there， lastly， more or less， if ready。Now let's wait here。So it will download Ss first。7。

 in this case here， which is the image we want， then S。



![](img/3177d0b59da2091376a96e4397c31833_4.png)

And ours is this little guy here who is downloading。

Let me see here in the tags in version 7 until tell the S8 version 7 it even has up。

I think that's just the kind of fun， so here are the images we want。



![](img/3177d0b59da2091376a96e4397c31833_6.png)

And after that we did what we ran our command here， as you can see， it's an install。

So we're going to install W7 inside our Sos， so it's here， it's going to do the installation。

 normally。And that's it， so we officially have a hub inside our Uuntu。

So look how cool Docker has this kind of possibility。

We can work with different types of Linux within a single Linux mother。In this case。

 the base would be Arubuntu。Basically it would be this if you also want the same result。

 you can also use theBuild option minus T minus F for U。Be able to indicate your file。

 as we have already done this， so our command will already be created again。Okay。

 but the option for you to indicate your Docker file， the Docker file using the optional one here。So。

 if you want， for example， to build another type of file， for example， another。Type of configuration。

 you can see that this is how we do it here。So it's always the same pattern。

 we even have our successful one here， you can see that it was installed successfully。

 including our ID here， which was marked as S。Our tag here， in case we want， for example。

 to demonstrate a Docker file with several steps of。Construction we can， for example。

 create a C type file to be able to test， we can see how it works。

 it works Let me go back one directory here。First， let's create a C file。Hello。

 it's a file with C language so we can run it to see how it works and if it will run here。

Let's create our file that will paint the traditional hello world。

And let's create another Docker file， another Docker file。Let's create another Docker file here。

 this time a little more complex so we can understand it。So let's copy， let's download our Alpine。

 which is our plan， which is our Linux。

![](img/3177d0b59da2091376a96e4397c31833_8.png)

Live， which is very good because it can save a lot of space。

We will see this later in the size comparison。

![](img/3177d0b59da2091376a96e4397c31833_10.png)

Then it will run a run command， which is an apt command。Oh， APK update， yes， or we have both here。

 R EAPK， and it will add here。Our SDK will update。Actually， RSDK。After that。

 it will run another run command， which is the creation of the app directory。

Then we will work inside the app directory。Let's copy our app， let's run our MKDIR bin。

 let's create a MKDIR binI directory and let's run it。Let's compile， in fact。

 our HOC file there in our file that we'll basically call our binary here。Hello。And with that。

 we will be able to call our file right away。Which is ours， Our hellello world Okay。

 so let's see how it works。Let's save it here。Let's call our file here。

So our Docker image build hello world。Then pressentter， it will download our Alpine。

 it will update our。Direectctory of our Docker， right？This is the APK update。

So you can see that it is already working here successfully。

 you can see that even here it is running in， that is， it is running。So he has our ID here too。

 our unique identification here， so there you go， it's running correctly。Moving on。

 here we have our RunMK app， so we create a new directory and change it to the app directory。

We have our copy command， we run the BI command again and call GCC， which is our compiler。Of C files。

 OK， and see if he showed us our command。Hello world， here is the bone。And finally。

 our successful completion of our file ends here。Okay， so everything worked out。

 here everything worked correctly， including in our file。Here's our check in for our LC。

If you go see here the， our file here with our Docker file has been successfully created。

If we compare， for example， our image， here we have our hellello here， which was created。

Also successfully， so you can see it's approximately 178 megabytes。Which is very big。

 because this image contains not only our binary， but all the tools。To compile。

So imagine if we had used， for example， a heavier system。For example。

So it would be like taking up let's say space for nothing OK。

 but our GCC is a bit heavy when compiling our source code。

So it's actually going to take a little while， it's a little heavier。So if you want to work。

 this is how we can make it work。If we want to change， for example， our Docker， for example。

 change R。Our configuration make it more revised， let me erase it here so you can see and visualize。

So we have a more interesting way which would be our Alpine build that we have here， a。

T7 based build on T7 version， but it doesn't install the SDK， it just copies the binary from Mar。

Construction So our build has our run， our commands， including a broken one here broken between。

Quotation marks breakingreak the line there follows that pattern。We have here R from Alpine T7。

 and we have our copy that we have here too， are from right， which？Is where he uses our final image。

So if you want to test again， you can run our file here to leave a little。Lighter。Let me see here。

 it's already run， it already works correctly， the same image as our alpine。

But this time we managed to successfully run our file in C， and we will compare ours here。Size。

Let me see here， let's do an LS here GrHello World。Look how cool it is now much smaller。

 so 1178 MBgabytes to just4 megabytes。So if you see that we really had a very good reduction。

Because imagine if I have a lot of blockers。Hundreds of dollars so that really makes a difference this is because we are only working with C in the image。

 for other types of programming or other types of programming languages， then we can。

Have a very good reduction so Docker is very good for this， so。

 besides being easier for us to handle， we can run files in C in a more efficient way。

More economical here in our configuration。If we want to create our backup file， for example。

 MKDIR backup， if we want to save the file。Here we can run our backup file with the Docker ImageSave Command in the backup directory。

And successfully configure our image here。In case you want to carry it。So if you go to view。

 we have a tag here。If you go to the backup directory， let's see。

Here you can see that it is our tarball file。We can view it here。

We also have the load in case you want to upload our image。

So let me see our load file here in case you want to load it。You can also carry it too。

 in our archive。So this is a way for you to be able to use the load command working from a backup file。

So if you want to back up your boxers， this is how it is done。And then just use your Docker normally。

 as we have already used throughout our classes。So guys， that's it。So you enjoyed it。

 so this is a way for us to work and create Docker from scratcht with the Docker file。

Making all our settings， finally， so we were able to understand quite a bit about the interesting commands and how they work。

So that's it。If you have any questions， please ask them on our course forum， Hus to everyone。



![](img/3177d0b59da2091376a96e4397c31833_12.png)