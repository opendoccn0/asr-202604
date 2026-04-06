# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p48-Lecture-48---嵌入式系统安全---弹性系统的安全原则、威胁与防护方法--BV1soQoBwE2X_p48-

![](img/872c2e03d1e77448f51aab8ebe54c89d_0.png)

![](img/872c2e03d1e77448f51aab8ebe54c89d_1.png)

The next topic we are going to look at is closely related to the idea of safety。

 but it addresses slightly different aspects and this is security。So。

So by security we primarily refer to the protection of systems and data from unauthorized access use disclosure。

 disruption， modification or destruction right so many terms this is more or less a dictionary definition that you can look at。

そう。You know， in some sense， why do we have all of these different things。

 the most important is of course， unauthorized access。But the point is that just accessing it。

 there could be other variants of it are you even in the case of being able to access a particular let's say that you you have a key to a particular door。

Using what is inside that door inside that room or disclosing what is there inside right or once you have been once information has been given to you under conditions where you are expected to keep it secret。

 but you go and disclose it， all of those have security related issues right。

So the focus here is on ensuring the confidentiality。

 integrity and availability of information as well as systems confidentiality。

Only people who are expected to know about it should know about it integritygr means that the information has not been tampered with or modified in any way。

And availability is。First things first， can I even access the information or has it somehow been made inaccessible to me in some way？

It。So there are once again you know just to sort of go over it confidentiality basically refers to protecting sensitive information from unauthorized access。

 you probably at least in movies come across this thing which says you know the top secret files and so on right which essentially what they are saying is there is some way by which in different contexts you have certain classes of confidentiality in the case of military secrets of course we understand that yes you do not want an enemy nation or enemy organization to get information about your systems。

But it could be much simpler than that it could be as you know much more mundane。

 something like you have a bank account and you don't necessarily want somebody else to know what your transactions have been or how much balance is there in the account。

So that is sensitive information， the degree of。Sensitivity or the problems that arise from loss of confidentiality in this could either impact just individuals or it could impact groups or even nations at the end of the day。

Integrity essentially is talking about altering or tampering with data I there any way to identify that somebody hasn't logged into your bank account and withdrawn money right so is somebody allowed to change your password or have they managed to withdraw or transfer money that they should not have been able to or is it just that they have gone in and maybe change the details on your pan or your other card right and in such a way that they are able to get additional information about you or they can masqueade as you even so the integrity of the data that is stored in a certain place needs to be guaranteed in some way。

Availability is interesting because what it says normally we think of availability as okay if something is not available then you know you wait and after a while。

 it will come back on。But you know， there can be scenarios where， for example。

 if an airline ticketing system just goes offline， it literally brings flights to a halt。

And more importantly， one of the more famous examples of this was the Y 2 k bug， the year 2000 bug。

Wwhichch of course is ancient history as far as all of you are concerned。

 but primarily what it referred to as the fact that due to various issues with the way that programs were written。

 there was a very genuine risk that when the dates changed from December 31st December 1999 to 1 January 2000 a lot of computing systems would actually go offline because they felt that the date had rolled over from 99 to00 which was in the past and therefore they would run into problems and there were systems that would do that we of course recover survive that entire set of problems that could have arisen over there but what that would have resulted in would have been a severe loss of availability of information one system starts going down that way and given that we are increasingly reliant on electronic data as well as information these days。

 any system going down can actually have a very out of proportion effect on multiple entities。

Authentation and authorization are more specific They are sort of components of the integrity and or rather how the other parts。

 the confidentiality and so on are enforced right basically what it says is that we need to be able to verify the identity of users or entities and ensure that they have permission before they can access a resource which is why when you try logging into a bank account you will find that not only does it ask you for a password it probably also sends a one-time password on SMS it then asks you some other the kind of security questions and it makes you change passwords on a very frequent basis。

Whether that necessarily helps or not is something that is a question of more about the best practices in computer security。

 but the reason it's being done is to sort of try and have control over the authorization and authentication which are sort of relate in terms but slightly different。

So all of these are different aspects of security。Now。

This should also sort of you know bring in this thing of okay so we have two things safety and security and by now hopefully you know a few of the similarities as well as differences should have become clear but let's just put them side by side in order to make sure that we understand what each one refers to。

