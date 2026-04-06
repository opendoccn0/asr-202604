# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p161-P161-处理Docker日志--BV1QMAgzBE2F_p161-

Hello to all students。Well， in the room we will deal with the blogs and the log files and records in our Docker。

 so。Basically， all the records that we have in a container can be worked with this type of log。

Anyway， if you want to view or even redirect and send it to some other type of。

Application or program， we can do this。So we can access the logs of a container。

We use our Docker container logs command， so， for example， let's use our trivialvi logs trivia here。

It will show all the logs from that machine that we have in our Docker。

Basically we created it in the previous classes， we configured the logs here so that。

It will emit random messages every5 seconds， so these will basically be our messages。Configuration。

 so all the logs and everything that was produced。So everything that is produced by our logs。

 we can visualize it here。If you want to use， for example。

 or view only the last five items that our processed。If execution has， you can filter it。

 use the Docker container's logs command or the less option。



![](img/8251713821df2e668f79fe3f0ea6d5a5_1.png)

T is the number5。

![](img/8251713821df2e668f79fe3f0ea6d5a5_3.png)

We can view the last five records or the last seven records。



![](img/8251713821df2e668f79fe3f0ea6d5a5_5.png)

Anyway， you can define the numbering here if you want。

If you want to follow a log as it is produced by a container， you can also view。

Also with the F option 2。It is also another very interesting option， minus F and width。

Minus F only So， Docker container logs by minus5 follow trivia。



![](img/8251713821df2e668f79fe3f0ea6d5a5_7.png)

With this we can view the last five logs and then the log。It is produced by container process okay。

 it's also another option to be able to configure， but also if we want。For example。

 running a container using a parameter so we can view our driver。

If you happen to use a specific registry driver， you can use it and set it globally。Through this。

 we were able to have a container by container basis。



![](img/8251713821df2e668f79fe3f0ea6d5a5_9.png)

For example， let's create our dock here， our Docker。

Let's create a parameter here with Lo with LogDriver to be able to configure a log to none。

So let's set a driver to none here。Since we don't have a way locally。

 it will download and run and echoHello command。

![](img/8251713821df2e668f79fe3f0ea6d5a5_11.png)

AndN write， what would be the values 1，2 and 3， and with that obtain the logs from our previous container？

So if we run the Docker log Test command， we have an option here that we don't have， because。



![](img/8251713821df2e668f79fe3f0ea6d5a5_13.png)

When our driver nu is set to none， it does not produce any log output。In other words。

 our logs are not working。So if you want to clean it， just run our Docker containererm Test command。

And that's it， it's all been removed， so guys， this is a way for us to remove。

Or at least view our Docker logs and view all our messages from that one。Application Okay。

 so I hope you enjoyed it and let's move on to our next class in our Linux course。



![](img/8251713821df2e668f79fe3f0ea6d5a5_15.png)