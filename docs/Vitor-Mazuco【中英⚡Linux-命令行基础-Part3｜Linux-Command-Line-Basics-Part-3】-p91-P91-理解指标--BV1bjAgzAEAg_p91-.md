# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p91-P91-理解指标--BV1bjAgzAEAg_p91-

Hello， all students。This time we are going to talk about metrics。

 let's get to know the metrics and do it here in more detail。

And we will exhaust the main metrics throughout these classes。So let's look at CPU， memory， RA。

 disks， file system， among other things， OK， these are basic metrics that practically monitor a server。

 a machine。It's basic for us to be able to monitor here in our Prometheus system。

So let's start with the CPU by CPUU monitoring， it's a very important metric and if we look at this here for Linux I'm working。

With Linux soon I will work with Windows 2， the main thing here is our metric， its total CPU seconds。

If you go down here node node， our name is our CPU seconds total。Do you see this here？My main metric。

 okay， so far so good。Of course， it's idle weight。OIRC， the nice system user， among other things。

If you have more than one CPU， it is monitoring CPU CPU 0 or CPU2 Here I have 33 CPU cores。

So this one I consider the main one， Okay， so that's the main thing we collect。

But we have others too， but let's work with this one， so let's see here So the main thing is。

 let's take an average， this data here doesn't mean much。

It's cool that you work with an average of all of them。And with a one minute break， for example。

So here we go， so let's work with the AVG metric， which is the average。Sure。

 because here are without。Let me see here， look。He goes， He will remove all the lips。

 he will preserve everyone。Sure， so he won't select。So he'll be able to get everything here。In short。

 let's go to CPU。The CPUU， which is what we want。And all the modules， the modules。

Close parentheses here let's open one here。Let's make a better metric。

And let's take here our nodede nodede Underline CPU set To， which is what it is for all of them。Okay。

 but I'm going to take a specific model here， for example， iddle mode， which is idle mode。So it is。

In parentheses， I don't think it's opening here。And here I'll leave it for a minute。

Then you can leave it for a minute， five minutes。But I find an interesting minute here。

Let me see I don't think I closed it here。 you have to close one more， Opah。

Do not close the parenthsesis here。Oops， now it's closed here。It opened here just fine， Well。

 let's see here from the graph which is better。Look， the number is not very interesting。

 so here is our CPU。All of them， so let's add them all up here， it's 0，1，2， so it's 3。

 so let's add them all up； You can also filter by core。You can also search by this metric。

 so here is our result， it's very low， because I'm not using my Linux properly。

 so the price is really low。But basically it calculates the idle time here per second。On our CPUs。

 it's fine。And we can also calculate the average of all of them as well。For a minute。

 you can change it to five minutes as well， in the last five minutes。

 so you see here that there was a slight rise here。For a while now， an average。

 right of 0100 you can see from 2 o'clock 0600 It's very stable for the last six hours I have been turning on the machine and it hasn't changed much here。

So guys， that's it， okay， it's pretty simple if you want， for example。

 to monitor and generalize all of this。So you can search， for example。

 for the CPU by taking it out by mode， right， leave it closed here and use Toal without the mode。

Latest。I think a minute is fine。That's it。For a minute， you can do it too。

Then you will add it all up， let's look here at the last two hours， the last five minutes。

So it's very unstable， I said I am not running anything on my machine。So it's all very calm。

 you can also view by guests。For example， guests here is the guest。Guest must be a virtual machine。

 any virtual machine you might use in your kernel， any virtualization system。

So we have the guest here too， okay， and this metric here， look， do you see it here？Here。

 it even has a brief description。It's important that you read the description， it's a bit intuitive。

 but here it is， to be able to monitor our CPUU usage by our guests， our guests will be the。

Are virtual machines。We have nothing， so you don't even need to touch anything here。

 but everything is zero。You can copy it here Look， this metric， including copying and pasting here。

 look。No problem。If you want， always zero， because I don't have any machines。But anyway。

 you can feel free to stay here and look for it。If you want everything， all of them too。

 it's all zero。Anyway， we have a lot of stuff here for us to monitor， not just the CPU。

 but the important stuff。And that， you hear by total and by guest。

If you've been using a virtual machine， that's fine。So for Linux systems， that's it。

For Windows systems， it is a little more complex。We have some metrics that we don't have here in Linux。

 but also the main result is the same as。We want。So the monitored Windows system I have here is a server 22 or an active server 22 connected perfectly。

And it's working， Sta target。Here， it's monitoring here on my server。The metrics are here。

