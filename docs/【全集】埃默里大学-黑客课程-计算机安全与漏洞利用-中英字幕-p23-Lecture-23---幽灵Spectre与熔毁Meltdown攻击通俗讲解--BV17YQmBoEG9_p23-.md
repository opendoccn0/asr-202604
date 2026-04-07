# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p23-Lecture-23---幽灵Spectre与熔毁Meltdown攻击通俗讲解--BV17YQmBoEG9_p23-

So mention if JavaScript could just read anything on your computer。

 if some tab in your browser just had access to reading all your passwords or knowing what your other programs are doing。

 that would be pretty bad wouldn't it by computer， of course mean any type of computer device including your smartphone。

What't be particularly worrying is if this were to happen？Without exploiting any soft vulnerities。

Or without fooling you to do so。that's actually the state of affairs right now we are currently seeing a series of attacks called。



![](img/7ad708a382d9006b5f44ff2217dbfcc8_1.png)

specre and meltta and what I'm going to call here， the Spec meltton。

 I want to explain the core of these vulnerabilities to wider audience。



![](img/7ad708a382d9006b5f44ff2217dbfcc8_3.png)

🎼So I'm going to skim a lot of the technical details。

 So I'm not going to go into some of the necessary technical details to make character possible。

 but I just wanted to give you the idea of what these vulnerabilities are to。🎼My name is Ima Recoan。

 I'm assistant Pro of computeruter Science at Emory University。Before we get started。

 I just wanted to give credit where credit is due， these vulnerabilities were found by actually concurrent separate teams that have done fine work on writing up their details and I encourage you to look at it。

So let me introduce the three ingredients that we're going to need to understand this。

The first one is to understand how memory works。🎼Very high level。

 the second one is to understand speculative execution by your CPU。

The third one is something called S Cha。🎼Naturally。

 spectra and meltdown are the convergence of these new kinds of attacks that are becoming particularly worrying as well as hardware errors that are also worrying。

 so it's in this intersection of something that we're going to need to look out for for the coming future。

So let's get to it。How does your computer work？🎼Well， let's take it at a really high level。

 very simplified view of your computer computer is really a bunch of different components that are strung together。

 these components include things for input output like your monitor and your keyboard and your mouse and then there's a CPU in the middle and that does all the processing and finally there's memory and I'm counting hard disk or SSTs this's being part of your memory。

And really what happens when you're doing something on your computer is that you're going to load a program from a disk。

 it's going to be executed by the CPU， the CPU is going to do a bunch of computations。

 that those computations involve the memory， it's going to go back and forth， read it。

 and finally it may produce some output and then output might end up in your monitor or through a network。

That's basically what execution on a motor computer looks like。

So let's zoom in on the CPU and the memory。Inside your memory you actually have the contents of all the different kinds of programs that you're currently running and this could be the programs you're running。

 it could be the data pertaining to them， it's data pertaining to the operating system that you're running like your Linux or your Windows or your Mac and so forth。

 and it's your user data memorym is an amalgam of all these different types of things that could be used as well as storing intermediate computations to split the CPU。

Let's look at memory a little bit more in detail。There's a lot to a memory hurricane set a computer if we think about memory。

 it's actually very helpful to visualize it as just being a long sequence of boxes that you can open its box contains one bit or one bit of information in our case。

There are actually several layers of memory， what I've drawn here is something called BRA。

 which is actually big but very slow for the CPUU to retrieve the CPU wants to get some data from it it has to wait for a while so what we have are actually several other layers called Ca memory。

So let me draw a cast member here in front， suppose I wanted to open one of these boxes and I request in this fast memory over here that this particular orange box here be opened。

Well， it's going to take a while。Whereas if I tried to open up a different box of open up this one。

 I can actually first ask the really fast cast memory。And that has an exact copy of what I need。Now。

 the way cachefe memory is maintained is that。When you retrieve something。

 you often take a copy and put it into the castme， so the next time you might need it。

 you have it laying around really quickly， but cast memory is small and it has to be pretty expensive and so you have to kick something else out and this is actually the subject of much of my research。

