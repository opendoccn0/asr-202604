# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p126-P126-在Git中保存更改--BV1bjAgzAEAg_p126-

Hello everybody Well， one more class for today， here we will talk about how we can store our changes in our terraform。

Via Gid is very important。We do this because imagine in a large organization， with several changes。

It is important to document everything。Furthermore。

 it is also important that you leave them in your repositories， in your kit， preferably。

 a Gilab or GitHub。Or some gi of your own。Okay， this is important because you can have it all。

As I said， the entire history of infrastructure changes， commit logs and who made them。

So who made the changes， who did what？And so we were able， for example。

 to use we can get other teams in the future with the turnover rate， anyway， or with a new team。

Or for some other departments to be able to see what has actually changed So Git here。

 let's get into this class， we've already had several Git classes。

 we won't go into details about this， we've already had several classes about this。

 but we're going to use it here too。

![](img/ee559d4dc5aebbf290d33cd20e61c7a3_1.png)

So the first thing is we're going to use our Git in it to create a hidden folder。Get in it。

Here we created our repository。It's a hidden repository， as I said here in the get in it office。

You can put it in your root directory or you can put it in the directory you are working in。Okay。

 I suggest putting it in your current directory。LS minus her。Let me get this again。A hidden folder。

Here is our terraform folder and best practices suggest this。So let's go then。

Let's create a readme here so we can create it here。What is a page？A home page。So this is our Readme。

 it would be a home page that GitHub practically requires。Or some other test kits？Theterraform。

 or whatever name you want， Terraform project Terraform。Whatever you want， okay。

 now let's give it a widget。Let's add the gadget。Our famous read me。And let's also add our main file。

And also the hidden Terraform block file。We will add these two files as well。

Let's also add an identification here。He also demands that you nowadays。

 identify if and then let's do a Git config here， the Gitconfig Global。User email。

There you can put your corporate email address。It usually has or an identification。

What department are you from， it doesn't necessarily have to be a valid email。

 it's just so you can identify yourself with your email。

It's just for them to demand it to get better All right， let's go back here to our setup。

Let's run an initial Gi， commitmit M initial。Commit is the first commit。So here are our insertions。

R3 files。So these are the three we want to work on if you have other files。

Throughout our classes we will work throughout our classes， throughout our configurations。

Additional ones， too。And let's also create a git。Ignore Let's add a file here for our ignorere kit。

Our archives。Let's ignore these three files here， what isterraform？The directory， the Earth。O state。

Okay， it's the backup， we'll talk about that later， the why。So let's add a Gi git here。Ignore。

We could do it here， get ignore， lets us ignore some here。These three。These two files。Our directory。

 Okay， so Giiggno was created here。We will send it to， obviously， right， let's relieve him too。

Get ignore。Important and let's go。Commit， commit mayosm。

Add the Git Ire file is adding our ignore file here。In short。

 that's it OK Gigit commitit minus M in quotes there。All good added successfully， so that's it。

 we've already been configured。Now you can store it in your Ruby or on your GitLb Git server。

 in short on your own server。Git okay， everything is set up， everything is fine。

 now let's throw our settings in there。I'll add my Gitthub here。

We've already done this with my profile， it's in a class， but I'm going to do a quick flashback here。



![](img/ee559d4dc5aebbf290d33cd20e61c7a3_3.png)

Here is our GitHub。You come here to settings to be able to configure SSH and GPG keys。

And let's add a new SSH key。It's the easiest way for us to create authentication。

 and we have to store it based on the key。

![](img/ee559d4dc5aebbf290d33cd20e61c7a3_5.png)

We will create here。Let's go then let's go to the SSH directory。

Give a Tilda there that our SSH directory。It's in our SSH file configuration。Let me see here。

 I don't think so。Our file doesn't have it if you don't have one， no problem。

 let's go to our home directory。😡，Let's create here。Let's SSH in。And let's put it here。

 our directory， let's save him right here， and press enter。Will it ask for a password， Okay。

 no need for a password， Leave it empty， Sure， the same has already been created。There it is。

 it creates our directory， we want to redirect。Root SSH。Now let's go then， now we can go now。

