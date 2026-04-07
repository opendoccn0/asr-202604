# 【全集】埃默里大学-黑客课程-计算机安全与漏洞利用-中英字幕-p22-Lecture-22---使用American-Fuzzy-Lop进行模糊测试--BV17YQmBoEG9_p22-

Hello。My name is Derek。And today we're going to talk about fuzzing。With American buzzuzzyb。

So the first thing that we need to know about American fuzzylo is what is it？So in order to do that。

What I did was I Googled it， of course。And I found that American fuzzylock is a bunny。

Specifically a loyard bunny。And。They're available in Idaho right now。

 and this is a picture of one of them。This is also the way that you get the alu name Pokemon Plop Bny。

 they just took fllop and bunny and put them together。But actually fuzzing， what is it？

So fuzzing is this automated black box technique used to test your code for vulnerabilities。

 So the entire idea is that you have developed source code。

And you want to make sure that it is robust。And fuuzzing is a way to test that。

By attacking it with multiple mouthform data injections。Usually in some type of automated fashion。So。

This is some sort of randomized testing that uses invalid or unexpected or random data to you know alter inputs in the computer program and you hope for some sort of crash or assertion。

 well， I guess technically you hope for none of those because then that shows that your program is actually robust but to show that your fuzzing is working。

 you would get these crashes and then you would find out what signal cause these crashes from what input。

So the， I guess you could say the founder of Fuzzing was Professor Miller。

 who was a professor at the University of Wisconsin。

And so he said that his original work was inspired by being logged on to a modem during a storm with lots of line noise。

He said the line noise was generating junk characters that seemingly were causing programs to crash。

 and so this noise suggested the term P。So he used this to write。

Basic like basic command line fuzzer for his unX programs to test it and you can write dumb fuzzers now just the same way where you just pipe。

Deve back slash random into whatever function and see what happens。

I like to think of it much better as if you're little Max trying to beat King Hippo and you just punch wherever you can。

And try to find a soft spot。Now， the specifics。So a fuzzer can find a majority of bugs。

 specifically memory leaks and assertion leaks are most common。

And it has different methods of tack so the first type is application and so on a desktop this would be attacking within the IO。

 so it would be in the user interface or in the command line or an import export capabilities for a web program it would be like in the URL or in forms RPRPC request or any type of user generated content。

A protocol attack is more sending forage packets and trying to do some type of like proxy fuzzing。

And then file format attack。You create these malform samples。And then the program opens andly hoping。

 you know， hoping for a crash， but like if it's your program， you don't hope for a crash， right？

And you can attack the file format constraints， the structure， the conventions， the field sizes。

 flags。Any type of that。Now， specifically with American fuzzy Lop， AF。

They have a bug of ra trophy case， and it shows。All of the cases。Where。They。Oh。

 a lot of the bugs that they found， so like THP here。We can look。

 look at this bug they found and it was found with American fuzzy Lop and it you know pass。

The segmentation fault signal。So you can see aspects like that。So more specifics。

 there's smart and there's dumb， smart primarily relies on having some sort of template。

 some sort of background knowledge。In a dumb fuzzer， you just send random data。

 but in a smart fuzzer you know like if you need if a program requires some type of name field in its input。

 then you would know like the length you need and so you would use that and just make sure all of your test cases are within that specification and that would be more of a smart fuzzer and then you have all these different types within that so mutation is primarily suited for dumb fers。

You primarily just mutate your input time to time。The replay is where you save what you inputted and then you just like try like a little mutation。

 one after the other proxy is also a type of mutation where they call it a man in the middle as well and basically the idea is that you're in the middle of a client in the server is works's really well for like a network type program you intercept and like maybe you mutate and send forward the request generation is like a generationbased fuzzer is where you generate from scratch rather than mutating from a test case。

And you use that to test your program。And then evolutionary is。A very advanced technique that。

Allows the father to get feedback from each test case and to do machine learning on the input format。

So fuzzing has helped a lot in heartbleed， so codeomiccon。



![](img/51e29db97cd44a2b66fb2e4f0c88b181_1.png)

They actually。Were using a fer， and that's how they found heartbleed。So。This guy in his blog。

 applied American fuzzylo to。Find the heartbleed attack so here's the output it took him a day and 11 hours for its run and he found these four unique crashes and this is you know after the fact and he's like。

 oh look I could have used this fuzzer to find find the heartbleed。And down here， they show us that。

Hey， the guys from Ko Naomiccom actually found Harblade using a different type of fer。



![](img/51e29db97cd44a2b66fb2e4f0c88b181_3.png)

Now furthermore， you can use fuzzing on emulators and this is ElCmtft developed AF and so here's his Twitter page。



![](img/51e29db97cd44a2b66fb2e4f0c88b181_5.png)

He has his night's article about how they ran AFL on。



![](img/51e29db97cd44a2b66fb2e4f0c88b181_7.png)

TheVBA。Like the visual Boy Adv emulator。And they found a stack buffer overflow。

 and then they exploited it in this YouTube video here。So now。

I think it's time to discuss how we're going to use Afl。

 So the first thing you do is you generate test cases。

 then you compile your source code with the included GCC。

AndThen you give those to the fuzzer and you let it do its work。



![](img/51e29db97cd44a2b66fb2e4f0c88b181_9.png)

Here we go。So currently I am on Triton。And。I can look at my example code。So here I have。

There buffer overflow code。It's just， you know， setting up a simple buffer and I got it from these people at thegetf。

com。So。First thing I'm going to do is I'm going to compile it。Using a。So the Gcc。

It warns me about the guess function because of course， that's terrible programming。And then here。

 I'm gonna run the f。And I'm going to take my test cases， which I set up in directory。

 they're just two text files， one of them says hello and the other one has a couple of format string exploits。

 I'm going to put all my output in output directory and here's where my binary is。So。

Oh there it goes， so it already found a unique crash， it is just a buffer overflow after all。

There are a couple things like havoc and splice are working here， those are their types of attack。

 Splice is just having two havoc attacks together。嗯。And so， I can then look in。My output。Diirrey。

And I can look at the crashes。And I can see the crashes， so this is from Havoc。

 it gave a segmentation fault error。Right and that's the output。

 I also ranm it on format string from one of our earlier labs and after running three hours it found one unique hang。

And yeah， it works very well。

![](img/51e29db97cd44a2b66fb2e4f0c88b181_11.png)