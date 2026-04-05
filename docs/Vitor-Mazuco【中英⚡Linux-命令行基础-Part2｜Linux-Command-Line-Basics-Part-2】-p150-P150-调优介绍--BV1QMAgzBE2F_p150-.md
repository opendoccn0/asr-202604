# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p150-P150-调优介绍--BV1QMAgzBE2F_p150-

Hello students， how are you all？Here we will introduce our MongoDB session。

 which we will basically talk about tuning。

![](img/6d11961cfc8cf455c1375dd7a5c370bc_1.png)

In our database So this is a very important subject and much requested by our students and much required by the market。

 so how does our MongoDB work？Well guys， besides the RA and the CPU itself， MongoDB depends a lot。

 it uses a lot of disks on your servers。So to be able to understand this dependency a little better。

 I'm going to give a theoretical class。An introductory lesson on tuning our database so you can understand the logic behind it。

We can work with containers。To be able to give it a tune is our MongoDB In our database。

 this is not just true for MongoDB， this basically applies to all databases you work with。So。

 for example， let's look at a very simple example here of reading and writing a file on a baby using an application。

Suppose you have a file that contains a few thousand lines and each line contains a set。

Of strings without any specific order in them。So， guys。

 if someone wrote a program to be able to search for a specific order sequence。For example。

 the word full， it would be necessary to open a file， go through each line in search。The sequence。

 so here we have our application， our disk。So it will look for， for example。

 the string full in a TXT file。Then the application will open the file on the disk。

 it will read the TXT file， this in chunks。Then it will read line by line chunk1 chunk2 chunk N。

And then he read it。I show you and then he closes the file。

This and these operations are done entirely on disks。As you can see it's on your own HD。

 not your HD on your SSD， anyway， on your disk， on your disk。

 directly where it is stored in your MongoDB。Okay， so what's the problem with that。

 it is much more inefficient than RA。So this kind of approach of reading a file。

 closing on every query is extremely inefficient。So， for us to be able to get around this。

 Linux mainly， it relies heavily on in memory cache buffer。

So the kernel basically of the Linux operating system， it uses this cache to store all。

The data blocks and blocks that are obviously frequently read from disk。So therefore。

 when a process tries to read a specific file， the kernel first does a search in your cache and the data if it is stored in it。

The guy is not going to read all the discs and load them into our cash。



![](img/6d11961cfc8cf455c1375dd7a5c370bc_3.png)

As you can see here in our next image here。Then the data will be stored in a buffered cache。

Everything is fine here， and they will be removed from the cache based。

 obviously on their frequency of use。So， the more that type of query is used。

 the higher its frequency will be。RV， the less used it is。

 the more it will start to be removed automatically； that is our RAM memory is in our cache buffer。

Additionally， the kernel tries to use all available free memory for the cache， but it reduces。

Automatically adjusts the cache size if any other process requires more memory OK。

 so here is our image it's really cool， so for example。

 the design of this cache was created to work around the delays inherent in R。

 reading and writing to disks。So any kind of application or system， anyway， if it's in MongoDB。

 a node， for example， in Python， anyway， it depends a lot on the eye or the disk。

So on the other hand， if you use here， if you set it to use RA， it's extremely fast。



![](img/6d11961cfc8cf455c1375dd7a5c370bc_5.png)

So to give you an idea here， if you are going to use this application here， which is Read and W。

Straight to disk， we are talking about a track approximately in thousands of a second or thousands。



![](img/6d11961cfc8cf455c1375dd7a5c370bc_7.png)

Of seconds， which would be the correct milliseconds if we are going to work on this scheme here。

 here is the file system， here is the file system it uses。The cashd buffer and Ram。

We are working on a nanosecond scale。In other words， we are working in millions of a second。

 so that's the big difference between working directly on disks or working directly。



![](img/6d11961cfc8cf455c1375dd7a5c370bc_9.png)

![](img/6d11961cfc8cf455c1375dd7a5c370bc_10.png)

In RA and indirectly on disks。So this one let's say this one， this interval。

 this indirect way of working， we increase that a lot。Bs。

 the performance and our improvement in reading disks。

So that's very important that you have that kind of awareness， okay。

 because our disc reading and writing is very important for you to know how to configure you。

Knowing how to do all the interesting settings， that's fine。

So that's basically what determines how fast and how quickly our database is。

Our MongoDB but not just MongoDB itself OK this also applies to any type of database of data for Postgress。

 MySQL， Maria DB， Oracle， in short， any type of database depends a lot of this kind of configuration scheme here。

So guys， that's it， just so you have an idea of how it works。A database。

 how does it work and what are the benefits of working nondirectly？On disks。

 but in Ram even using the buffer cash。So that's it understood。In the next class。

 we will work on the practical part and do some tuning on our MongoDB。



![](img/6d11961cfc8cf455c1375dd7a5c370bc_12.png)

So I hug you all。