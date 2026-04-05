# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p16-P16-使用LUKS加密磁盘--BV1QMAgzBE2F_p16-

Hello all students， How are you guys Well guys， in our class today。

 I'm going to talk about how you can encrypt discs on your Linux。A much safer way。As I say in disks。

 it can be HDs， external HDs， penDris， CDs， anyway， any type。Of device found in Linux。So guys。

 this is a very important way if you want to save， for example， a partition。

 you have a partition on your Linux that has some types of private data on it， banks。

Of data that is important， that is encrypted， passwords， confidential files， details。Of contract。

 anyway。So you need to store it in a very safe way on that type of disk or on that type of partition。

So if it is stolen， in this case， for example， that HD is stolen， that pen drive。As caught。

 it will be very difficult to break that type of encryption， because we are using it here。

A type of system called Linux Unified Key setup on disk format called Looks。Okay guys。

 use this acronym for looks so we can know how we can do it。So guys。

 this is a technique for you to make your Linux more secure and thus enable us。

Use very strong encryption on partitions on any type of Linux partition in a very secure way。

All right guys， so let's work here on how you can use it on an external HD， on a type of penDri。

In short， any type of removable media are hard drives on your Linux。

How are we working with a virtual box？Okay， so let's create another record。

Let's create a virtual disk in our virtual box so we can work， that's fine， but if you want。

 as I said， it's a type of external HD PenDrive。Make yourself comfortable there so you can work and create a fully encrypted disk。

So what are we going to have to do， we will have to disconnect our machine here from our virtual box。

It could be him， right？In a type of Stose Linux， Debian a Linux mint in short。

 any type of partition you want。To work， then you will open your virtual box here。

So you're going to open it and we're going to do some configurations。

Let's create a virtual disk Okay， it's a virtual disk just like our system is installed。

 it will also be attached。Automatically to be virtualual B OK。

 so let's see here the configurations and settings of your Linux。Okay。

 I'm working with a Ubuuntu server， okay， but it's valid for Sos， it's valid for Red Hat anyway。

 so you come here under storage and control the Seta Seta controller。Here we have our disc。

 our Uuntu that we installed。Let's see here， in the tab here at a hard drive。

Then it will ask you to create a new disk， want to create a new record so that we can attach our Uuntu to it。

 it will be of the VHD virtual hard disk type。Next size will be fixed。

So we can determine a fixed size is the name。Here we will put it as a test so we can test it。

On an extra disc the size。Guys， let's leave it for a gig。Here it is 20， okay， I think a gig is 20。

A gigon is 200 megabytes。So here we have the test。It will be our external HD， let's say。

 but it will be an attached HD。On our main Linux HD。And guys。

 this test here has to be hot plugged so that it can be assembled so that it can， let's say。

So already fixed in the main system of Ar Uuntu。So can you give me an okay？Let's start here。

Our machine here is just waiting for it to turn on and we'll play here。

The command is our terminal here， so we can see it here in SSH mode。

So we've already run our Linux here。Let me enter here via SSH and do a DFH or FDco， right？

Look at him here， Our partition here， I think it was about1 gigabyte in 200， approximately。

Look at him here， so our new partition will be SDB。

So this is the partition we are going to work on in today's class。Remembering that you can create。

 as I said earlier， whatever type of partition you want， you can simply partition。

Your existing HD create another partition。The only thing you can't do is work on your Linux partition while you're using it。

Because it's a matter of logic， you can't mess with something you're using。

So if you want to mess with our own Linux， then you need to use another type of system。

To be able to make the settings on it。All right， so let's continue。

Here we will install the necessary packages on our Uuntu。

Here we will install the cryrypto setup program。Okay， it's a program for Uuntu。For Ubutu Debian。

 anyway， that's it to install if you want to use 101 Red hatt。

 just run the command yum install setup looks。It's on our slide。The modifications OK。

 so if you're running at once， that's the command okay。Or if you are using fedora。

 you can use the DNF install command。Okay， it will run too。Now guys。

 be careful with the changes to the commands from now on， because if you come。

Modify any type of partition that has any type of information， it will be completely erased。So guys。

 be careful when you take this class and these tests。Do not use machines in production。

 do not use your own computer。If you end up using Linux as well， be very careful。

We are working on a test test。It is in a testing environment with virtual machines。

 with everything virtualized to avoid any type of damage。So guys。

 be careful when you do these types of commands below， okay now， since。

We are going to work with our DevSDB， we are going to work with this partition here。

Let's now do the encryption command for this partition， so let's use the setup script。

So let's run this command here， then it will ask you to write all these。Filees definitively。

 then you will press yes， then you will enter your secret phrase。

An easy phrase that you come to remember， there is no way to get it back。If you forget， that's okay。

 so here's another important tip I'm going to put as the test name。Just so we can do it here。

A test of this encryption。Now let's run the command so we can create a mapping。

 so let's use the open command so we can do the mapping so we can put a name。

When we work with mapping and you use a name analogous to it so we can work。

So Dev SDB backup 2 so backup 2 will be our name of our mapping。Then he will ask for the passph。

There， ready， our mapping was created， you can even see whether this mapping is working or not。

With this command here， LSL should map Mapper backup too。

Remembering that all these commands are on our slide。

Then you can press enterter here and see if it was actually created。

Here dev Mapper backupup to our system is properly mapped。

Now we can work only with this partition here。This backup partition too is analogous。

