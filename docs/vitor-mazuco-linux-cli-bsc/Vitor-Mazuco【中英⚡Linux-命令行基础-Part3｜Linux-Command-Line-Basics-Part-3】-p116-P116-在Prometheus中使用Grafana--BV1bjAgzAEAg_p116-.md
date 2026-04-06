# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p116-P116-在Prometheus中使用Grafana--BV1bjAgzAEAg_p116-

Hello to all students Guys， Another class this time here。

 let's install our rifana on our machine here on our Linux。And we will also do our indexing。

 our configuration in our data source from our Prometheus。In our rifana。

 so the scheme will be more or less like this， we have our Prometheus server here。

 which we have been working on throughout our classes in it。Has all the settings in it。

 but our targets will be our hosts， which is ours in。Our servers。Our note Explorer， our Ping。

This ping， among other things。So with Prometheus， we will do our indexing the pain from our server to ourrifana。

As I said， Grfana， it is an excellent dashboard， it will create excellent dashboards and much more。

Better than Prometheus himself。Okay， so Prometheus， he is excellent in the metrics part。

 he has all the metrics we have ever studied all of them。

The metric settings of our searches and searches vary， very well advanced。That's excellent， however。

 in the visualization part， in the dashboard part is very bad， it's very simple。

 as you may have noticed。That's where the graph comes in。The graph is excellent for this。

It is widely used in the Dashboard visualsization section。

It is widely used not only to create our metrics， our dashboards， our graphs。Anyway。

 from our Prometheus， but it is created for many other types of systems， okay。

 let's do our installation here。I'm going to install our own graph and our own Prometheus。

 but you can install the graph。No other machines on another host okay。

 but it has to be accessible to your server。That's the basics， so it has to be accessible。



![](img/946d48dfa477215cb87ccff0293e1ef0_1.png)

Well， I'm going to do the installation on the Linux machine， which is an S。

 which is a Red Hat system， but me too。If you want to， I'll leave you a quick tutorial。

One of the commands for installation on Ubuuntu server System， for example。

 so the first thing is to use the update， if you haven't used it yet， use our updated command。

This is important， I won't use it because I already used it a little while ago。

But the most important thing now is what are we going to do， let's create a file。

 use your text editor。😡，NannoVm are some other text editor to create a repository file of ArFA。

This is important， so let's use Vim here and just copy and paste our repository here， look。

So here we have the name of the record， where you collected our base with all the GPG keys。

Here we have the keys， the verification and everything else。So where will our keys be。

 our certificates All right， let's save and let's DNF。

It will automatically update all our repositories， including the Grfana result。

Right that we have here。We just finished our installation， so it will update here。Updating here。

 so here's a quick summary。The light Grfana Anyway， there is our fingerprint which is important。

 our keys are A Y that is to be able to enable our repositories for our good。If you want。

 you can also use the DNF infofo command so you can see which system。From the graph。

 which version you will install？The graph changes very constantly， so when you， the student。

 are going to do this type of graph。Command it will be different from my class here。

 because as I said， the graph has a community。It is completely open source。

So it has a free license and it's community based， so updates are very constant。So every hour。

 practically every month， updates are being released， new versions of R。Graph。

 so there will definitely be a different version， but the important thing is to always use the stable version。

 I never use BeA versions anyway because it can contain a lot of bugs， so if the stable version。

 which is the most recommended indeed， so here's the new version。But as I said。

 your version will definitely be different from ours。But there's no problem at all。Once that's done。

 let's now do our installation。We made our repository。

 let's do a DNF install Ygraviar to install Grfaa。And all packages that need all dependencies。Anyway。

It's important to us。Then we will install our service in our graph。

 use it to run its demon and enable it。Here is the demo of A Rafana。You can run these commands here。

 the demon reload。If you want it， it's here。Rrifana services enable here。

And start the service in our Grfana demon。Then you can see your status too， you can view your status。

 no problem at all。If you have CTL start Grfana server， sometimes it takes a little while。

The first one。It might take a little while。So after our start。

 you can change the status to see sometimes it takes a little while to run our rifana here。

 we have to load a lot of stuff。So sometimes his demon might take a little while。So having done that。

 let's now open our doors。From our firewall， you can give the service and port 3000。By default。

 another port can also release， reload and open your host name IP address。

IPV4 IPV6 IPV4 here is the address of our Prometheus and then we can come here。



![](img/946d48dfa477215cb87ccff0293e1ef0_3.png)

![](img/946d48dfa477215cb87ccff0293e1ef0_4.png)

Door 3000。Then our Gra dashboard will open here， as you already know， it's not the same thing。

For those of you who don't know， admin admin is the login and password admin admin and then it asks you to change your password。

I will change here password 123456123，456， obviously， use much better passwords than that。

You won't use that kind of password there； here is ours， theoretically ready for us to use。

And now what are we going to do， let's pull the data。A Prometheus forard Rafana。

And there is the most basic way， Come here to our data source， the data source。As I said。

 Grfana is just a dashboard， it only serves to create our tables， graphs， in short。

 all our dashboards。All our best views。So we have to add a source from where Grfana will collect the information。

So let's use our API from our Prometheus。So let's see here click on Data sourcesces。

Or you can come here to click here in the part of our connections too， sure that they will be ours。

Data sources and you can see that here we have a lot of things。It's not just Prometheus。

 we have many tools， many programs。Other programs that we can use in our graph。

 so that's why it's widely used， it is very complete。There's a lot here between them。Among them。

 we have our Prometheus here。Look at him here So， besides many things he has here， our Prometheus。

 he who we will use click here on Prometheus createreate Prometheus data source。Created。

Then it will automatically redirect to this page where we have to configure our IP addresses。

So you can put the name for Metheus Ser here or whatever name you want。

Or the name of the location Prometheus， locationcation XPTO， in short， whatever name you want。Okay。

 it has to be simple and easy for us to access。This is the most important part is the URL。

 IP address， host name， IPV6， in short， it has to be the complete URL。

 so let's come here and add the IP address of our Prometheus， including Port 9090。



![](img/946d48dfa477215cb87ccff0293e1ef0_6.png)

![](img/946d48dfa477215cb87ccff0293e1ef0_7.png)

Remembering that the forum must be accessible to this Prometheus。

The graph has to see this this part of our Prometheus URL， this is very important。

So let's see here Since we don't have authentication for now that's it。

 we are going to add an IP address， it has to be correct， including the port。

 that's all we see here in saveve and text to be able to save and test to see if it was really a success that are。

Connection to our API is okay， so have you been connected yet？Have you been connected yet。

 it has already been configured， and now we can create our dashboards， our rods。

 dashboards that we can create。So by default， I'll leave that for the next lecture。

But you can come here to dashboard and import some standard dashboards that it allows。

You can come here and click on a Dashboard 2。0 status and recording metrics as well。

You can import it too Okay， these are dashboards that we can use。

 but I'll leave that for the next class。So the important thing is that we have already created a connection with our Prometheus here。

 the IP address， it will be our default font。So every time we create a metric。

 create any type of graph。Our default view will be it。Here we can explore this。

 we will see in the next class how we can do this。That's fine。

 but the important thing is to keep it connected and functional。

I hope you enjoyed it and we will continue in the next class about our Grfaa and Prometheus integration。



![](img/946d48dfa477215cb87ccff0293e1ef0_9.png)