So this is how caches work。Let's move on to the next ingredient， what are side channel attacks？Now。

 let me illustrate it with an example。Suppose that you were asking a computer。To authenticate。

 And there's a particular password that the computer knows is there。

 This actually has happened on several routers。 This is something known as a timing attack。

 which is a kind of a channel attack。 but I think it illustrates the point。

Suppose the password is randomly Hunter2。Now what you might do is to start guessing， you say like。

 well a the password A， and the computer has to run around， check if it matches。

 it looks at the first character A， looks at the first character of the password and sees that it's H doesn't match so it returns。

Now you might guess be you do the same thing and you say no。

 of course you could try exponentially many possibilities here and you'll be out of luck and that's why passwords often are good。

 but in this particular case， I actually keep guessing。You guess G， something happens。

 you guess H now， what you notice is that it takes a little bit longer for the computer to respond to you。

And if that happens， that was because the computer had to look at the letter H。

 saw that it matched and then had to look at the subsequent letter and see if there was a match there。

 and there was no match because you guess the one letter password and the password is actually longer so now you might actually be pretty confident just by looking at the timing information that the first character is H so you can move on to HA you see it takes just as long as what you guessed initially and then you would tell HB and so on and so forth right？

This actually makes password getting linear in the length of the password rather than exponential which is terrible the site channel here is the timing information。

 it's something about the physical implementation of this algorithm。

 this password taking algorithm that you are exploiting in this case the timing difference。

So let's keep that also as an inquiry。The third thing I wanted to tell you about is called speculative execution。

 which might be looked like something like this from brick and Moring。

When your CPU is trying to execute a bunch of instructions。

 what it will run into is the fact that memory is slow like we talked about。

And so you have a really fast CPU， it has a lot of gigahertz， it's running around。

 it's executing stuff， and what it runs into is that ultimately your program is going to need some data from memory。

 it that toxic and memory and and then you're just waiting for the response。

 the response takes a while， so you're spending a lot of your time just waiting for memory to respond。

Now that's an absurd way of having a CPU go about its business so 20 years ago what people came up with was well what about if we just make our CPUs do speculative execution what we mean by that is that suppose your program looks something like this。

There's a branch， there's an if sentence that depends on memory in some way。

 and there's really only two options， either whatever you're going to get from memory is going to be zero in this case or it's not。

So what if you just guess， you think that maybe the most likely thing to happen in this case is that you're going to get a zero for memory now you are waiting here for memory and you decide to just sprint ahead。

 you come here and you just execute the instructions that are coming after it。

 even before you get your response from memory。Ha interestingtering。

 so if memory is zero you're actually ahead of the curve you know what's going to happen and you can resume from instruction D onwards it's very convenient now if that didn't happen if it so happened that the response for memory was that memory wasn't zero then you actually have to roll back all the changes that you made so you have to be very cognizant of not changing the state of the program or of the registers internally。

So that you can actually go back to the other brands if that isn。This is very interesting。

Now the flaw that Spectter and Melton are exploiting is the fact that actually when you're doing speculative execution。

The state of the CPU actually looks a little bit different。

Because of cash when it has to abort a branch now we actually have all the ingredients needed to explain spectra and mount them at a very high level。

 S we have our memory here。 This is our slow memory。And as we talked about before。

What your operating system kernel is doing is that it allocates this member to different applications or possibly different virtual machines if you're living in the cloud。

That means that there could be adjacent parts of memory allocated to different victims。

 I'm pretty much describing spec right now， but the same concepts apply to Malta。

So there is a part of memory here， what's we called victim memory that we want to enumerate。

 we want to know what it says， it could contain a password that we're after。Normally。

What an operating system tries to do is to make sure that your program。

 including your JavaScript and a browser， cannot access somebody else's memory。

 there's isolation between processes， so therefore it would be an illegal operation to try to read from the red memory。

 the memory on the right。What we're going to do is to exploit the fact that there's also the fast cache going here。

 I suppose we're to read this blue dot over here， there's a fast cache here in front that has copies of some things in memory。

What we're going to do is the following trick。We're going to set up an array here， let's call it a。

 it's a part of memory that we control， it's small。