The safety in general refers to the primary goal of safety related studies is wellbeing okay primarily physical wellbeing。

 it could also be some other kinds of wellbeing of or you know general quality of life or something like that。

Also， you know not causing emotional distress or mental stress or something of that sort it could be potentially related to the safety issues。

 but at the end of the day it is related to wellbeing。Whereas in security。

 there are other terms confidentiality， integrity availability that we discussed。

One of the primary places where they differ is in the nature。

 Most safety related issues are unintentional。 What you are trying to do is try and keep the system as safe as possible when it does fail。

 That is more likely a failure of forethought in the sense that you haven't really seen a particular vein which something could go wrong。

 It was not necessarily an intentional or malicious thing。But it can have very dramatic effects。

Security， on the other hand， is more sort of trying to guard against intentional attacks right in a lot of cases what we have is we want to make a system secure。

Right。And unfortunately， there are others who want to compromise it and cause problems for it， right？

How do you go about mitigating safety concerns。Introduce various things like reundancy， fail saves。

 graceful degradation， automatic resets， things of that sort which ensure that the system is operational and within whatever safe operating limits that it has。

Mitigation for security on the other hand usually involves a different set of parameters that we look at。

 including things like encryption and authentication。

Much more on the software oriented side of things， but related to keeping the data confidential as well as Tper proof right。

There are a number of standards as we saw before， things like the ISO standard IEC and so on relate to the various safety related issues。

In the context of security， very often you find that there are more sort of software and cryptography oriented。

 so NISSD， the National Institute of Standards and Technology and the Open web applications security project。

 these are things that put out sort of standard documents about how to handle various kinds of security related issues。

So the point is safe and secure is a sort of。Phrase that we often use you know as sort of being two parts of the same coin right and this is more to sort of you know contrast them and say that yes。

 they are related at some level。But there are also fundamental differences in how you go about addressing them and they both need to be sort of taken into account separately。

One of the things that becomes very important in the context of security is what's called a threat model。

And here， basically what we are saying is we want to be able to identify the potential nature of an attack。

And this word attack is something that comes up a lot in the context of security discussions safety is also related and you know you need to think of it explicitly in the context of what if somebody is attacking your system。

 but in a lot of cases safety also relates to just unintentional damage。Security， on the other hand。

 is mostly dealing with。Intental attacks so this word attack is going to come up a lot more in the security context than in while discussing safety related issues。

It's mostly considered that theres been some kind of an intentional attack。

So identifying the potential nature of the attack is a very important part of your threat model threat modeling basically says that you need to sort of understand who is likely to attack under what conditions what is it that they are looking for what do they want to do are they looking to steal information are they looking to bring down your system all of that is part of the threat model。

And in addition， you know you also need to think about okay what kind of axis are you trying to protect against very often if you think about it there are scenarios where especially when people say oh。

 you need to have this kind of a password with all of these characters and you know extra strings and so on。

They are sort of assuming that the threat model is that somebody is actually trying to try out your password various different combinations in a brute force way and that eventually they will actually manage to break your password。

Now in many scenarios that is not realistic what is much more likely to happen is that they walk into your room and find out that you have written your password down on a piece of paper and you know maybe on a post it and stuck it on your monitor right and that happens more often than you would like to imagine。

And of course， you know， what movies try to do is they try to portray this completely unrealistic scenario of where you could have these complicated systems where you need to sort of float in midair suspended by a thread while typing in passwords that you have stolen from somewhere else。

 you know， the mission impossible kind of thing。Yes， there could be scenarios of that sort。

 but the reality is much more you know much less dramatic right there are things where you could just end up losing your access simply because of the fact that somebody managed to find out that your password was actually written on in a book or while typing it in they managed to look over your shoulder and actually find out what are the letters that you typed or it could be something you know much simpler than what we unfortunately end up thinking from watching movies。

You could even have scenarios where for example just by sharing a data center right so you are not really sharing a network you are not sort of physically giving access to another person to use your data。

 but just it turns out that because of certain electronic properties of the chips being used inside the system。

Its possible that some of your information， including keys that are being used for encryption could potentially have leaked away to someone else。

 simply by the fact that they sort of were also running some processes in the same data center where you were running your systems。

 so even isolating that turns out to be a nontrivial issue in terms of security。

There are a number of security mechanisms that are commonly employed in practice。

 one of the most common and important is whats called encryption of data。

