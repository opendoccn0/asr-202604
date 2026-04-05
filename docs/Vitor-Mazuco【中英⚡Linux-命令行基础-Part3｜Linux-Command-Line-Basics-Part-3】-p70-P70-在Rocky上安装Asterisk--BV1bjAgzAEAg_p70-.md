# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p70-P70-在Rocky上安装Asterisk--BV1bjAgzAEAg_p70-

Hello to all students， let's now install our asterisk。

I'm going to use a server with Linux installed here， you can use 100 or a Red Hat， no problem。None。

 as long as I have the same version， version 8， you can use other versions。

If I go to a newer version， I can even make it available in our file if there are any changes。

With versions later than that， that's fine， but I'm going to use Linux。

 which is a server that works very well with our asterisk。It will run very well。

 our server for the sake of its stability and security。

So the first thing is to update the system correctly， update here and then install Vim and WGet。

It is important that you install these two programs so that we can download the repositories from Mar。

Assteris is ours on our server。After that， we will disable SE Linux for now as well so as not to get in the way too much at the time。

Of the installation。It's temporary， just don't go to your SC Linux and disable it。

It leaves it in disable mode。How is it here， okay， this is important to avoid problems during installation。

Then we will get her licensed。And also enabled Disable firewall。Stop it， in our firewall。

 which we will later enable and configure correctly step by step。

And given in its six here to give a total restart。Okay， just run the command here。And then later on。

 in the safety section class and everything else， we will show you step by step。Step by step。

 how to do it。So you won't stay too long， this class is very tiring， but I got it done。

Just restart our server and let's go。Well， first thing。

 let's install the IPL repositories on our Linux or in your senses on。

Your red hat doesn't matter as long as it keeps the same version。I'm going to use version 8。

It's a very stable version and is working well。Then we will install our power tools here。

 which is this one。Set enable Power toolsols。Important here we will install the developer tools because we will do the configuration。

Of our asterisk it requires a lot of sea language programs， so do this command here。

The  developer tools are the files， so we can compile our program easily。Right。

 without having any kind of problem。There are several programs that we will use here。

 several libraries， languages C， make， net， we will use。Also here our GCC Anyway。

 we will use these things， so now do the complete installation， here on our server， our Linux。

Here is installation， he will do the installation。Everything is fine here on our server。

Our programs completed successfully。Okay， it took a while， now let's go。

Let's install our repositories here。So enable it here， again， we will install Git and W gett here。

Install just as a precaution， we will install a development library which is this command。Here。

 install thevell。It's important that we leave it enabled。Okay， now that we've done that。

 let's go to our directory。The SRC here is a directory。It's not mandatory。

 but it's nice to leave a directory where we can download all our programs。End versions。

Everything is stored， our dash， our asterisk， among other things， are good practices。

 configurationration， it is not mandatory， but you can do it， so let's see here。

Let's first install our dad， of course it's a program that works very well with asterisk。

Even if you don't use dotty boards， there are some modules that asterisk needs from it。

So that's why it's important for you to install it All right， then let's see this is Linux， right？

Let's compile it now。Right， just give one。Famous command that is in C language。

 it will do the entire complete installation on her server。

That's why it's important that you don't use servers with a kernel that's constantly updated。

For example， Uuntu， Debian or servers wear the kernelel updates a lot and can give an error at the time。

Of the compilation， that's why it's good to use it like this。

 I strongly recommend that you only use red Ha servers in their forks。

Why does the kernel cause so many problems？Because the kernel is updated a lot and can cause problems。

So from my own experience， I'm going to let you know， is it possible to install Ubutu？Give。

 give and it will work。But I recommend that you only use red Ha systems in addition to having about 10 years of support。

Then you have a better guarantee of stability for you to run asterisk， but you can install it。

In Uuntu， in Debian， it is possible。Not that it's impossible。

 but I suggest it will give you less of a headache。And use a system with more stable support。

 so to speak。All good。Well， Had dad， that was successfully installed， excellent。

Now let's install asterisk。Let's go back here， one directory back， give a PWD here， give an LS。

Let's download our asterisk， I'm going to use version 18 here。Sure it's an LTS version。Okay。

 use LTS versions of your asterisk。Avoid using standard versions。Okay， that's important。

You will never put a standard version into production；

 this is not recommended at all LTS versions only OK， I'm going to use version 18。

 but if you want to use another version， here's the link。



![](img/d0e52e89217f04a64ea933e1b473f532_1.png)

You can use any version you want， an older version has a website here。What is this here。

 World releases， It has the entire release history of asterisk from version 4， version 13。

 version 1615。But I always use LTS versions。As I said before， do not use standard versions。

 in addition to having many more bugs， there is no time to fix them， so one more。

 one more warning for you。

![](img/d0e52e89217f04a64ea933e1b473f532_3.png)

