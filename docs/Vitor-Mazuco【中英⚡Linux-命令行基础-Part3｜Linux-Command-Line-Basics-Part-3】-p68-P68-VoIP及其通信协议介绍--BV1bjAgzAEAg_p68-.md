# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p68-P68-VoIP及其通信协议介绍--BV1bjAgzAEAg_p68-

Hello， everybody。

![](img/a1c4f17d7e7ad5fb79bde3969beef41c_1.png)

Well， today we are going to give a brief introduction to VoIP。

 which basically means voiceice over IP。It is a technology for making telephone calls via broadband internet instead of using an analog line。

Simple as that， so it's another VoIP technology； it is a type of network protocol， that is。

 there are standards， rules for its origin and destination traveling。Through the TCPIP network。

 so being like this， gathered and reorganized so that the voice is reproduced。

So we have several types of protocols for the types of standards to be able to follow so that it is configured。

 correctly of VoIP， that is createre a VoIP network here， then its main function。



![](img/a1c4f17d7e7ad5fb79bde3969beef41c_3.png)

When it was created， it was introduced in the reduction of costs and also of telephone bills。

And the integration of all platforms that enable the use of this technology。

So we have here three big companies that are largely responsible for the use of VoIP and they show。

In fact， cost reduction and also its integration with WhatsApp。

He was the one who managed to reduce it a lot。This is largely responsible for having managed to drastically reduce the costs of cell phones。

You don't know when cell phones started about 20， 30 years ago。

The cost of a connection was very expensive， so it was very expensive， and this continued。

Over the years， operators have not modernized much and so on。

Then when WhatsApp was created and even more so with the integration of voice over IP。

 the rates really dropped。No one wanted to call and make calls anymore；

 Whatsapp managed to take this down。Unlimited calls If you have a Wifi connection。

 you can make unlimited calls without any additional costs Okay Telegram is Skype 2。

There are other great applications out there that can use VoP。

There are also several types of other technologies on the market after WhatsApp。

Many and many applications use VoIP nowadays， so VoIP is a kind of standardized protocol。

And already consecrated in the world， so you can use it with peace of mind。

 and asterisk is no different。

![](img/a1c4f17d7e7ad5fb79bde3969beef41c_5.png)

So the protocol uses VoIP for call signaling。We have a few main types of protocols。And they are open。

 they are open source among themselves， the SP， the H323248 and the IACCS， among many others。

I don't know exactly which WhatsApp or Skype uses， but these are the main ones we're going to use。

In our asteriskous course。They are free， they are open， they are open source。

 so you don't have to pay to use these types。Of protocols。

 and these protocols are only responsible for your session management。That is， he is。

 it is only possible to know whether a call was established while it lasted。



![](img/a1c4f17d7e7ad5fb79bde3969beef41c_7.png)

Okay， then we have other types of protocols， the Codex。We'll talk about this later。

So the transmission of voice， video and data media uses another protocol in the so called transport layer。

Of the OSI model which are typically RTP， which also operates over UDP。

Then it would be another type of protocol。We won't work too much on this。

 our focus is our asterisk S course。

![](img/a1c4f17d7e7ad5fb79bde3969beef41c_9.png)

We will also work a little on ICS as well。

![](img/a1c4f17d7e7ad5fb79bde3969beef41c_11.png)

So basically asterisk is not any kind of subproxy， so asterisk is not either。

It is also not any type of sip。Asster director and yes， in fact， the media gateateway that is。

 it just connects two SI channels or。

![](img/a1c4f17d7e7ad5fb79bde3969beef41c_13.png)

IAX， in short， as if they were PBX channels， All right， so that's basically it， he is a connector。

 so to speak， SP channels are fine， it's IAX。

![](img/a1c4f17d7e7ad5fb79bde3969beef41c_15.png)

Just to finish， this was developed by Addison with the aim of establishing communication between asterisk servers and their derivatives such as Isabel PBX。

Elastics finally are all there， this is to communicate between asteriskis or IAX servers。

This is the protocol to be used。So it has several advantages that are bandwidth saving。

 so it takes advantage of a single ICS connection type for multiple simultaneous connections and also。

The ease of crossing networks with firewalls and NAT。

So this is the main type of protocol used between asteriskous connections。

If you want to connect two or more servers or as many as necessary on the same network。

Use the IAX protocolcol， we will also show this in our classes later on， then you ask me。

 but there are certain devices that have the IAX protocol。Yes， we have some types of equipment。

 but it is not recommended。

![](img/a1c4f17d7e7ad5fb79bde3969beef41c_17.png)

The scenario and good Pra for creating scenarios using asterisk。It's like this。Then。

 connection between asterisk servers， always IAX。Connections between gateways， zippers。

 soft phones and cards。From the SI protocoltocol IP phone， anyway， all that， and SP。

Then O's E points， it will always be SP protocol。And connections between asterisk servers。

 asterisk Sers and Isabel PBX。Anyway， it's always the IACS OK。

 so these are the best practices that we will follow in this course。

So in the next class we will talk about CodeX， which is also a very interesting part。



![](img/a1c4f17d7e7ad5fb79bde3969beef41c_19.png)