Essentially what you are saying is you use some kind of an encryption key now the mechanisms of encryption。

 how they are actually implemented in practice have very solid mathematical foundations。

 there are ways of sort of showing that as long as the key is kept secure。You know。

 certain kinds of encryption are fundamentally harder to break than others and will take much longer and so on。

But always that caveat is there right as long as the key is secure。

 it turns out that if the key can be stolen through other means then。

All the approaches that you have taken will sort of fall apart。

So keeping the key secure is itself quite a big problem in its own way。

But encryption can be applied at multiple levels right one is what is called encryption at rest so this can happen for example is where you basically put a password on a file so you want to send let's say that your entire home directory that you have in your system you encrypt it。

What that means is that even if someone were to get access to your machine physically。

 they actually cannot retrieve the data which is on the disk because it turns out that the data has been encrypted。

哎。There is also the notion of encryption in transit so for example you might have received email attachments which have encrypted PDF files and what's happening over there is that usually we say that okay you know you don't want to put the password into the same email where you send it out because then that's completely useless there has to be some other channel by which you can share the password with the person。

It might be that you just tell them， hey you know， your password is your pan number or your date of birth or something of that sort and make sure that that information is not there in the email。

But the person already knows it ahead of time， so then they can basically try it out and decrypt the message that you have sent them。

Now， this is primarily when you want to share information。

It turns out that there is also one more advanced form of one problem with both of these。

 the encryption at risk as well as the encryption in transit is that at some point in order to actually display the system or to perform any computation on it。

 you need to decrypt it， which means that in the actual memory of the system。The raw data。

 the unencrypted data is present。And one of the sort of extreme threat scenarios over here is that let's say you are doing some extremely high security computations right and you want to do it in such a way that even the computer that you are running it on even if somebody has physical access to it。

 they should not be able to find out what you are doing and there are techniques such as what's called homomorphic encryption which basically says that the computers directly operate on encrypted data so even the person who is actually running the program for you cannot say what the raw data refers to。

So encryption is one means by which you can sort of keep the confidentiality of data。No， guaranteed。

 right？There are techniques like secure boot and secure firmware that basically help a lot with the integrity they sort of allow you to ensure that nobody can。

Get unauthorized access and thereby tamper with the data that you are working with。

And related to this comes the question of access control which basically there are a few terms over here one is what's called AA the authentication authorization and accounting authentication basically says who are you authorization says what are you allowed to do and accounting says what did you actually do so keeping track of all of this is what the AA sort of model of access control refers to there can be many variants of this role based access control and various other kinds of things which enforce fine grain control over who gets access to what kind of data。

There are a number of standards and best practices that again have been applied in the context of security the NIST National Institute of Standards and Technology in the USA has what they call the cybersecur framework which includes something called the special publications 800 series which。

Deal with a number of different software related issues， risk management， encryption access control。

 even things like the kind of recommendations on password expiry。

 password length and so on right so lots of useful tips on how to basically go about designing systems。

Essentially best practices being encoded as sort of standards to be followed。

There is also the open web application security project OSP。

 which what they do in this case is they actually are continuously monitoring the top attacks on web based applications。

 so this is primarily oriented at web based applications right。

And they also give a number of guidelines to mitigate the common attack modes these are continuously updated they are maintained by a community of large number of working professionals those who are generally interested in this area。

 which means that it is generally very rapidly updated with the latest forms of attacks。Now。

You might wonder why web application security is relevant to embedded programming and it turns out that a number of embedded devices actually have。

Internet abilities and the simplest way by which you can sort of internet enable them is to pretty much run a web server on them。

Some of you may even have already come across examples where for example。

 a simple ESP 32 microcontroller runs a web server and you can use that in order to communicate with that particular device Now what that means is there is a possibility of sending requests to that web server and what that implicitly also means is that the web server is processing the data that you can send to it through those requests。

And therefore， you at least need to be aware of the basic kinds of。

Security issues that get introduced as a result of trying to process such requests。

There are a couple of examples in the past of know high profile security related issues。

 One of them is what's called Stuxnet right and this was an attack on。

The Iranian nuclear program Sar is something that stands for supervisory control and data acquisition it is used extensively in most industrial control systems。

 right and。Even though we am using the term control systems what I actually mean is em control right so most of these revolve around what are called programmable logic controllers which are some kind of microcontrollers they are programmed right in order to run certain kinds of simple control loops right they are basically monitoring some sensors and driving some actuators。

