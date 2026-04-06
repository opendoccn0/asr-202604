# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p35-P35-理解系统性能--BV1QMAgzBE2F_p35-

Hello to all students。Well， in our class today， we are going to look at an important part of the art of administering your Linux server。

And one of them， one of those parts， is keeping the server stable。

So that's why we always need to be able to visualize and report on your performance。

And see what type of problem may be causing your possible slowness in some type of。

Process system in short So guys we a wide， we have a wide scope of tools for this。

So we can use several types of tools to detect and find possible problems。On our Linux。

 so the most basic of them， which we have already used in previous classes， is the top command。

All right， we have the top command， we also have the top， which is a variant of the top， it is more。

 let's say， customizable。Then you can come here， it contains some colors and it contains some more colorful and more interesting bars than you basically use。

The top command。But let's go back here to the top command and get to the important part， Okay guys。

We are not going to talk about the processes themselves， but about their performance。

So we have here at the top here the CPUU percentage or the percentage of CPUU being used。

For each of these types of processes， here then we have several types of OSCYN acronyms。

What do these acronyms mean It is important that you know how to differentiate them from each other the first people here are the user and CPU time in executing user processes。

So this is more for the user。SYS is more for runtime of the kernelel's own processes。Okay。

 so here we are using the word Colel Moore。Here we also have what your user's CPU time means here。

Your user's time or CPU time spent on low priority processes。

So you can see here that always the value will always be very low， there we have our ID here。

 which is not an identification ID and its ID is for idle time。So the CPU idle time。All right。

 so this is it， basically he stays almost 100% of his time；

 we can do this agnostic thing that he stays still for a long time。

So almost 100% of activity is stuck here。On your CPU， then it has very high idle。Okay。

 if it's a value much lower than that， it doesn't mean he works a lot for almost all day long， okay。

 it's also another type of process。So this is the time for what is or would be the entries and exits。

Would it be the input output of your CPU of yours， from your record， I mean。

 so the CPU time waiting for your disk input output operation to complete？Okay， guys。

 so this is also an indicator。It is very important， what is time？

CPU time serving hardware interrupts。All right， what do we have in CPUU time serving。

 software outages， Soware E Hardware and to close here we have the D STT。

 which means the percentage of stolen time obviously displaying。

A virtualization environment in which virtual machines are stealing， so to speak， the user's time。

 attacker's processor。Okay， but it's another one， it's much less used。

So if you are going to work with virtualization， then this is the acronym so you can see。

How much is being stolen here from your percentage of your CPU All right guys。

 this is a very interesting part here， so for you to be able to visualize the。

Part of CPU and this line here， there we have the memory lines， okay guys？

So here we have the total memory of your machine。We have physical memory and swap memory。Okay。

 swap memory， we know that it is a memory there that is only allocated when the physical memory is already full。

So it uses part of your disks as RAM memory so that there are no crashes in your Linux。

So basically this would be it on SSD type HDs， wouldn't it be really cool to use swap type memory？

So here we have total memory， always in kbys then so in case one byte would be 1024 bytes， basically。

 so here we have the total number of memory， so basically here is a gig。The total number。

 only 3 and a few megabytes are free and another 1000 here， 100，000， let's say。100。000 bytes。

 let's put it this way， or are Kbytes being used？😡，All good， and the rest is in the buffer or cash。

So are they allocated here in the buffer or Ca sky？How are you， guys， so this is what is allocated。

Basically， this is was being used the most Okay， it's swap memoryory too。

 but one thing is the total available， the total free。So I'm not using any type of bytes in the swap。

It's okay that it's 0% usage and it's also 100% available for use。

So this here is the important part in the top command。So。

 you can always see whether your machine is being used a lot or a little at the moment。

That you need to know， we have other commands too， for example， RA memoryory。

 which is the command3M so you can see the amount of memory used more quickly。On your machine。

 on your server， both in swap， so， same， same results always in megabytes。

 so we have 991 megabytes here。In total， 191 are being used， 307 are free。

6 are of the shared type and the majority。Is being used by the buffer or by the same result that we get in the top command。

 then we are。Also， get the freeM command。In swap， it's the same thing。Is it swap？

We have approximately 820 mebytes there， not a single M is being used。All good for our swap。

 so this is an easier way for you to focus more on RA memory。

So we also have another type of command so you can view the swap memory。

Then you can use the swap command with less S， so it's an interesting command that allows you to view the partition that is being used。

Swap memory Where is it located？And what is its size？

So if you want to increase the type of swap memory， then you can take a disc and make the partition。

Or partitioning of that disk。Of the swap type and allocate it to this partition here。Okay。

 so you can increase the size of this swap memory partition。How are you guys。

 so this is a pretty interesting way here too。And we also have other interesting utilities for performance。

 performance， performance。From your Linux， one of them is very interesting。

 which is the VM start command。Okay， you're going to run the VM start command。He will be able to。

 you'll see。All information about virtual memory usage Okay。

 it's a very interesting part and you always update it。

So the command VM starts space 2space5 will show five pull loops。With an interval of two halves。

So it's pretty cool here，Interestinglyly it will show you updates every two halves。

 always separated by processes。

![](img/7cb79a132b0bcd8e88b5935ac90841ab_1.png)

![](img/7cb79a132b0bcd8e88b5935ac90841ab_2.png)

Here we have what would be the information about the number of processes that were active in the last loop。

Reseearcher were waiting in IoT devices。Okay， so here we have the memory one。So same thing。

 free memory， swap memory， memory being used in the buffer or in your cache。

Memory in this little notebook here。All invites。How are you， guys。

 so that you can visualize it correctly， we have memory， we have swapwab。

Swaap memory also has no difference whatsoever； we have the eye。

 what is the input output that shows the input output activities of your system？

So if you have a very high value， it's always good to be able to see if there's any kind of。

Problem occurring on your disks。ystem We also have here the information about the number of interrupts and context switches that occurred in。

Your system。All right， here it is， same thing as the CPU。

User system idle time from your CPU S can come here YOs T。In this case， if you have memory。

 then if you have virtualization， that's fine， so this here is the part also of the CPU block part。

And to finish us off， we have another very interesting command that you need to。

Install the part that is Yuminst SYS S。Okay， it's a type of package available for Sanos。Anyway。

 according to your repositories there at EPL， for example。

 which will provide you with a type here command， for example， the I command。

 the IStart is a really cool type of command that gives you， more detail about。

The input output of your disks。So all your disc partitions。

 you can view here and all the kys of reads in。Written for second。

So here are all the Kbytes read and write percentages on your Linux。

So we have a very detailed value here。So you have all the details about reading and writing each disc。

Then you can see if this value is too high or too low。

So here we have CPUU information and idle information， input， output， weight input。Output system。

 nice user in short， it's the same information we saw in the top command at the beginning。

Of our class， all right guys， so I hope you enjoyed the questions only on the course forum， Okay。

 Hus tall。

![](img/7cb79a132b0bcd8e88b5935ac90841ab_4.png)