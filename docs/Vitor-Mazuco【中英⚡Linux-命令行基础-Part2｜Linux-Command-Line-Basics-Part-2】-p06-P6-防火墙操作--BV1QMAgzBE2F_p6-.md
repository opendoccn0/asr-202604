# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p06 P6 防火墙操作 [BV1QMAgzBE2F_p6]

Hello， everybody。Guys， one more， this time we are going to talk about firewall settings here in both the most used systems。

 which are Red Ha， Sos， fedora， etc， and in the system， Uuntu。

These two systems use a specific firewall， the Midwest system or fedora， anyway。

From the red Ha system， or is it their firewall that is our system that they use？It'subununtu。

Specifically in this system， it uses the FW and it uses another firewall system。

Have you studied about this， if you don't remember。

 see the firewall section for this step by step guide。

 but let's create a script to facilitate the configuration of these two systems。

These are simple settings， configurations such as adding services， removing services， add。

 remove ports， or some other type of configuration。Okay， so let's start here。First。

 we need to release these two services。Both services must be active and running in order to work。

Here is our script。So here in the Midwest system， we have a rock Linux。In truth。But both are same。

 So red hat systems。So we need to see whether it is active or not。

 then start it and see if the system is running。G enable file now。A firewall。

The firewall worked and on the Uunntu system。It is not suitable for Debian。

 if you are using Debian it will not work， this system only runs on Uuntu。

Give a start here on the Uuntu system。G an enable。Yes， run pseudo enabled to make it work。

Then give a yes here。All right， so both systems have firewall enabled； this is important。

 now let's look at our script here。

![](img/a653f9e927b7a74dbaf44901c48c0d4d_1.png)

It's a script， it's not very long。It's not too difficult to understand either。

 it's basically more interactive。So here we have options1 to9。

They are just written to store here in our variable here in our script。

It will read the option that we read， we typed from1 to9， then it will put it here。

Let's use the case right， we're going to add our case here。He will see what number you entered。

Here's what's going on， what's here？Okay so if it's 1，2，3， anyway， if it's1，2，3， and so on。

 there we have one here two， it's not very difficult， it's quite simple。

 it has more echo than anything else， it's here， the services you want to be listed。So you write。

 for example， SSH， MySQL services， for example， Post Service。Web service service in short。

 some kind of standard service remembering that these services are standard services。

 they are standard doors； if you do not use default ports。

 you can configure here or choose the options， for example， of door。

 then you can change or remove the port。Both no TCP and no UDP。Okay。

 so you change and you add or remove services that are standard ports， that is， you don't。

Have default ports， you use the Change ports options。Then you choose the right number。

 the door number， whether it is to open or close， remove or take away。

Here in Ubuuntu we also have the option to change our whitelist， whether you add or remove。

So you can put IPs or ports in your whitelist or not。Right。

 and then you can list the current configuration。So these are basically FW commands。Right。

 FW allow delete things we've already seen in firewall classes for these systems。

We are putting our configuration here。That's basically it okay， there we have them all。

We have a foreign who is a neighbor， and we have a dumbmdm who does。

Make the configuration and finish。They all follow this same rule， that same order。

So there is no difficulty in understanding here。It's really quite simple。

 it just has several options。Here is our ID to store the option in memory and execute it。

So you choose the option here and it executes， it stores the options here。

In our variables that you entered。So， for example， you type an IP address here。

 it gives the right command and stores it in this variable。

 that FW81 and then it goes and executes these two variables here in our command。

The command is this one， FW deletelete all。If you type this command here with the port number and the IP address。

 it will give the same result。The same result。And finally。

 we have here the nine that executes this command。

![](img/a653f9e927b7a74dbaf44901c48c0d4d_3.png)

And the FW if you copy it here and run it here， it will give the same result。That's all， right？



![](img/a653f9e927b7a74dbaf44901c48c0d4d_5.png)

And in our red Ha firewall systems， it is also the same thing； it's the same logic。Okay。

 it's the same logic， we have it here for you to be able to add TCP or UDP services or ports。

Then we also have the rules If you don't know what it is， check out the firewall class。Okay。

 we explain what it would be， but there is also not much difference from our configuration。

We have the commands here， the right ID， so you choose your option。

 it will store here in our variable here and are reading it。We'll read and we'll store。

And it will run a， a case in， if it is number one， for example。

 it will run this little block here of service number 2，3，4， anyway it will run on the same blocks。

The logic is the same， the concept is exactly the same， only the command changes here， one is FW。

 and this is Firewall， as an MD。Here is our command， then at the end of our configuration。

 it will run the firewall reload。Just that， okay， here it's just reading and just echo。

There's nothing D+ here。And here we have our settings。In our FWFW1 an option 2， FW0304。

These are our variables that we created。And finally。

 here we have our firewall list all if you take this command here and paste it and run it。

 you will get the same result。

![](img/a653f9e927b7a74dbaf44901c48c0d4d_7.png)

We have。

![](img/a653f9e927b7a74dbaf44901c48c0d4d_9.png)

So it's quite simple， but it helps because sometimes you need to configure the ports， configure， etc。

 you don't need to keep typing everything all the time。This isn't boring。

So it's a script to really make your day to day life easier， Okay guys？And the rest is the same。

 it's not very difficult。There's a form here for all of them and one for Dan。So that's it。



![](img/a653f9e927b7a74dbaf44901c48c0d4d_11.png)

Now let's test it here Now let's start with our Linux。Let's go。

 so here is our Bsh Firewall shish file。Let's list first let's choose option 9 from the list。

 so I have here some services already activated， which is our cockpit。HCP。

 Postgres and SSH have the interface here。Anyway， let's configure the port here。For example。

 let's add a door， so let's run the batch file again and add the Change port port。TCP Typort。

 let's add the option 3 door 1443。For example， success。Okay， let's see it again。Run abash option 9。

It worked here。Then it's fine。Let's remove it， so again， let's remove our door here。

Here option number4， change the port。Removing the TCP port is 4443 success。Let's run it again。

 our bash。Option number9 has been removed in services 2。Okay， let's remove our cockpit。

Let's remove the service。Option number two， put the name of the service。Cock bid ready。

You can list the services okay guys， remember that there is this option here。Let's review here again。

 Shall we change，'s go， let's it to9 The cockpit has been removed， let's list the services。

 this is only for red hat seats。These are the services that the system already has。

 remember that they run on standard ports。So if you want to change another port。

 you have to configure it by number even my SQL， these are standard doors 33-06， we have a door here。

The Web port， port 80， IMap in short， a lot of services。So that's how it works。On Uuntu too。

 let's see bash here。The FW Schish remembering that these two files are available for you to download。

 so that you can follow along correctly， the logic is the same。Let's list option 9 first。

 it's activated。Let's list one service here。Let's choose option 1。Let's choose the SSH service。

Look how cool it's already hinted at IPV62。Here we go again， bash again。Let's choose option 9。

 let's list how it turned out Look here TCP22 was added， so our firewall is working here。

If you run with IP tables。Knowing that it will work too， that in fact， the FW is an IP tables。

 only prettier， let's say。Easier。Here is our IP tables working。Well folks， that's it。

Let's add it here。Shall we add some kind of door to the door？3， add 4。Three added， let's go again。

Option 9。List。F， three， hello， okay， then that's it。

Then they can manipulate and configure these two shell scripts very quickly。Well， folks， that's it。

I'll leave the file here for you if you have any questions or concerns。

 you can ask them on our course forum。And our platform there in the comments section there。

 so that's it and see you later。

![](img/a653f9e927b7a74dbaf44901c48c0d4d_13.png)