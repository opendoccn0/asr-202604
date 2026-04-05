# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p131-P131-设置负载均衡--BV1bjAgzAEAg_p131-

Hello all students， guys， another class today here we are going to talk here about a very important part which is actually a compliment to the last class we created a cluster of instances。

 but each one has an IP address and it is not feasible for us to work with an IP address if an instance goes down you have to take over and how do we do this so here a WS it has our name of load but has elastic load balance。

 it is the very thing。As the name suggests， it is a load balancer。

 so it creates multiple instances in our AWS。It's our load balance； it does all the。

 let's say the input intelligence， let's say， and it does the distribution of。

Loads for our instances， so if any load fails， for example。

 if any instance fails or any instance fills up。Your memory capacity， CP in short。

 load balance capacity， it redirects automatically， so he is， let's say。

 an intelligence for us to be able to deal with this。

 and we also access it through a single DNS name， which as each instance has its public IP address。

It is completely unfeasible to access a public IP address for each instance。

 but creating the idea of instances， instances， so it is totally unfeasible。

 so load balance is just a single name with a single URL， so to speak。

 you can access your entire cluster。Here we will create all our instances。

 they will have the same image。That's obvious， this type of image， same type of setup。

 exactly the same type of setup， okay， we can balance our load。

So it's the same concept as internet load balancing if you've worked with internet load balancing。

 it's the same thing here The logic is the same OK， we have some specific names。

 some types of load balance that AWS works with。We have LB， which is application load balance。

It is best suited for balancing web traffic，TP or HTTPS。

He always works on the application at layerer 7。It is most used for web applications。

O network load balance The name itself says it it is more for TCP， UDP and TLS traffic。

 so you have there， for example， the application that works on these specific ports， for example。

 a VoOP server。So UDP here in this case， then network load balance comes into this list here。Okay。

 it can increase or decrease the response of our loading faster than LB。

But he's interesting because of that。And classicic does not recommend you to use it。

 is a legacy system prior to which is LB。But it handles web traffic TPLS traffic。

 but it is not interesting。Currently， we always use LB for web servers。

And the MBL for specific servers that use TCP， UDP and TLS ports。Well。

 then let's see how our LB basically works。It's very simple， the LB。

 It works here as a specific port， port 43， for example， the listener。

So we have a specific rule here。We have our listener rule。

 which receives the requests that arrive at the listener。For example， branch1， Bra2。

 or the domain Bra1 company branch2 Company for Group。

Targets right We also have our target group here， which serves one or more servers that receive this type。

 of load situation， which are the target groups that also perform checks on those servers。

Those two servers are actually intact。And then they send， let's say。

 a type of routing to that type of target。So， here is a drawing that I created here。

 simple for you to understand。We have our users here， our Listen port 80 or 403。

 which is the most common and here we have our。Rules right Do1 branch2， we create this type of rule。

The rule is that you create according to the documentation itself。

 it is important that you read the terraform documentation。

 this is important for you to know where it comes from。I took the codes and how it was made。

This is important and here we have our target groups that we are going to create and we' do our redirection。

 so it would be one direct star branch， one branch2 directs to branch2。

 well then it's not difficult to create。We will have several codes。

 let's greatly expand our PDF file that we have created so far。

So I suggest you pay close attention Here is the link for you on how our load balance works。

 the documentation， he has other explanations， the ones I mentioned and other explanations with more theory。

I won't say it， obviously， because it's just reading， but I recommend that you read it later。

 and let's look here at AWS at our dashboard。I'm here in Northern Virginia。

 which is our host one so I don't have any kind of problem with。Our account It's free。

 so we will create a cluster and a load balance without any problems。

 so it becomes easier for us to work， and we also have here for you the link to the documentation and where I'm going to get it from。

 AWSB O listening OtypeKd groups。I mentioned some rules here about Target。

