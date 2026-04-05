# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p108-P108-使用函数--BV1bjAgzAEAg_p108-

Hello all students Guys， in this class where we are going to work with functions。

 we are going to start with our protocol， which is our language here in our Prometheus。

 a bunch of functions， dozens of functions， dozens and dozens。

 of functions that offers a wide variety of uses， such as in mathematics， even functions。



![](img/6a8e22959cb7580575dad05da66209ca_1.png)

![](img/6a8e22959cb7580575dad05da66209ca_2.png)

![](img/6a8e22959cb7580575dad05da66209ca_3.png)

![](img/6a8e22959cb7580575dad05da66209ca_4.png)

![](img/6a8e22959cb7580575dad05da66209ca_5.png)

Specific to dealing with computer metrics and histogram as well。



![](img/6a8e22959cb7580575dad05da66209ca_7.png)

So we have some。

![](img/6a8e22959cb7580575dad05da66209ca_9.png)

Some functions which return scalar values。Like the time function。If you run it here。

 we have the P function。And the scalar function that we have already studied。

These three are scalar values； the rest does not return。



![](img/6a8e22959cb7580575dad05da66209ca_11.png)

They return values， instant vectors。And the functions usually work on samples of a single time series at a time or on the samples。

 of an instantaneous vector， so a function that we are going to start using the vector function。

 which is the vector， is this one here。

![](img/6a8e22959cb7580575dad05da66209ca_13.png)

![](img/6a8e22959cb7580575dad05da66209ca_14.png)

![](img/6a8e22959cb7580575dad05da66209ca_15.png)

So the vector function or vector， it takes a scalar value and converts it into an instantaneous vector width。



![](img/6a8e22959cb7580575dad05da66209ca_17.png)

![](img/6a8e22959cb7580575dad05da66209ca_18.png)

A sample without the label， without our tag and the value provided。For example。

 let's use the word vector in quotation marks。

![](img/6a8e22959cb7580575dad05da66209ca_20.png)

From here， from here a square bracket and it will return a value equal to1 that is great for us to be able to use a guarantee that our expression always returns a result。

 but it cannot。

![](img/6a8e22959cb7580575dad05da66209ca_22.png)

![](img/6a8e22959cb7580575dad05da66209ca_23.png)

Depend on the existence of any specific time series。



![](img/6a8e22959cb7580575dad05da66209ca_25.png)

So here's the tip for the Scalar function， we've already talked about it。

 we've already studied something about it， and we take an instantaneous vector as the only sample。



![](img/6a8e22959cb7580575dad05da66209ca_27.png)

![](img/6a8e22959cb7580575dad05da66209ca_28.png)

And converts it to a scalar， the value that the sample had here is input。



![](img/6a8e22959cb7580575dad05da66209ca_30.png)

So if it doesn't have any kind of value， if it doesn't return any kind of value， it will represent。



![](img/6a8e22959cb7580575dad05da66209ca_32.png)

![](img/6a8e22959cb7580575dad05da66209ca_33.png)

The value equal to this one on A。I write to you here that it is not numeric， it is this one。



![](img/6a8e22959cb7580575dad05da66209ca_35.png)

That is an undefined numerical value or unrepresentable company。



![](img/6a8e22959cb7580575dad05da66209ca_37.png)

It cannot be represented here。

![](img/6a8e22959cb7580575dad05da66209ca_39.png)

So this is also useful for working with Scalar constants as well。



![](img/6a8e22959cb7580575dad05da66209ca_41.png)

That's also cool too， for example， if you want to use the natural logarithm of 10 with a scalar。

 then you can do what you can use the Scalar command。



![](img/6a8e22959cb7580575dad05da66209ca_43.png)

![](img/6a8e22959cb7580575dad05da66209ca_44.png)

Use lane here， the vector equal to 10。

![](img/6a8e22959cb7580575dad05da66209ca_46.png)

For example。Here is our value 12。3 and so on。

![](img/6a8e22959cb7580575dad05da66209ca_48.png)

So this is a very interesting value。

![](img/6a8e22959cb7580575dad05da66209ca_50.png)

For example， if you want to， if you want to see which servers have been started or have been turned on。



![](img/6a8e22959cb7580575dad05da66209ca_52.png)

