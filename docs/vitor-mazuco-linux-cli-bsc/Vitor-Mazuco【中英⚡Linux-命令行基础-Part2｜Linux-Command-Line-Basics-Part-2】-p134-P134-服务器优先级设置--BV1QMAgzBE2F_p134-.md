# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p134-P134-服务器优先级设置--BV1QMAgzBE2F_p134-

Well folks， this is another lesson here about replication and MongoDB。

 in this class we will work with priorities between our instances。

So here we have a few different instances in our system of our MongoDB。Let me show you here。

So we have some instances here， then， so we have our ID0， R1。We have our ID1。

 which is our Mongo2 and we'll add a new one here， a new instance of。Ar Mongo DB。

 which is Ar Mongo Db3。We're going to work here too， so let's come here and add a new node。

 the new MongoDB。Here there is no fear of number three with door two at the end of two。

 the same process we did。See if you can give the word here。

And let's see here in our status if it was actually added， so we have three， we have three， Mongo DB。

 three servers。Here in our network， which is ID01， we have a priority here。

We can later define ID12 is IDId2， which is our Mongo 3。

So here's some information if you want to see it。So we can see here， for example。

Let's visualize here， let me change our our instance here。She must have moved here， like our primary。

So let's see a conference here so we can see。😊，So priority is very important because it is where we will define the priority of who will be our primary server。

 our secondary server， etc， so we have our ID0 here so the priority decides 0 and 09。

 so it goes from basically our priority， it goes from 0 to 1，000， so if the priority is set to0。

 it will never become a primary server in the value。

Of 1000 and the maximum with precision between floating points。So here we have our ID1。

 which is our priority  one， which is the default that always comes。And ID2。

 which is priority1 as well Okay so if you want to change， for example， our services here。

On our primary server， the secondary server， you just come here and change our priority。

So how can we do this， let's come here to our primary server and let's add ours。The configuration。

Let's first set it with the CFG command equal to conference。And let's set our configuration。

So I want our ID0， which is ours to be the primary， so you just leave it with。

A priority with the highest value than others come here。Priority for example， 5。1 Tu or ID0 TAu。

It's our number one ID。Take priority 4。1， for example。And ID number2 or3 is priority 3。1。

 that's fine。And that's it， when we finish our configurations， there is only one config。

Then you click OK， obviously， and you see here in the log section of our Mongo， our configuration。

It will automatically show you our replication。And ours， what about our setup transaction？

So just wait a little bit and here it is。Transition primary completete database write aloud。

So he's already been traded， so it went from secondary to primary and it's already synchronized。

 working and it's already。With our primary server here。

Do you see here so you can see what has already been changed here and give a config。

 a CFC and a config to see the。Our replication。So our ID0， our Mongo 1 OK。

 our host is as priority 51 Rs。Id1， which is our Mongo2 is priority4。One， you can view our ID2 here。

😡，Our Mongo 3 is at priority 3。1 so you can create as many and as few MongoDB instances as you want no。

 there are no limits to this， just configure the name of our priority correctly so we can configure it。

 okay？So remember the pattern is always one， so they're all going to be one in all members and you change the value of your priority here to change who will be primary。

And who you secondary？And now what can we do？Let's go to other types of settings here。

So what are we going to do come on if you want， for example。

 to work if you want to work on one of your members。😡，If it never becomes a primary server。

 then it will always have a secondary server even if that primary falls， so how can you do this。

 Just come here to our members's configuration。It is set to priority value equal to zero；

 there it is， it will never become a primary server， even if the primary server goes down。

So let's do this configuration here。Come on， let's set it up here， let's trade our Mongo1。

 here we will leave it as0 and here also in our ID1 as server with priority of0 in。

You will see that we will leave ID2 here as priority here， that is the same one。

This will be seen when we change or even turn off our Mongo 3。Let's turn it off。For example。

 to do a test， these two servers here will not change the primary server on either of them， okay？

So let's see here how it will work。So let's go， let's come here to the primary server Okay guys。

 when you're going to do some kind of configuration in your replication network。

 always change or mess with your primary servers。So let's see the config here。

Let's set our priority here， our ID， our ID1 is priority0， our ID0。As priority also equal to0。

 it's just2。Which will be left here as 3。1， so technically two will be a primary server。

So let's take a look at the config side here。So we can see how to do our configuration here。

Let me see。One and it will not allow changes because we will change it as if it were a primary server。

So you can't do this if you want it to be a primary server in the future。

A server finally configured incorrectly， so what are we going to do Shall we set it up again？



![](img/7722df200f913df4cd8487f44ae9fce6_1.png)

Let's do it， let's leave this one， our server here is primary。



![](img/7722df200f913df4cd8487f44ae9fce6_3.png)

We won't touch it。And let's set this one here and this AD2 as our secondary server。

So let's see here this priority configureg number 10 is member 2， which is our ID。2 is also like 0。

Let's reload。All done。 Now it worked。Let's see how it turned out。Here the priority is zero。

 R IDD2 is priority0， R IDD1 is。Let's do a test， let's turn off this MongoDb1 here。

 so we can see and see that it won't change。So let me turn it off here。Let me turn it off here。

 let me turn off this instance here， let me out， here is our key。

 and let me turn off this instance here so you can see that neither of those two will become。😡。

The primary， I turned it off， OK， I turned off the Mongo instance here。

 and you can see here our Mongo DB that it。Is trying to connect over time you can see that it is trying to connect and it does not change。

His status， the secondary one， and let's go to Mongo Db3 as well。He can't。

 it will try to connect to Mongo1 and it can't。And let's see here he's also secondary。

He doesn't leave high school at all。

![](img/7722df200f913df4cd8487f44ae9fce6_5.png)

You can view it here。Okay， it's off。

