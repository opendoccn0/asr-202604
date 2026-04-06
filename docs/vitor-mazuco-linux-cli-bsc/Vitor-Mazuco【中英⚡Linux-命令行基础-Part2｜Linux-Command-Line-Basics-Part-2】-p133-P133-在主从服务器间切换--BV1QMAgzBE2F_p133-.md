# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p133-P133-在主从服务器间切换--BV1QMAgzBE2F_p133-

Hello to all students。

![](img/a29b972b76d7ccefe0c20b5991f2923a_1.png)

Well， in our class today， we will show you how you can switch servers between primary。



![](img/a29b972b76d7ccefe0c20b5991f2923a_3.png)

And secondary or vice versa it's very simple， very easy for you to do， however。

 in order for you to take this class you need to have already done the previous class on creating data replication in your MongoDB。

 because it will not be shown everything again so it doesn't become too repetitive， so guys。

 assuming here that you already have your primary and secondary servers here all done。



![](img/a29b972b76d7ccefe0c20b5991f2923a_5.png)

![](img/a29b972b76d7ccefe0c20b5991f2923a_6.png)

![](img/a29b972b76d7ccefe0c20b5991f2923a_7.png)

Now that everything is ready， what do we need to do？We need to see the primary here。



![](img/a29b972b76d7ccefe0c20b5991f2923a_9.png)

Our primary server is fine 1Dbug and the secondary server 1DB2 Let's switch roles between them。



![](img/a29b972b76d7ccefe0c20b5991f2923a_11.png)

![](img/a29b972b76d7ccefe0c20b5991f2923a_12.png)

Let's leave secondary as primary， primary as secondary， it's very simple。

 you just have to look here on the primary server and do a step down， step down。

 then it will stop being。

![](img/a29b972b76d7ccefe0c20b5991f2923a_14.png)

Primary then you give a master too for you to see if you and the fake master server， you can。

Give inclusive status。There you can see that even the name itself changes here。

What about the members you can see here in the MongoDB member Stat1？What he is secondary MongoDB2。

 which was previously secondary， is now primary and you see here in MongoDB2。



![](img/a29b972b76d7ccefe0c20b5991f2923a_16.png)

![](img/a29b972b76d7ccefe0c20b5991f2923a_17.png)

You can see update here。It is already a primary server。

 the member names will be the same as the other MongoDB， a secondary as the two primary MongoDB。

So guys， it's very simple， very easy for you to switch servers between primary servers here and secondaries of your MongoDB。

 remembering that you can't， you cannot change any MongoDB data type into secondary type。

 so when you change。Or things from the primary are automatically replicated to the secondary or vice versa。

 so this is a very simple， very practical way for you to be able to switch between a machine and another。

 if you need it。That's okay guys， so that's it Our tip today is a simple lesson。

 but all the codes are there for you to see and study。Then later at your house， anyway。So guys。

 that's it， let's move on to the next MongoDB class， Hus to all。