What we're going to do is that we're going to say like， well。

 I don't want to read the two elements that are in array A， I'm going to overext。

 I'm going to go out of bound， I'm going to read what's at A and element number x。

 where x is way too big。Oh， normally when you would be doing this on your CPU。

 your CPU or your operating system would actually trigger a fault it would say hey。

 this is not allowed， I'm going to kill this program。

 it's going to perform an illegal operation if you like。But we're going to do it speculatively。

So let's look at how that plays out。I'm going to set up something called the instrument。

It's another part of memory that we're keeping out of the cache。

 we specifically tell the CPU not to cache any of it， it's all in slow memory。

There's consecutive parts of memory and I'll explain what this doesn't just a little bit。

 but when I say instrument， you could imagine it being actual something like a keyboard。

 that's how I'll think about it。It's different notes and let's see how that plays out suppose the code that you're executing is the following。

It's a branch， it's an if sentence that just asks for something absurd。

The world is flat If the world is flat， we're going to do the following instruction Now。

 normally what your CPU would be doing would be to completely。

Ignore what's going on after this spread because it's it's waiting for the computations or memory exes to figure out the world is flat and then it just。

Dump things out that because of speculative execution。

 there is a chance that what's inside this branch is going to be executed。

 so it actually looks at it speculatively， it's going to do speculative execution of the subsequent。

Instruction and in our case， when were hacking it， we're going to run the following instruction。

 we're going to try to access the part of memory that lies at instrument of a of X。 Whoa。

 that's a mouthful。 Let's have a look at what that means。

Suppose that what we're after is this part of victim memory， the blue dot here and it contains。

The letter four， the number four。We don't know this， but we want to find this out。

 that's what the attacks are about。So what we' going to do？

Is to look at how speculative execution deals with the following thing， the fact that it says for。

The fact that the CPU is now executing this instruction without actually executing it means that it's going to say like oh okay I'm supposed to look at a of x okay I don't know that it's out of bound yet because that's the role of the kernel I will find this out later if this was actually what's going to get triggered the kernel will kill the program because it's reaching memory it shouldn't but as the speculative execution engine I'm just going to look ahead into the memory and see what's there and I see that it's actually the letter of four or the number four or the。

G。As a note if you like my musical analog。And I'm going to take that and I'm going to look up in the instrument array。

At location4 or。Note G， I'm going to play it。And what that does。

 and this is the crucial part about this attack。Is that it brings that part of the instrument array into cash。

That's where your timing attack comes into play。 So now the final part of this attack is that you're now going to go through and retrieve every node in your instrument。

You're going to played the zeroth note and it's slow， first one， it's slow。

 but once she reach the fourth note， it's really fast， it's coming from fast memory， why。

 because when the speculative execution happened for the code。

It rolled back all of the registers but it did not roll back the cash access。

 there's leakage of information from the fact that there was speculation happening and that speculation happening across administrative boundaries and consequently you're not in a situation where you can actually find out that your victim memory contained the letter or number four。

And of course we can now extend this yellow range and make it really big maybe 2056 bys or even bigger because caches are actually a little bit trickier you need bigger blocks that's technical details this is the crux of the Specter meltdown attack。



![](img/7ad708a382d9006b5f44ff2217dbfcc8_5.png)

So if we look at the actual code that's provided by the authors。

 you'll see something very similar to what I did can explain for Spec。

And something a little bit more different， but still the same core idea know that。

🎼And as I promised you， I asked， well， what if Ja could read something？From arbitrary memory， well。

 as it turns out， you can simulate the exact。Seent of instructions。InJa。

 which means that you now have a website you belong to and in trying to read arts of kernelnal memory。

 this is bad because it contains private information。Including your passions。

 and so the authors these facts have actually demonstrated them。Readed， for instance。

 stored passions。🎼It's pretty吧。But I'll leave that to other people to explain the consequences of this attack and how you're going to react to it。

 and I just want to leave you with a set of URLls where you can learn more about these very interesting sets of attack。



![](img/7ad708a382d9006b5f44ff2217dbfcc8_7.png)

🎼few authors that fun。 Thank you very much。