And in particular， the what this particular it was。

You could call it a sort of a form of a virus or a Trojan。

 the exact term does not really matter right it was a piece of software that could spread from one machine to another。

And it primarily targeted industrial control systems from Siemens， the company Siemens。

And interestingly in this case， it did not rely on the network for propagating the way that it propagated was actually through infected USB penris and for a long time。

 in fact possibly even now， penris are the most sort of common way by which viruses and Tros spread from one system to another。

There are ways by which as soon as a USB penDrive is plugged into a system。

 the operating system offers to either read programs from it or you know possibly even execute programs that are on it。

More importantly， there is also the possibility that it can just copy things onto the pen drive。

Which means that from just the action of sort of inserting a penrive into a computer。

 your pendrive is now vulnerable， it has now become a carrier of the virus right and in this particular case in Stuxnet that's what happened the penris were used in order to copy data across machines。

And the reason why that had to be done was because from a security point of view。

The decision had been taken that the machines themselves would be air gapped and what air gap in this context means is there is no network connection。

The only way of transferring files into and out of these particular machines is to use some other mechanism such as a penri in the past there used to be what are called floppy disks or removable drives in general。

 penris are the current sort of variant of that。So even if you don't have a network connection。

 it turns out that penrives can be a vector or a means by which this kind of a virus could come in。

What Stuxnet did was actually something very subtle what it would do was after all it's a control system it would monitor sensors and it would actuate certain actuators right it would sort of control the moving or certain actuators in this case what the software that it affected what that software was supposed to do was to control centrifuges that are used in order to refine uranium。

For use in nuclear power plants。 And it turns out that if you spin those centrifugs too fast。

 they fail， they start failing right and they sort of start failing over time。

 it's not that they just sort of split apart and break or anything of that sort。

 it doesn't bring the system down， it just reduces the lifetime so badly that you need to start replacing those centrifugs at a much higher rate or much shorter time intervals than you would otherwise normally have done。

So it was a very subtle kind of bug that they introduced over there。

 but it had very long reaching effects in terms of actually impacting the nuclear program in Iran。

Another example is something called Miai， this is a bonet and a bonet essentially refers to。

Sort of a robotic network right effectively what in this case。

 rather there were a very large number of machines or systems。

That were infected by one particular virus。Im using the term virus loosely over here some software right which could spread from one machine to another。

 how does it spread it basically is able to identify certain kinds of security anomalies or problems with the system by which it can copy itself onto those systems and then start executing on those systems as well and then propagate further from there。

It had reached a point where at one stage it controlled like several millions of such devices， right？

And。Unfortunately， rather than doing anything good with it。

 what they did was it was used for whats called a denial of service attack Now this relates to the problem of availability that we had discussed earlier。

By denial of service， basically what you are saying is that you are going to take certain servers offline。

 you are going to just prevent them from working。Right。

How by sending so many requests to them that the servers basically crash。

 they end up with so much data coming into them that they are unable to handle this and the only thing that the software can do is basically just give up and crash at that point。

A denial of service attack is basically sending so many requests that after some time the genuine requests that are coming through cannot be handled and therefore a person actually trying to get through to the system is unable to actually use it。

ADistributor denial of service is a particular variant of this where you distribute your source of attacks from a very large number of systems that are positioned all around the globe and by doing so what it becomes very hard for the system thats actually operating。

 let's say its you know it could be Google it could be Amazon it could be Cloudflare。

 it could be any one of the vendors。What they are trying to do is to provide a service lets say Gmail right and by just making sure that there are so many invalid requests coming in it becomes such that a genuine person who wants to access their mail is unable to do so because the system finds it hard to sort of separate out the genuine requests from the fake ones and that is effectively the purpose or the goal of a denial of service attack and a distributed denial of service attack spreads it from so many different sources of requests that you can't just block one and say you know I block all requests coming from here。

They are coming from all over the place。Miai was one of the most severe bonet attacks that have been in existence。

 it still continues to exist in various forms and there are some variants that occasionally come up but the mechanisms by which people deal with Did's attacks have also sort of improved over time still there is the possibility that something bad like this could happen。



![](img/872c2e03d1e77448f51aab8ebe54c89d_3.png)