So here is the warning and another very valuable tip。Well， the version installed here。Sorry。

 download it， let's unzip it， its entire version。That I don't remember。

 you need to unzip and TarzxVF asterisk and unzip it quickly。Give me an LS here。Our directory。

Let's go to our asterisk version 18 directory Okay， so there are all these files here， huge。

 but it's very simple to install。First thing you just have to do is follow it correctly。

 let's run this command here， let's install the prerequisites， so just give the command here contra。

Pay attention to the command it is in the directory that I am in Okay。

 this is important for you to know so， just to come back here， I am inside my asterisk directory。

After I unzipped it， is it there？After that， just run this command here， exactly as it is。

PressEn What is he going to do， it will install all the dependencies that asterisk needs to run on my server。

And it's automatic， it already checks what type of server we are using。

And he uses the EPL This is because it is important for you to create the EPL repositories。

It will do all the installations of various libraries that it needs to run。Okay， that's important。

All automatic these are all our prerequisites， let's put it this way， that's it。

Installation was successful。Now let's do our asterisk installation itself。First。

 let's use our configure。Our library directory is with Jason Butler enabled here。Okay。

 so let's use our configure。Then we will install the make menu select to make and from make is make Config。

So this part of the class will take a little while。If your server is very old， your machine。

 your hardware is very old， it may be that。Take a little longer than my class here。Mine。

 my configuration， but that's okay Well， once you've done that， this little image will appear here。

The customizable K symbol。Okay， now let's run our select menu。

So let's come here and run this command here。When the select menu opens。

 a small menu so we can configure some settings。By default， I already say it in advance。

 there's no need， but if you want to recompile your asterisk in the future。

 just run the same command again without， no problem， make and then make and config。That's it。

 press enter。It will open our select menu， which is a settings menu that you have already installed for。



![](img/d0e52e89217f04a64ea933e1b473f532_5.png)

Example， installations of application codec formats。

But everything is enabled by the fault or almost everything。CDR channeln drivers hear the IAX。

The Codec is IAX PJSIP， the PJSIP that we will also study in these classes。

 among other things are codeX。Here the。GSm。We have several other types here；

 you can come down here and see them all。We also have the Codec， the other one which is the G729。

 anyway， among other things， sure， but as I said， by default you don't need to change it for now。

By default， so just come here， save exit and wait for the installation。



![](img/d0e52e89217f04a64ea933e1b473f532_7.png)

It will take a while indeed， it will install a bunch of libraries and configurations。

I'm even going to take a break here in our class， but by default it will take a little while。

So as I said， if this machine is a little old， in terms of hardware and memory， it will take a while。

A little bit more than that， but don't worry it will work as long as you run exactly the same commands and there will be no problem。

When I finish I will come back here to our class so we can continue our installation。

So after the installation is done， we have one more command。It is optional。

 which is what is written here。If you read it， it's interesting because it creates all the files with comments。

With some examples， anyway， it's interesting to do。

 but this is only valid if you have done it or are doing your first one。Installation That is。

 if you already have files， backup files from other configurations that you are using。

Do not do this command。Now the installation is the first installation， your file。

 your system iss he clean， so to speak，No no， if you don't have any type of file preconfigured before。

 then you can run this command without any problems。Just a heads up for you guys。

 so you come here and run Mac samples， then， as I said， it will create all the files。As an example。

 for example， PJ City。Or stations which we will use a lot， which is a file here， among other things。

So help is important when making our configurations。Well， once that's done， we've run our system。

Let's now enable it with our system CTL。So just running the command here is important。

Pay attention to enabling asterisk， it is important because when you restart your server。

A restart of your operating system， what will come up with it？This is important。Then just start CTL。

 start Eis here。You can run the Sta command here。To be able to see if it really was。

He's like running， Oh asterisk。This is very important， now let's get into our CLI。

 you can also see with the GPV command if our asterisk is running here， our binary。Beauty。Now。

 let's enter our CI， our asterisk or our heart。So the command here asterisk RVVV is just so we can initialize。

And here it is。This is our famous CLI that we will use a lot and enter。

And here we can view all our commands， all connections， errors， authentications。Indications， records。

 nonres in short， almost everything about our asterisk， we can see it here。And here is our CLI。

 this is where we have all our reload， restart commands， in short， everything here for our system。

And I'll let you know about any type of change we make to our files， we need to。

Come back here to our CLI and reload it， always restart here。So guys。

 that's it if you entered this part of the video。Your installation is successful。So guys， that's it。

I hope you enjoyed our class， pay close attention to the commands we are going to do。

 and if you have any questions or concerns， can you talk about our course？

And remember that all these commands we used in this class are for you。

A file to be able to follow step by step to avoid any type of error。



![](img/d0e52e89217f04a64ea933e1b473f532_9.png)

So that's it and see you later。