Now it's gone。So here is our public file。This is our ID。So let's car it and copy the key there；

 there is no point in reusing this key as it will be properly removed。In case you want to reuse。

It will obviously be removed。Then copy everything， it's a pretty big key， so far， oh， copypy。

 and a very big key and come here in your SSH and paste it here。



![](img/ee559d4dc5aebbf290d33cd20e61c7a3_7.png)

Put aterraform name here so you can identify it。It's like an authentication key。

And glue everything together， It's really big。I thought it was huge and adding it here is ready。

Sometimes it may ask for your password。Here is our little key to reading and writing。So with that。

 we were able to move our repositories on our GitHub。And besides that。

 we're going to create our repository。Let's create a new one here， a new repository。

Repository Let's call it terraform。Terraform。Oppa， quick。Another test description of terraform。

Terraforms work， terraform class。Everything is organized。

 public you cannot use a private and paid one。It is also possible to work。

 it's important because it could be a personal thing for the company。

So private is really a good option， in this case we are working privately， so our regime is ours。

Ignore these things， we'll sign later。Come here to create our repositories。

Then take the name via SSH via S， click here SSH it will give you the correct code so we can play。

There in our terminal。Then copy it correctly。

![](img/ee559d4dc5aebbf290d33cd20e61c7a3_9.png)

Obviously， your name here will be different。Let's go then。Now let's register。Then do a git remote。

Hey， so a Git remote here so we can copy it here， including now Git Reote Ad Origin。



![](img/ee559d4dc5aebbf290d33cd20e61c7a3_11.png)

![](img/ee559d4dc5aebbf290d33cd20e61c7a3_12.png)

Sure。Then you put your code here。Then get remote a Or。

Then you put your Git at GitHub Gitlab works very well， Gitlab should be pretty similar， I think。

But the Eterraform kit is ready。Now let's give our famous push， let's throw everything into Gigit P。

Oops， there we just have to go back to our terraform home CD Ro。And here we goterraform。

 I forgot that part。Let's do a Git remote again， coming back here and now， yes， a push。

 type Git push。Origin。Well， here it will ask for your password at Sunrise。

An authentication permission for our password。A key， so you're going to ask for a fishing here。

And it will only add the first access。Then he won't ask anymore。All done。Configured successfully。

 Okay， is it set up yet？Are you already creating that Gi in your root user？Deleelete。

Just a single gi on your username。Okay， that's important。

 there can be no way you can't make a mistake。So that's it； it has already been configured。

 let's see our part here。

![](img/ee559d4dc5aebbf290d33cd20e61c7a3_14.png)

Let's update here。All done。Our bypass  Terraform kit has now been successfully created and has all our activities。



![](img/ee559d4dc5aebbf290d33cd20e61c7a3_16.png)

Created successfully and if there is any type of change， it is also possible。

Whenever you see the changes， you can use GitPol。Of main origin。

So if you want to see the changes made， you can do this type of command。Okay。

 and in the next classes， right？It always does what GitTom Mid does our Git push regularly。

Such changes are good practices of use， because this way all your collaborators， members of your。

Team and perhaps superiors will also have access to what was configured， what was changed。

It is important that you declare what was done。So this is very important。

 also very useful for debug mode， to be able to find the type of error to leave everything recorded。

 so the way is not simply a tool to record the commit。But for everything。

 everything is recorded to show your team what you are doing， how you are doing it。Okay。

 so these are good practices， and nowadays it is practically mandatory in large companies。

 even medium or small companies， this is important， everything is organized， registered。

 if there is any kind of problem or who is responsible for who did what。

Responsibility is also important， so all of this is very important。

 that's why we created this little class here to use in our git， so guys， that's it。

 you liked it and let's move on to the next class。

![](img/ee559d4dc5aebbf290d33cd20e61c7a3_18.png)

And see you later。

![](img/ee559d4dc5aebbf290d33cd20e61c7a3_20.png)