In the current year， so you can use that too， for example， the value of year。



![](img/6a8e22959cb7580575dad05da66209ca_54.png)

We can use the command process start time seconds。Equal value， equal and scalar to go。Of year。



![](img/6a8e22959cb7580575dad05da66209ca_56.png)

And press Enter to execute 2023 using Scalar is much easier than using the function or a lefty group。

 which is this。

![](img/6a8e22959cb7580575dad05da66209ca_58.png)

![](img/6a8e22959cb7580575dad05da66209ca_59.png)

Function here the value is the same， the result is exactly the same。



![](img/6a8e22959cb7580575dad05da66209ca_61.png)

So this makes it much easier， but the use of scalar function should be limited。



![](img/6a8e22959cb7580575dad05da66209ca_63.png)

O， people， because its use loses all its labels and with them its ability to make correspondence。



![](img/6a8e22959cb7580575dad05da66209ca_65.png)

![](img/6a8e22959cb7580575dad05da66209ca_66.png)

Of vectors， so be careful with this limitation， so， for example。

 if you want to use the sum and rootot function， for example， with our total zip code。



![](img/6a8e22959cb7580575dad05da66209ca_68.png)

![](img/6a8e22959cb7580575dad05da66209ca_69.png)

We have to divide the value using the Scalar count value； for example。

 let's take this in advance for you。

![](img/6a8e22959cb7580575dad05da66209ca_71.png)

![](img/6a8e22959cb7580575dad05da66209ca_72.png)

Here we will use the sum command。Let's use the nodede CPU second To metric。

 let's delete all the cores that are idle。

![](img/6a8e22959cb7580575dad05da66209ca_74.png)

![](img/6a8e22959cb7580575dad05da66209ca_75.png)

The right thing to do is to divide the value， Scalar， scalar。



![](img/6a8e22959cb7580575dad05da66209ca_77.png)

Then I use the count function。

![](img/6a8e22959cb7580575dad05da66209ca_79.png)

Notode CPU CPU second。Total catch of the last five minutes。And put ours here。Against。Here。😡。

We have this value here 0。10。

![](img/6a8e22959cb7580575dad05da66209ca_81.png)

In other words， this result here gave the proportion of time that a machine's CPU is not idle。



![](img/6a8e22959cb7580575dad05da66209ca_83.png)

There is also a graph here， in case you want to view all the records here。Okay。

 but you can do that too。You can use the SA without command， without the CPU and mod labels。



![](img/6a8e22959cb7580575dad05da66209ca_85.png)

![](img/6a8e22959cb7580575dad05da66209ca_86.png)

And use the count here。

![](img/6a8e22959cb7580575dad05da66209ca_88.png)

Value is almost similar， but I find it easier to use the scalar value。



![](img/6a8e22959cb7580575dad05da66209ca_90.png)

![](img/6a8e22959cb7580575dad05da66209ca_91.png)

I think it's simpler， but it is used here that you can work with one or the other。



![](img/6a8e22959cb7580575dad05da66209ca_93.png)

That is， we calculate here the proportion of non idle CPU， which is all of them except our idle。



![](img/6a8e22959cb7580575dad05da66209ca_95.png)

![](img/6a8e22959cb7580575dad05da66209ca_96.png)

For all our machines at once， as we only have one， so it will only appear if there is more than one。

 so it will appear more here。 All right， so guys， that's it。



![](img/6a8e22959cb7580575dad05da66209ca_98.png)

![](img/6a8e22959cb7580575dad05da66209ca_99.png)

Functions， as I said， we have。We have dozens of functions， we won't be able to work with all of them。

 we will only work with a few functions， mainly the main ones。



![](img/6a8e22959cb7580575dad05da66209ca_101.png)

![](img/6a8e22959cb7580575dad05da66209ca_102.png)

The ones we use the most so we can study them。

![](img/6a8e22959cb7580575dad05da66209ca_104.png)

And since we can use it here in our Prometheus， that's fine。 So guys， that's it， I hope you liked it。



![](img/6a8e22959cb7580575dad05da66209ca_106.png)

We will continue here in the next classes and see you later。



![](img/6a8e22959cb7580575dad05da66209ca_108.png)