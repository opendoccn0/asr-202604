# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p103-P103-PromQL介绍第四部分--BV1bjAgzAEAg_p103-

Hello， how are you？

![](img/bfabde4e94ed7de774c655f4227bdddd_1.png)

Well， one more class here about Art Kelly and in this class here you will understand a little about metrics。



![](img/bfabde4e94ed7de774c655f4227bdddd_3.png)

How can we， for example， limit the job label and depending on what we want？



![](img/bfabde4e94ed7de774c655f4227bdddd_5.png)

We can also limit the instance or some type of handler， for example。



![](img/bfabde4e94ed7de774c655f4227bdddd_7.png)

So let's work with， for example， our selector that performs the function of limiting by labels。

Or our labels。

![](img/bfabde4e94ed7de774c655f4227bdddd_9.png)

So we've seen a lot of configurations and examples so far， but let's understand how it works。



![](img/bfabde4e94ed7de774c655f4227bdddd_11.png)

Let's take a metric of our memory from our memory process。



![](img/bfabde4e94ed7de774c655f4227bdddd_13.png)

Then， process。Underline is resident memory bys。

![](img/bfabde4e94ed7de774c655f4227bdddd_15.png)

Let's use this metric here。When we execute， we have two jobs or two， two types of faces， let's say。

 and we will use。

![](img/bfabde4e94ed7de774c655f4227bdddd_17.png)

Our selector， which is this one here。In bracket， the word job。



![](img/bfabde4e94ed7de774c655f4227bdddd_19.png)

Just like you define， for example， between double quotes。



![](img/bfabde4e94ed7de774c655f4227bdddd_21.png)

Noode。And execute here， then you will eliminate the other one， which is Prometheus。

 so this is a type of selector。

![](img/bfabde4e94ed7de774c655f4227bdddd_23.png)

Calling it selector or selector， which will return all the time series with R with R。



![](img/bfabde4e94ed7de774c655f4227bdddd_25.png)

Metric that we chose， it's a label， a label called a job with the name node。



![](img/bfabde4e94ed7de774c655f4227bdddd_27.png)

This selector is specific， so you can use it in a different way。



![](img/bfabde4e94ed7de774c655f4227bdddd_29.png)

And we can also use the vector， which basically means a list that we can return。



![](img/bfabde4e94ed7de774c655f4227bdddd_31.png)

So we also have， in addition to the vector， we also have our matches， which we basically work with。

 four matches here， this here is our equal sign。

![](img/bfabde4e94ed7de774c655f4227bdddd_33.png)

![](img/bfabde4e94ed7de774c655f4227bdddd_34.png)

![](img/bfabde4e94ed7de774c655f4227bdddd_35.png)

So the name itself says it， it corresponds to in equality。

 so it has to be exactly the word that is here， for example， Prometheus。



![](img/bfabde4e94ed7de774c655f4227bdddd_37.png)

![](img/bfabde4e94ed7de774c655f4227bdddd_38.png)

Prometheus is note， with the word with the equal symbol， but we can make it different。



![](img/bfabde4e94ed7de774c655f4227bdddd_40.png)

We can use， for example， the exclamation mark with equal value。



![](img/bfabde4e94ed7de774c655f4227bdddd_42.png)

So we can use that too， an exclamation point， an equal sign。

 so this here is a correspondent to negative equality， so if you want Prometheus。

 it will come as another node。Just like if you type node， it goes， it goes。



![](img/bfabde4e94ed7de774c655f4227bdddd_44.png)

It will return all values that do not have the word node， which is left over or Prometheus nodes。



![](img/bfabde4e94ed7de774c655f4227bdddd_46.png)

![](img/bfabde4e94ed7de774c655f4227bdddd_47.png)

We also have another type， which is the point that is the equal and the uncle。



![](img/bfabde4e94ed7de774c655f4227bdddd_49.png)

What is this here？It matches a regular expression， so if you want to use， for example。

N here put a dot and an asterisk。

![](img/bfabde4e94ed7de774c655f4227bdddd_51.png)

In other words， everything that starts with the letter N， it will return to us， for example。

 note or with the letter P。

![](img/bfabde4e94ed7de774c655f4227bdddd_53.png)

![](img/bfabde4e94ed7de774c655f4227bdddd_54.png)

Prometheus。So this is basically a regular expression。

 so then you have to work more with regular expressions。



![](img/bfabde4e94ed7de774c655f4227bdddd_56.png)

Then you can do it。

![](img/bfabde4e94ed7de774c655f4227bdddd_58.png)

So this is the input symbol， so to speak， for us to work with our rex。



![](img/bfabde4e94ed7de774c655f4227bdddd_60.png)

What a regular expression。So this is the function we use。

 and we also have no less important the negative one。



![](img/bfabde4e94ed7de774c655f4227bdddd_62.png)

![](img/bfabde4e94ed7de774c655f4227bdddd_63.png)

So， for example， we have here the exclamation mark。



![](img/bfabde4e94ed7de774c655f4227bdddd_65.png)

It's a Tilde sign。What's this one？We can then use the job。



![](img/bfabde4e94ed7de774c655f4227bdddd_67.png)

Exclamation point is ailde and will return the other。



![](img/bfabde4e94ed7de774c655f4227bdddd_69.png)

Or Prometheus。So it's a regular， negative expression。

 so you can have several types of correspondence， look for Oneode， it could be Prometheus too。

You can also work this way too。So guys， that's it， so these are the basic searches that we can use here in our searches。



![](img/bfabde4e94ed7de774c655f4227bdddd_71.png)

So working with our selector， and with our matches here too。



![](img/bfabde4e94ed7de774c655f4227bdddd_73.png)

In our search for our metrics。So guys， that's it， I hope you enjoyed it。

 if you have any questions or concerns， you can ask them on our course forum。



![](img/bfabde4e94ed7de774c655f4227bdddd_75.png)

![](img/bfabde4e94ed7de774c655f4227bdddd_76.png)

Remembering that all these metrics that we used here， you can access in our file。



![](img/bfabde4e94ed7de774c655f4227bdddd_78.png)

![](img/bfabde4e94ed7de774c655f4227bdddd_79.png)

Complimentary for you to use。So that's it and see you later， folks。



![](img/bfabde4e94ed7de774c655f4227bdddd_81.png)