It's the same thing as working with the SDV command。So these are analogous things for us to work on。

Now， if you want to see the status of that part， that partition or that mapping。

You can use the Sta script setup V Staus backup command 2 to see if it is or how。She is。

 here backup two is active。His type is one。The encryption type is a 256 bit A&S type。

Our key size is a cold and strong culture。It's not the device type。

It is the SDB that has the vectors and their mode is mode， reading and writing。

If you want to dump the headers of this partition， you can use the D command。You're dude。

In your partition， so here is the Luxe dumped Dev setup。

SDB OK it will give you some information about the complete header here。

The information here are the keys here。The size of the bits， yours， the ID。

 which is your unique identification， in short。So we have some cool information here。Now， guys。

 in order for us to continue on our path， we basically need to reset。

All the data that is on that HD or on that HD， on that PenDrive， etc。

So we need to write in zeroes that we。We， we say so that we can continue with our system。All right。

 so we can use this， we're going to use the DD command， which is a copy cloning command。

So DD if0 is our mapping of our external HD backup 2。

But this type of command will not show you the status and obviously depending on your size。

Of your positioning， it may take a long time。This type of process I have here another type of command using the PV command of our Linux that。

He will be able to show this type of process in more detail。Okay。

 so it will be the PV and then you can run the Dev Ze command and then the DD command and the backup end。

Destination， the target partition VS 128 mebytes which is to be able to be faster。

 then depending on your partition type or its size。

So you can press enterter if you get an error here。Since PV is not installed。

 the command app install PV or YM Insall PV is。Once that's done， we can run it again here。

Our command so we can write in zeros。Then it will show you your status here。

How long will it take and how much has already been done？Look here， he has about 200。

 so it's almost over here， look。So here it is。So it has already been written here calmly。

 so 1 gigabte and 200 has already been copied successfully OK， if this error appears here， it's OK。

 because we're working with headers， a little bigger。

 but it has already been completely written to zero in our partitioning。Now， guys。

 the next step is to create a file system that our Linux can read。It would be the format X423， fat。

 FAT32， in short， the type of format you want to read。I will work with the T4。

 which I think is the best。MKFS， T4 and its partitioning is Devb Mapper Backup 2。

Then he will create it here。And it will format it so that Linux can work with this type of partitioning。

Now we are going to mount it as we can mount it。We are going to use MQ or MKDIR backup 2。

 and ours here。With the same name， we can create a directory， and let's give it a amount。

Mount Devev Mapper backup。2 in the directory that we created here back 2 OK。

 it can have the same name， so you can see you can type 1 DFH in capital letters and here is Bar a Ma or 2 backup 2。

Here is the new partition。It is mounted in the backup2 directory。So this is our setup here。

 you can even use an LSL inside the backup2 directory。Let me come in here， LSL here look。

So here it is， R R， our partition。It is now ready for your use。

Then you can start using it now your partition is backed up two times okay。

 actually and the SDB partition okay。So if you want to play any kind of thing inside this directory。

 it will be equivalent too。SDB partition because it is mounted。

In case you want to unmountute your partition， then you can use Mount backup to command。Okay。

 then you will unmute your mount partition， which you will then unmountute。Let's give a DF here。

You can see what's missing here， so it is no longer mounted on your Linux。Okay。

 that partition is not mounted but in Linux。Then you can use the Sc setup looks close command to close the encryption here。

 OK。Never forget to always close your encryption there， in case you want to set it up again。

Then you can use the setup looks open close open script。

Then you can come here and set up the PSDB in the name of your partition。

She will form the secret phrase test for you。That was the phrase I created，" all set。

 it's now properly assembled， now let's Mount Mapper。Upper back duo。And in case you want to see。

 remember DF minus H。You won't be able to mount it without entering the top password and without setting it open。

Okay guys， it's already assembled， we see that she is one， her entire partition is encrypted。

Then to finish， you can mount it here so you can see everything is there。

It is properly mounted on your Linux。Now guys， here's another tip if you want to work with partitions in looks and if you。

If you want to change your password， you can use the setup Looks D so we can dump it in。

Even the PSDB partition。Then you do a setup Look at key if you want to change your password。

 its setup looks okay。It will ask for the existing password。

 so it is important that you do not forget your password。Test。

She will tell you to enter a new password， I'm going to put my name Vor。Vior。Vior。

 if you put it right。Quiet Now， in case you want to remove or delete the old password。

 you can use the script setup Look command。Remove， okay， everything is fine。

Then he will tell you that your password that you registered and that's it。

 your password has been removed now。This is without a password， what is it。

 obviously it's not something I recommend to you。Now let's go if you want to mount or work with partitions。

 use LVM。The new partition， then you can use the command。Let's give it a amount here。

Let's take it apart here。And let's run the FS command。We can mount it or work with LVM type files。

Then you can use Mount。So you can work with our file。Oops， I wrote it wrong here Back up to all done。

 How are you guys， give it a capital 1FH and it's ready for you to work。Okay， so if you want to work。

 then you can normally if your HD is stolen or your penDri is stolen， the person who gets it。

Open you won't be able to open it， you won't be able to read any type of content from it。

 because all the content， its internal part is properly encrypted。



![](img/afb2799b272af731454fd8e6b91d68bd_1.png)

![](img/afb2799b272af731454fd8e6b91d68bd_2.png)

All right， guys。