![](img/7722df200f913df4cd8487f44ae9fce6_7.png)

You can see here the priority of ID1 is0。Our ID2 is also zero， so you can see the two of them here。

Both them and this one Never， none， none， none of them changed the primary server；

 they all become still secondary server。Even if you shut down the primary server， OK。

 so let's go back here to our instance。Let me just come back here with our command， here's the Mongo。

Just bring him back here。And see that he actually voted as a primary。Our service here。

We can see the primary school ready here， look， only you can see it here。

It's good that you always follow up to see what was configured here connection except。

Then he became like a primary server； you can see here the stop application transition to the primary server completed in the databases。

Were rewritten。And now they will receive data from others。So you can see here， oh。

 so the primary sector again。All right， here it is， nothing has changed。Both of these two。

 as Mongo3 become， are still as secondary servers of our replication。Even if you force it。

 even if you use force Stop command， they will never become primary servers on their own。

Of your priority。Well guys， now we have another class here， another cool configuration。

 how can we still leave our member？Our member here is zero priority。

 How do I hide it as a hidden member， you can view the here。This one is hidden false。Do you see here？

They are all false。None of them default to true， so what is a hidden server？A hidden server， guys。

 they'll basically be invisible to our customers。They will not be displayed in the DB Master command and similar administrative commands and for all。

The ends， they will also not be taken into consideration by their customers。

So basically your clients will not be able to see basically anything on these hidden servers。Okay。

 but they can vote in the elections of who is a server or who will be a primary server or。

Who will be a secondary server， but if you have， for example， a hidden replica set， for example。

 this one here？And these other are hidden servers， for example， just for replication purposes。

 they will become。The same level of main servers to hidden servers。Okay， then guys。

 how do we do this so we can return？Let's move our server here， Rs， which has an ID of zero。

We want that this kind of configuration you have to configure only for your server that will become the primary server。

If you are working on a primary server that will later become a server。Second。

 this type of action is not allowed OK， so let's make some changes right here on our primary server okay。

 so let's go， let's move our hidden server here and then give it a config so we can see it。

So they are all like fake， in false and wrong in false。

 remembering that in order for you to leave them as hidden servers， they must also be mandatory。

With priority equal to0。Since they already have a priority equal to zero。

 I'm just going to change our hidden here。So you come here。Ours is very simple。

The configuration suggests zero members， we're not going to show how number two is the same。True。

That's all Give us a config here so we can change it and see if it's okay here。The operation worked。

You can see here that if it is going to be changed in this type of configuration。

 it will be finalized。Here our connection to our server and reopened again。Then he paused slightly。

It has already been automatically uploaded and we will see here how it looks。Give a config。

 reset a config。

![](img/7722df200f913df4cd8487f44ae9fce6_9.png)

Sorry， nothing has changed here。

![](img/7722df200f913df4cd8487f44ae9fce6_11.png)

Here in ID1， it isn't either， but here in ID2 it does。Look here at the true ID。

And our settings were done successfully。And finally， here is another configuration。

 and in some cases， right or some cases will be very important。

 you have to configure or create a delay。Of our replications， a delay， a delay in our synchrony。

In our replication to our primary server， Tower Secondaries。How can this be important to you？

So imagine if， for example， you were there。A large amount of data and a delay can be important。

 because this can prevent your error from occurring。Is not caused by humans。

 they can usually spread quickly， so you can help with that。So， for example。

 did you do something wrong， did you delete any kind of database？

Did you perform some kind of improper removal or even some kind of update incorrectly？And if。

 for example， you have several types of replications， automatically that error or that。

Any possible mistake you made will also be replicated to all your servers instantly。

So to protect ourselves against this， it's always good to work with a delay。



![](img/7722df200f913df4cd8487f44ae9fce6_13.png)

So， for example， we have this server here， which is our primary。Did you make some kind of mistake。

 for example， delete some database anyway， did you do anything wrong if you set a delay。

 which is the delay， which is this little field here？



![](img/7722df200f913df4cd8487f44ae9fce6_15.png)

So it will take some time for you to determine what kind of self or what kind of setup。



![](img/7722df200f913df4cd8487f44ae9fce6_17.png)

Here from your primary server， reach the secondary server。



![](img/7722df200f913df4cd8487f44ae9fce6_19.png)

So this is quite interesting， it's a form of guarantee too。

 it is also a form of protection against your data。So how is this going to work？Let's go here。

 it's our priority。Remembering that this type of delay configuration must be mandatory。

It must be a hidden server， it is a server with priority equal to zero。

 just as we've already done that， I'm just going to change the slave delay。

So let's configure the config here。Let's just change the delay part here。So remember it's in seconds。

 okay， so I'll leave it here at two hours， but you can change that。No problem at all， So here it is。

 members of Guala Duis slave De 7，200。And that's it。

 and give the config to reconfigure your settings。All done。You can， let's go。

 let's see here in our Mongo 3。You can see that it will make the changes。

It will create our replication， and then it is our synchronization。

It will revolt again and we will see here if it really happened here or if there was some kind of configuration。

Look here at our delay， Are you seeing slave delay number long 7200？They all default to zero as well。

 so， but you can come here and change that value as well。So guys。

 this is just one of the basic settings that we have， which is important for us。

Always be careful when we are going to handle a type of replica of course， right people。

 always use MongoDB instances across physical servers separately。If you are using virtual machines。

 always verify that they are actually mapped。Exactly， if your network is configured correctly。

 use firewalls to block access to ports or unauthorized access。And obviously。

 use a VPN if you have more than one location。This type of communication is being used over the internet。

Use VPN to ensure your safety， interesting in your databases。So that's it， I hope you liked it。

Doubts， questions only on my course forum， hugs to all。



![](img/7722df200f913df4cd8487f44ae9fce6_21.png)