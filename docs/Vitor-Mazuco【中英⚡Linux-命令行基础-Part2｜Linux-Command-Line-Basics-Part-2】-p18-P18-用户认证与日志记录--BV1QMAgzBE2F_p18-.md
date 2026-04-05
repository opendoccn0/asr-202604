# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p18-P18-用户认证与日志记录--BV1QMAgzBE2F_p18-

Hello， everybody。Well， in our class today we are going to talk about authentication in user logs。

 which is also a topic very important， for all types of Linux administrators。

 because it is there that there are several or diverse ways。

 for you to track all attempted login logs。Successful or failed actions made by any type of user on Linux。

So this is a very important type of audit for you to know if any type of user tried。

Enter the login if you made a mistake with the password， the date and time。

 the number of times that type。User tried to log in and enter that Linux system。So。

 the most basic way for you to see or authenticate this and you see it in the log， right。

 which is a directory？Of logs where all or the vast majority of Linux system logs are stored。



![](img/fa4e99918495f1c811bb957cf6c323c3_1.png)

So you can see here in CDVar log all of them。Here we have all the logs and all the authentication records。

 not just the authentication itself， but all。The types of programs that Linux has。Okay。

 it could be Apache， for example， if you're running Apache。

Since we installed PHP admin in the previous classes， then。We also have logs of that as well。

 the logs also update。The logs also show some kind of failure in the DPKG logs。The Ss log。

 the systems own log in short。So if you have other types of systems inside your Linux。

 it will also show you。Here the defaultult directory， its location in the log。So， if we are。

 for example， curious or want to see the incorrect login attempts。For a specific user type。

 such as Ro Use。We can do this using the Left B command。Space the username， for example。

 left Brootspace。Then you can see how many attempts you had。

 including the date and time for that type of route user。For example。

 here we have a route user terminal that was successful on the date of the day here， the 12th of。

September， oh， and at this time here。

![](img/fa4e99918495f1c811bb957cf6c323c3_3.png)

If we can create other types of attempts here， including errors as well。

Root user and you enter the wrong password， then you log in again。



![](img/fa4e99918495f1c811bb957cf6c323c3_5.png)

Here you can see that it will show you the exact date and time。Look here， Ruth at TT and I。

 which would be the first terminal on your Linux。The date， the day of the week Friday。

 which is exactly today， October 20 at 743 pm。So look here， he shows you the blog here。

Where was it logged in？The date and time of any type of user。

You can get the root user user remember the user USA that we created。

 so you can also see how it was logged too if you want to see the terminal log and all the logs。

 right？Terminal this from your own Linux， from the kernel from Linux。

So you can see here and run the command DMSG or DM SeG。It's a widely used command。

 it will show you all the Linux kernel logs， Okay guys， that's it， a kernel level。

 a level between hardware and software。For example。USB logs， system logs， SSH logs， raid logs。

 and short files on disk drives。Floppy， pen drives， etc。

 so all of this is recorded in this type of log， which would be the kernel of your system itself。

So as you can see， there is a lot of information， right， there is a ton of information。

So if you want to filter the type of information you prefer， then you can use the pipe。

Grepp in the name you want to search for the name you want to see in the logs， for example， USB。

So here are all the logs recorded by your system。In your Linux kernel。

 you can filter your system in a very interesting way。Then。

 if you want to see other types of configurations， in short， a more specific configuration， U。

 you can always filter using the GrP pipe in its name。

We also have other types of configurations here as well if you want to see， for example。

 the last 10 logs are the  ten0 newest logs of some type of。Specific log file。Whichever one it is。

 for example， let's see the log that would be the authentication logs on your Linux。

So you use the tail command， which would be loosely translated asT in Portuguese， that isT。

Final part10 That is the newest 10 lines is the directory or your file that you want to use。

So log in。Press Enter， then it will show you the last 10 logs of your system。



![](img/fa4e99918495f1c811bb957cf6c323c3_7.png)

You can even see a log of a failed login。I remember we tried to log in as the root user here so we could test it here on purpose。

Obviously， so he's registered here。The log of this unsuccessful attempt on your Linux。Not only that。

 but also everything about authentication， both in the SSH login system is gone。Successful or not。

So you can see all of this in your system logs。If we also want to see the most recent login attempts for user accounts。

Whichever one you are， you can use the command called Last simple command， but you can see。

Everything in a much more concise way， all users if a reboot was given， what type of user。

 the type of kernel that user even used or not？So this is very interesting and the WT file tool is also always shown。

M in a well formatted form， so you can see it here too， finally。

 this type of file and directory is always reported in the RTC log。Okay。

 so if you can also see the time as well， right， it was connected， so you can。



![](img/fa4e99918495f1c811bb957cf6c323c3_9.png)

See the time of that respective connection。So you can see then the crash happened。

If you got Down syndrome。So you can see this type of log in a very interesting way。

So this is also important for you to check as well， in case you want to see it too Guy。

 the last time any type of user logged into the system， you can use the command。

LogLog is also a very interesting command that will get all the users of your shadow system。

And it will show you the last login of each user type。For example。

 here user Rinaldo never logged in userMZ2 logged in once on this date and Time user。

Root which user did I use the most， obviously？😡，It shows you whether it is connected or not。

 including the IP address， date and time。And out goeses several other types of information from your system。

 including all the users you created。Here you are also duly informed。Well folks。

 that's it Linux has several different file types for you to record different types of details on your system。

 using the commands shown in this lesson， you can see all the records and all the details of。

According to what you need。So guys， that's it， let's go to the next class。



![](img/fa4e99918495f1c811bb957cf6c323c3_11.png)