How do we configure our auto scaling group and rule？So these are how we can create listening rules。

 static example， what values are we going to use？These are codes basically copied from here。

 there's nothing to invent。Basically I'm going to create our cluster with the codes that  Terraform provides。

 so there's not much。

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_1.png)

No difference， All right， so let's go then。Our archive TF， we have some settings for you to do here。

Here's the first one。Let's create ours here。Basically， our own LB。Using our AWS resource， LB。

 what would this one be look？

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_3.png)

After you read it， then you read it or the documentation itself。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_5.png)

Okay， so let's go down here。Let me see， let's create it down here。After our security group。

 let's create our AWSLB， right？So here we have our name， the type that are our subnet applications。

 Subnet。We're going to reuse what we created in the last class， so these things will remain。

We are not going to remove， then the default ids。So here it is， look。Okay， that holds true okay。

 it's important to have our security groups， which I'll modify later so Subnet parameter。

 so let's configure our load balancer to use all of our subnets and are in our cluster。

So these are the AWS cargo gang。As I said， there are several servers to be able to create a good balance here。

Then it increases and decreases as traffic increases or decreases， or some instance interrupts it。

EnZ this is also important。Well， our next step now is to create a listener for the LB， our resource。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_7.png)

Moving on here， we have to create a listener with some rules port 80， port 403。

 certain type of door that will rotate。

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_9.png)

Following our design here， we will create an AWS。Another little block of code here so we can configure it。

So here it is quite simple， we have port and port 80 in our DNA。If it is another port。

 change it here OK our HTTP protocol， and we have a default action here， a standard action。

It must have Sta 200， which would be okay。So if by default it doesn't respond if all instances go down。

 which is very difficult， but it can。If a 404 error occurs， the famous 404 will be returned。

So this here is our rule of crashing all our instances。If the cluster really does go down。

 then the default 404 response is fine， we also have to change our security group。

 changing our name to ourLB。Let's go back to our security group。It is no longer an instance。

 now it's LB， this is important because it's no longer just a single instance， it's a cluster。

I'm going to change the name。Name is no longer server test， a test of the LB server。

The rest remains the same； the part of the Egress ticket maintains that they are the doors； Port 80。

 we keep our TCP variable and our egress， which would be our exit rules。As just to recap。

 when we create our instances， there are no rules of any kind， so we need to create all the rules。

 both input and output rules。So we configured it here， let's go to ours 2。Let's play too。

 let's change the name that is in the AWS launch configuration。Let's come here。

 let's put our security groups， let's change it。It is no longer a WS group instance in LB。

So pay attention to this correction as well。So that's also important。RAAWS configuration Okay。

 it's no longer instances， it's LB because we changed here， that's right， we changed ours。

 it won't give an error。As a note， okay， this is important。Now let's inform our resource， RAWS LB。

 so let's go down here and let's inform our resource that this group has the security groups。Yes。

 it does， I even left it here with three dots。So let's go then。

It has a group which is RA AWS security groups。LB is like this。All right， so our LB is here。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_11.png)

So， just to remind you again， I took all of this out here。Okay。

 it's basically a copy of things from here。

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_13.png)

Now next we will need to create a target group， let's go back here to our target groups that we didn't create。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_15.png)

We will have to create this here for our ASG as well。For our cluster。Use our resource。

 so I'm going to take this out here， OAWS Lab LB target Group。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_17.png)

I'm taking this code here too。So let's create another block of code。Let's go then。

 a AWSLB target group ASG。The name will be this one。2 SG。VAR report，I have to change the name。

 I think the name needs to be changed。😡，Just change it here。2。Put this name here for testing。

 I'm going to leave it here as a test right here at the door。The port of our variable。

Door80 That's why it's important to use the variable。

 so we will be constantly changing all parts of the code， as the code grows。

 it becomes more difficult to maintain， so the variables， as I said， help a lot in these cases。

So continuing， here we have our default ID and our check。The check is， as I said。

 it checks which instances are healthy。They are working。

