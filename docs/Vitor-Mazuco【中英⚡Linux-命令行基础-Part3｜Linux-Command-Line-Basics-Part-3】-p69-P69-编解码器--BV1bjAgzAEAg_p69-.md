# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p69-P69-编解码器--BV1bjAgzAEAg_p69-

Hello to all students， Let's continue here talking about codeX， CodeX， or encoder decoder coding。

Signal decoding， transforming an analog signal into digital and vice versa。

And it also works with signal understanding， that is， reducing the size of the digital signal packet。

 with the aim of optimizing bandwidth consumption。So imagine a server with 200， 300。

 400 simultaneous connections。So there is broadband for everyone。

 so the Codec came to make this easier， we have several types of codex on the market。

 especially in asterisk， so we can use several。But the main ones that we will work on here throughout our course will be the G711A or U。

 which would be。Om This is the standard used in Brazil by PSTN operators。

It has approximately 64 bits， so per second， so each call it uses a broadband。Quite large。

 but there is no compression of any kind， meaning it does not require much processing power。

From your server and low latency。So， obviously it is more suitable for land networks okay Land networks here is the best option if you have a connection with several types of simultaneous calls。

This type of codec is more recommended， all right there， there， outside of that， land networks。

I have separated other protocols and codex here。GSM， very famous for its use in cell phones。

 is the same used by mobile telephony。It uses approximately 13 kbytes per second； it is compression。

 that is， it will require some processing power and may also have。A little bit of latency。

 we also have other types of codex here。Og 729 is owned by Diigium。He was paid。

It has 8 kbytes and also has comprehension and latency。There we have others than the LBC。

 which I think are very interesting， as they are very resistant。Packet loss is G723。1。

I don't find it very interesting， it requires a lot of processing power and also fails a lot。

So this type of codec used is not very interesting。

So I have a quick comparison table here of the Codex。We have the bandwidth， its complexity。

 resistance to packet loss， and the guy is there， so here we have several types of some codex that I mentioned。

 a comparison table。So imagine here the 700G the 711 today 729， for example。

 so there is a very drastic drop in broadband usage， right。

 so practically three or four more connections are equivalent to just one。From 711， it's fine。

 we have LBC GSM。These two are open SSH， you can use it without any worries。

When we compiled asterisk， we enabled all of these possible cases， except 729。Okay。

 it's not installed by default because it's paid， so it doesn't come for free for you to use。

But you can do a test with this type of codec and if the codes are different， for example。

The source or destination codes are different or you have not enabled or used any of these types of codes。

Or asterisk will do the transcoding， that it is， it will first do the format conversion too。

Then send the audio。So if you have a very weak broadband。

 very bad in a type of excess that can generate。Too much latency okay。

 it can cause latency and problems。Okay， so the Codec priority is always said by the device initiating the call。

 not what you receive。So here we have an example， if we have two S channels and two phones here。

 we can create one。An example of the first and second is 729A。The first is 709 and second is a law。

If the IP here first calls this one， it will obviously only use UL， so do the。

Transcoding to be able to use another type of Koak or vice versa。

So always use all the IPs you register in your asterisk。When you create a table。

 always use the same calling order。Okay， always the same order of Codex。

 so to avoid any problems when creating a call， that's fine。

So always use patterns here so that there is no problem。



![](img/be488ecc3312b8c5c6c295487a2b7936_1.png)

All right， that's it folks， let's move on to our next lesson in the Ass course。



![](img/be488ecc3312b8c5c6c295487a2b7936_3.png)