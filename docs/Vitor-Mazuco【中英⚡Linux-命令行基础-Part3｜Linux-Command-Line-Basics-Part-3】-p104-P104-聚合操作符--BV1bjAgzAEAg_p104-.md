# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p104-P104-聚合操作符--BV1bjAgzAEAg_p104-

Hello， everybody。Today， what are we going to see， start of aggregation operations？

Let's start with our bi operator that we use。

![](img/38c83f66da23e9039b636a948b3a7abe_1.png)

We have already used without in previous classes which specifies the labels to be removed。



![](img/38c83f66da23e9039b636a948b3a7abe_3.png)

But today we're going to use the word by which specifies the labels to keep。



![](img/38c83f66da23e9039b636a948b3a7abe_5.png)

So， some care is needed when working with this type of word。



![](img/38c83f66da23e9039b636a948b3a7abe_7.png)

Let's put it this way by to ensure that you don't remove tags that you would like to propagate right into your alerts。



![](img/38c83f66da23e9039b636a948b3a7abe_9.png)

![](img/38c83f66da23e9039b636a948b3a7abe_10.png)

As in your dashboards， like a graph， for example， OK， and you can't use it。



![](img/38c83f66da23e9039b636a948b3a7abe_12.png)

Okay， you can't use the Bu and without operators in the same query。



![](img/38c83f66da23e9039b636a948b3a7abe_14.png)

So let's use the Sandby sum operation there so that your instance is， for example， job instance。



![](img/38c83f66da23e9039b636a948b3a7abe_16.png)

Deeve， for example。And let's choose our metric here。



![](img/38c83f66da23e9039b636a948b3a7abe_18.png)

Let's choose node file System file System size bytes as our metric here。



![](img/38c83f66da23e9039b636a948b3a7abe_20.png)

![](img/38c83f66da23e9039b636a948b3a7abe_21.png)

So here are the can you do the sum of all R， of our labels， of all R？



![](img/38c83f66da23e9039b636a948b3a7abe_23.png)

Jobs from all our instances and from all our devices。We have a total value here。

 but there are also cases where you just want to remove any labels。



![](img/38c83f66da23e9039b636a948b3a7abe_25.png)

![](img/38c83f66da23e9039b636a948b3a7abe_26.png)

That you don't know， so for example you can use an info metric so you can add more labels along the way of time。

 so we can also use count count count by， then count in。



![](img/38c83f66da23e9039b636a948b3a7abe_28.png)

![](img/38c83f66da23e9039b636a948b3a7abe_29.png)

S specific Amente count by release。

![](img/38c83f66da23e9039b636a948b3a7abe_31.png)

Here we have our kernelel。

![](img/38c83f66da23e9039b636a948b3a7abe_33.png)

Notode underline。O name， info。

![](img/38c83f66da23e9039b636a948b3a7abe_35.png)

So we already have it here， as you can see， we already have our label here。

 and we have our information here。

![](img/38c83f66da23e9039b636a948b3a7abe_37.png)

![](img/38c83f66da23e9039b636a948b3a7abe_38.png)

Our our kernel is basically the kernel， the kind of system that we feel here in our version。



![](img/38c83f66da23e9039b636a948b3a7abe_40.png)

Nine and the type of system。

![](img/38c83f66da23e9039b636a948b3a7abe_42.png)

Okay， then it can also be for that too。That's fine too， you can call the air also with empty by。

 but you don't necessarily have to have anything。

![](img/38c83f66da23e9039b636a948b3a7abe_44.png)

So you can use， for example， the word sum by。You can leave it empty and put your metric here。



![](img/38c83f66da23e9039b636a948b3a7abe_46.png)

For example， the node file System file system。

![](img/38c83f66da23e9039b636a948b3a7abe_48.png)

Size bytes， for example。

![](img/38c83f66da23e9039b636a948b3a7abe_50.png)

You can also do this or leave it like this or by just leaves the sound， the result will be exactly。



![](img/38c83f66da23e9039b636a948b3a7abe_52.png)

The same。Both will be the same result and finally， let's talk about chaos， chaos。

 as we have already used in some classes， he is an accountant。

 then it counts the number of time series in a group。



![](img/38c83f66da23e9039b636a948b3a7abe_54.png)

![](img/38c83f66da23e9039b636a948b3a7abe_55.png)

And it comes back to us and gives us the result of the value for the entire group。



![](img/38c83f66da23e9039b636a948b3a7abe_57.png)

So for example， let's use the count command。Without。Count without device。

Here we will use our nodede underline metric。Let's look at the disc read by its total。



![](img/38c83f66da23e9039b636a948b3a7abe_59.png)

So here it will return the number of disk devices that a machine has。



![](img/38c83f66da23e9039b636a948b3a7abe_61.png)

In this case， our node is here， we have four。So， here is not the problem in using our ratio。

 R fee as an accountant。So it's also common for us to use this as well。

But you can also use count to count how many unique values a label has。



![](img/38c83f66da23e9039b636a948b3a7abe_63.png)

Then it would be account within account。So， for example， let me delete here。

 let's use count without CPU， let's remove this metric。



![](img/38c83f66da23e9039b636a948b3a7abe_65.png)

CPU and let's count。Here we go again， one more count without and we will remove the template。

 which is another label， so to speak。

![](img/38c83f66da23e9039b636a948b3a7abe_67.png)

Inside our node， seconds， CPUline seconds total。

![](img/38c83f66da23e9039b636a948b3a7abe_69.png)

That's it。Oh， there are three， so here we use two counts。An internal count， right？



![](img/38c83f66da23e9039b636a948b3a7abe_71.png)

Which removes the other tag mold OK and will return a time series per CPU， for instance， per。



![](img/38c83f66da23e9039b636a948b3a7abe_73.png)

Machine and our external count， let's say， which is this one here。

 it returns the number of CPUs that each。

![](img/38c83f66da23e9039b636a948b3a7abe_75.png)

![](img/38c83f66da23e9039b636a948b3a7abe_76.png)

Instance has so this is the logic we are using here， so we use two columns as well。

 you can also use count to propose a division using by。



![](img/38c83f66da23e9039b636a948b3a7abe_78.png)

![](img/38c83f66da23e9039b636a948b3a7abe_79.png)

So for example， it would be count。

![](img/38c83f66da23e9039b636a948b3a7abe_81.png)

Here in parentheses count count by。Close CPU here。Sure。

 and let's use node node underlyingline CPU second To。It is also our result， it will be the same。

 but it is a way for us to work， so we can use the bilabel in case you want to do account by。

 that's fine。

![](img/38c83f66da23e9039b636a948b3a7abe_83.png)

![](img/38c83f66da23e9039b636a948b3a7abe_84.png)

![](img/38c83f66da23e9039b636a948b3a7abe_85.png)

If you only want to have a single label， so to speak， that's fine。



![](img/38c83f66da23e9039b636a948b3a7abe_87.png)

So guys， that's it， So these are simple operators that we have。



![](img/38c83f66da23e9039b636a948b3a7abe_89.png)

We will have other classes about operators， we're going to divide some classes here。

 so it doesn't get too tiring， but that's it， so you enjoyed it and let's go to our next class。



![](img/38c83f66da23e9039b636a948b3a7abe_91.png)

![](img/38c83f66da23e9039b636a948b3a7abe_92.png)