It will always check every 15 seconds and has a three second tolerance。

Health check This is very common for us to use here in our configurations。So our status is health。

 if it is not healthy， it drops。That instance is basically removed from our cluster until it。

 let's say， comes back， right。So we can get back to working。So if that instance doesn't respond。

 is down or overloaded and marked as one。Health the target group will automatically stop traffic to minimize disruption to it okay。

 so to at least and to one Health。So you can change that from here。

 so at least I have to have two machines as healthy， with two， two healthy instances。

And a maximum of 21 health2。It would be our entire cluster practically OK， so continuing here。

 let's go back to our AWS Autoscale feature and let's define R。Target groups and we define here。

Let's go back to our AWS Auto scaling group and put here what we didn't put。

So we also have to put it below in our VPC zone here。Target groups the name。And our EPLLB sorry。

Our classic remains until now。Our value is not maintained。Example for testing， go here for testing。

So that there is no problem whatsoever， All right。So that's it you can also upgrade our chat to LB as well。

In case you want to。Let me see here in our check here for LB in case you want to change it too。

If not， you can leave it like that， it's no problem。

Now it's finally time to bring all of our listening configurations together。

 our listening rule would be this one，look。

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_19.png)

Another little block of code。

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_21.png)

Here are all the settings。So， one more rule。To finish in quotes， "There is the output。

We still have it here， so we have our rules； prioritiesorities without the condition have to be everything；

 that is， all requests are sent to RAG。All of them， all of our requests。

 are forkedheed to our target groups。So everything is on track。And to finish our output。

 last year we created an output for our IP address， we created an instance， we created an instance。

 we didn't have an IP address on the panel。To an IP address and test it。

 then we create an output to show us the IP address。The cluster does not have a single IP address。

 if a DNS is a name for us to be able to do the test here， then let's create our output here for。

Show our URL。So here's a brief description。There is our query test。

Our accesses will not be viaIP address， yes it is through DNS， always through DNS。

 because this is where you will go through our load balancing rule。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_23.png)

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_24.png)

So always， always by DNS， never by the IP address of each instance。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_26.png)

As I said， he will do all the configuration and intelligence， so to speak of balancing。To load。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_28.png)

So that's it， let's review our code here now。We will be able to test it。Let's come back here。

 We can review。

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_30.png)

Each part， so I changed our region in My Sao Paulo， there is one which is the state of Virginia。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_32.png)

Northern Virginia。Our variable remains on port 80。Our resource， which is the server configuration。

The image has to be changed。If you change here to the region。

 we are working with the Sao Paulo region。We changed the image too。

 it had to be changed too This was the confirmation in the last class， the security groups。

 we changed the name， our data remains the same。And our cycle also continues。

 it hasn't changed anything here。So this part here remained intact， right？

The date the SBPC also remains nothing has changed and our subnet is as well。Nothing has changed。

Now comes the bigger settings， our auto scaling group Test server。Our server。

 we didn't change ours either。We put these two lines here。

 our target groups will certainly point to ours。It's ours， AWSLBR target Group， AESG。RP。

LB sorry about the size of our cluster。We don't change old here。This test also didn't change much。

Continuing our security groups， we changed the name before it was an instance， now it is LB。

But the rules have changed， the rules remain， they remain intact， okay。

 we just changed the name for correct reference。Okay。

 continuing here our AWSLB test has our name cluster type application Subnet here too。

We'll not change our security groups， weve pointed out the correct name here now LB。

Continuing our AWS resource HTTP port 80。Here is our balance blog。And everything else， same， right。

 if not， if it does not return the cluster， a traditional 404 error is returned。So it remainsWell。

 here the WS Group's ASG Terraform port to port variable here Protocol R， ourVPCID。

Our beloved health check。So the center status must always be maintained every 15 halves and3 halves of tolerance。

So it's pretty quick。So if you want to change these parameters， you can change them too。

 feel free to limit how many healthy or unhealthy machines there are too。This is important。