Some metrics have different names。And there is even some kind of resource that Linux doesn't have。

 for example， which is called。Are de freight forwarders from this chaos that is the DPC， which is a1。

 a type of configuration that has in the。Colonel dowin。

So there are other metrics that Linux doesn't have。And we can also use it for our monitoring， OK。

 but the main thing here is that we can listist in addition to this， right R， for example。

 the idle states， which is the Windows state。What is this here， what are these here？

There are also terms such as total CPUU time and another metric that I will show you that created the total time。

Here look， this metric here basically shows it。It shows the time the CPU processor spent in all different idle and interrupt modes。

IdL are per user DPC， among other things。So it is also another important metric to be monitored by Windows。

For Windows， it's interesting。Then we have others， like CPUU Interterrupt Total。

 which shows the total number of hardware interrupts that were。Received attended。

Let me see where it is here， CPU， switch here。I also think this is a very interesting metric。

It's the famous TPCs。There is no translation， but it would be a deferred procedure call。

Which is a feature that is in the kernel？Anyway， to coordinate requests from the kernel， Windows。

 etc， then you can search。On the Internet， I even created an article on Wikipedia that has already been translated。

 right， for you to know more basically about this type of resource in the Windows kernel。

 it only exists in Windows， specifically。But anyway， we have others。

 like frequency monitoring in megahertz， I also found it interesting。

 it shows the frequency of our host CPU cores as well。Frequency and Htz I also think is cool too。

I also find it very interesting anyway， so here are these metrics you can search here。

 you can paste here， here we go， just promised。We can also view the graphic value here。44000，4。

000 Hz。Finally， we also have other metrics for ours。Here。😡。

Our DPC also shows the number of interruptions received and attended to。Here we also have it here。

Here we have as a Co， 01，23， we have four cores， here I configured my virtual machine as four cores。

 sovier per core2， always。The whole team。Sure， but not much。It's not very interesting。

 I think it's more interesting if we change things a bit， for example， show CPU usage by mode。

 so these are more interesting metrics， so let's use the sumfactor by nodede mod。Sorry for the way。

Let's use our IRA。It will calculate here per second。And you can see here the size of our windows。

 how much it is increasing。Let's calculate the CPU。

Remember that all these measures are there so you don't get lost， it's in our archive。Underline CPUU。

Team， right total。CPU。Total time chaos here， Let me filter by job。And since I only have one， okay。

 it won't make much difference。There's only one server， so to make a big difference here， as I said。

 for a minute or five minutes。5 meters。And let's see here the factor another parenthesis here opened there。

 closed there correctly， so I find this metric more interesting。

 it will show CPUU usage by idle mode， by user idle， by privileged user。

Interruption is the famous DPC Okay， we have others too。Other metrics， for example。

 we can show CPUU utilization here using utility metrics。So let's see here。

 let me copy and paste because otherwise it will take a very， very long time。

 but we have our rate here， let's use the total CPU metric here。It's for R RTC。Let's divide。

 we divide it here。It is an interesting metric because it will show the utility's CPU usage by processor per processor。

I have four here， four cores， so let's each one。It's interesting to see that everyone follows along。

When it falls， the other falls too， when one goes up， another also goes up a little less。

 the otherss a little more too， I think it's an interesting and no less important idea。

How about we also monitor by frequency as well， I find it interesting by frequency we can。

 for example， calculate or show the real average CPU frequency in hertz。

For each host on our windows here， I also find it very interesting because in the last five minutes。

So for instance， that is， on all our faces， I have only one windows。

As I only have a single Windows machine being monitored。So it will only show one。

 but if you have more than one， you can filter by instance。Here we have our windows。

 the total Per in Hertz。There's only one instance here， I said， but if I had another one。

 you could compare。Different servers here and see how it's working here。

The CPU frequency here you can compare a newer server with an older server with。A more， well。

 more obsolete processor， then you can monitor， here are the metrics。

Here we have everything fine at 1 a。 in the last two hours， 0600。So it's pretty cool okay。

 these are metrics you can play around with as you please， how are you guys so folks that's it。

 so we have several other metrics here， but the most important ones are these others here。

Here at Windows we also have many others， but the main thing is this， well then， folks， that's it。

I hope you enjoyed it if you have any questions or concerns， you can ask them on our course。



![](img/9e2014e3bf5bf69f4486a3106298ce99_1.png)

Hugs to everyone and see you later。

![](img/9e2014e3bf5bf69f4486a3106298ce99_3.png)