Finishing the WS here， roll the SG priority without the condition here， our action。

 our default target。So what do our routing rules do？And finally， our beloved DNS。

 our name that we will use to do the test of wanting。So guys， that's it， everything is saved。

Everything is fine。The file is there for you to do。Oh， in case you missed it。The file is there。

 just fine， now it's time to test Terraform applyly。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_34.png)

Let's go now。Terrraform。Apply as it will change a lot of things。

As we have already changed many things。So there will be a lot of things here for us to change。

Let's see， so a lot has changed， we made a lot of changes to our file and here are all the changes。

It will be changed or our security groups here will be nothing but a replace。So that's quite a lot。

Our auto scaling was created in our listening， our listener rule was created， it was also created。

Our target groups were also created as security groups。It will be destroyed if I'm not mistaken。

 it will recreate again。So that's it， then we have our beloved output that will show our URL。

So what a yes， it will take a little while to create。Well， we create a lot of things。

We create several things， several configurations， several clusters， you can follow it here。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_36.png)

Open your AWS panel and the creation is being created here， it is listed as pending。Instances。

 there are two instances， distances， let's get off here， security groups。Only the name change。

 but the rule is the same exitit and entry rule as you can see it's the same let's go down here to network interfaces。

Each one will have a network interface， as I said， the guy won't have a network entry。

 but we'll enter via the URL， so let's look at our load balance here He's the one who's going to do ours。

Are balancing。So here's our name。And we also have our availability zone here。And we have our DNS。

 look here。So this is the name we will use to test whether we want to access our cluster。

So it's not by IP address， it's always by name。😡，But you will see that soon。

 here in the destination group。That would be our target。How many are there。

 how many machines are healthy or unhealthy？So we have two machines here。

 what about our auto scaling？We also have here in our auto scaling our two machines。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_38.png)

It is running， but it's still creating， it still is， it really takes a little while。

It takes a little while， I made some settings here before this class。

 so I think it destroyed something that was left。So。

 but it is already being created here so we can do our test here。

I took a brief break because it took a while， but here it is。Our log turned green。

It was completed successfully， and we have our URL which would now be our test。

It is through this URL that we will access our web cluster。Then copy our output here。

We already saw it on our panel。Then do a curl and test hellello world on Port 80。Look， how cool。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_40.png)

If you copy this URL and put it here in your。Is the Comp URL also working correctly in your browser？



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_42.png)

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_43.png)

So that's the cool thing。You can do the tests， turn off an instance。

 and see how your cluster will behave。

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_45.png)

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_46.png)

That's cool too， I'll leave that for you to test。But it's not working。

 our load balance is now working。We already have our entry rules here， so everything is fine。

Here is our monitoring。I have a part of the monitoring here， how many requests？Were sent。

How many errors？

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_48.png)

So guys that's it Now we can destroy everything Look how cool we do our normal terraform destroy。

We build and destroy， this is the practicality of our terraform。

So it will destroy everything we created that is important if you are working with the account。Free。

 let's leave it running unnecessarily。And here we go， let's destroy everything， erase everything。

 then you can go back up and take the tests as many times as you want。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_50.png)

All right， so our terraform， destroys everything we created in a practical way。Because。

 imagine if not， you had to come here to the panel and to several pages。Come here。

 come here to the upper scalinging。Come here to the destination Group。

 Group network interface here at the resort。

![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_52.png)

So I had to erase a lot of things， so destroy in the same way that it creates very easily。

 it erases everything， very easy， so this is our terraform。Manage our clouds in a very simple way。

So just wait here。I won't end the class here， but class is over for today， if you have any questions。

 just ask， you can send a photo of our course and read the working documentation with a lot of concept。

For you to read。It's all there， the code， the codes are all there。

 it's important that you read for you to understand and know how it works。



![](img/f47f6eb34cd1affa9c385d6cdf6c6e89_54.png)

So guys， that's it and see you later。