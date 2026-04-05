# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p21 P21 01_离线色键 [BV1aiAfzCEk2_p21]

Alright， guys， we are really going to enter some scary territories right now by doing a live green keying inside Unreal engine 5。

 Now， unfortunately， there are some bugs， but I'm going to show it you guys anyways。

 because I hope that in the future Unre， will'll fix these issues。

 And by then you already know how things are done。 So we have our character。

 our scene right here and we want to do a green key or a live green key。

 I'm also going show you both things。 And the first thing that we have to do is load in our green screen shot and to do that。

 we are going to need a media object。 Go into your content browser right click。

 go over to media right here and choose media player。 It's like a little television。 Click on that。

 And it's going to ask you if it also needs to create the media texture。 And yes， we want that。

 We just do that。 Select that option。 Okay， give your media player a name， Let's call it green。😊。

Screen hit enter。 And at the same time， that media texture here has also been created。

 So what are these two files。 The media player is going to be your source video。

 whether that is an offline MP4 or that is a live stream coming in from the camera。

 And then it's going to take that image and put that onto a media texture And so you actually want to use that texture into your compositing later on。

 The media player itself is just the source media。 So let's start with that。

 double click on media player。 And from here we can load in the green screen。

 Now let's first start with an offline file。 And you can already see one right here。

 It automatically detecteded that I have an N4 in my project。

 that is nothing more than this right here。 Jordan green screen I I double click on it。

 You can see what that file actually is a simple MP4 And I already ahead and just imported that into Un engine。

 You can just put it into your assets folder or something。

 drag it into your content browser just like that。 and automatically it will recognize that。

 So we can just double click。

![](img/22391a9765c0bc1ef625762fbc9ea137_1.png)

![](img/22391a9765c0bc1ef625762fbc9ea137_2.png)

to enable that file。 There we go。 It sits now inside of that media player。

 And since this is a pretty short clip。 I'm going to make sure that it's set to loop。 Otherwise。

 it will just play once。 And as you can see now， it's just a blank screen。

 So hit loop double click on that file again to load again into the media player and now it should stay looping that file。

 Allright， great， we can now go ahead and save this。 And unfortunately。

 we always need to let the media player stay open。 we can't close this window or otherwise your texture won't be feed with the media player。

 So we're just going to minimize that window。 All right as you can see now here。

 the media texture also shows that video now， which is great。

 and we can use that texture to compositeitor into the scene。

 how do we composite into the scene that is done using the composure plugin。 So again。

 head over to the settings on top。 We've seen it before go over to plugins。😊。



![](img/22391a9765c0bc1ef625762fbc9ea137_4.png)

And from there， look for composure。W already enabled that because you need to restart the engine and we don't want to wait for that during this class。

 Once enabled and and real has been restarted， we can then go over to the window menu on top。

 go to virtual production where we also found life link。

 But this time we're going to choose composure compositing click on that which will open up its dedicated window。

 So composure is literally that we're going to compose multiple layers together to create something new。

 And in this case， it's going to be the background or the scenery itself together with the green screenshot。

 This almost literally works the same as after effects。

 you have your different layers and you're working in a composition。

 So let's create that composition in here right click choose create new comp。

 and we're not going to attach like a blueprint to it。

 we're going to keep it simple and just choose for an empty comp shot。 There we go。

 We have our comp And if we select that comp you can see here that a new window will be activated some sort of a camera window a preview。

 It's currently empty because we don't have anything sitting。😊。



![](img/22391a9765c0bc1ef625762fbc9ea137_6.png)

In that composition just yet。 So let's right click here on this comp and say at layer elements。

 click on it。 And the first thing that we want to add to it is the media plate。

 which is going to be the green screen video。 So click on that you can see it now if we expand the comp that the media plate sits in there。

 let's right click one more time on the comp say add layer elements and that is going to be a Cg layer。

 but basically what we're gonna do is make sure to use the background scenery as the Cg elements。

 So you can see it as the background and the foregrounds。 super easy。

 I'm going to make a folder for that because it's starting to get a little bit messy here select the media plate select the Cg element and the comp because it will be adding those three layers into your outlineer as well。

 and I'm going to click here on new folder。 and let's call that green key。😊。



![](img/22391a9765c0bc1ef625762fbc9ea137_8.png)

There we go， it says Grky。

![](img/22391a9765c0bc1ef625762fbc9ea137_10.png)

I mean， Greekky。Alright， let's start with the green screen itself。

 Select media plate and go into the detail panel。 And right here， you can find media source。

 And as you can see， it's asking for a texture。 So we can just go ahead and drag that texture here that we created previously into that property like so。

 And there we go， we now have our green screen clip inside of that media plate， which is great。 Now。

 how can we remove that green because， of course， that's something that we don't need。 Well。

 if we scroll a little bit down here within the detail panel of that media plate。

 we can find the chroma key option under the transform passes。 you can see these options here。

 make sure to expand transform passes。 And here it is Chroa key。

 That means you can also do other things like blue key or whatever。

 but it's usually gonna be a green key。 And right here， you can find the key colors。

 So click here on the plus to add a key color。 and's going to ask you， of course， what color。

 And if we actually click here on this button next to that color option。

 we get a new window which makes it easier for us to select the color。😊。



![](img/22391a9765c0bc1ef625762fbc9ea137_12.png)

So let's click here on the green with the color picker and it's gone as you can see now so we can close that window and there we go。

 I am keyed out。 Now if you need to fine tune the keying itself。

 we can scroll down again and under material parameters again you might want to expand that property you have more controls to change the keying itself。

 So if we increase that or decrease you can see here what that does to my face this way you can kind of like more fine tune the keying itself。

 I'm still kind of like left with this little green edge around myself and that we can remove with the prebl kernel size so increase that to get rid of that little line there we go looking good of course never expect a tool like this to do perfect green keys。

 there's a reason for that we use after effects or something like that to pull the perfect green key because those programs just have a lot more possibilities and it would also always suggest to do your green keying in a dedicated program and not in sight on real engine but of course if you want to do。



![](img/22391a9765c0bc1ef625762fbc9ea137_14.png)

![](img/22391a9765c0bc1ef625762fbc9ea137_15.png)

![](img/22391a9765c0bc1ef625762fbc9ea137_16.png)

Life streaming， then you do need to do that life green key， which。

 of course is never going to be as good as if you would do it offline。

 But I think that is pretty obvious。 Alright， we are set。 we are keyed out。

 Now let's have look at the Cg element， which should be the background。

 And you can see here it says missing camera So that means that we need to create one。

 Let's make a nice framing of our meta human right here because the idea is to stand next to it。

 And I'm gonna go over to this little menu on top and choose create camera here。

 Si actor Sini camera actor。 there we go。 We have a camera and might want to change like zoom a little bit more that camera set the focal length like 25 or something This is good。

 and let's also set the focus to the metahuman。 There we go。 And you know what。

 I'm actually gonna jump into my camera real quick。

 So let's go over to perspective and change that to the Sini camera actor。 And that way I can。😊。

Better align or change my framing， using the normal controls。

 Now you are going to see like a huge performance decrease。 But again。

 we are working in an early access program here。 maybe if you're watching this course in the future。

 it might be released these things might be fixed。 But we have a framing and my ID is to like stands next to the metahu so let me just eject from that camera view and I'm going to drag my camera as well into the green screen folder or green key folder to have everything organized。

 All So if we gonna select Cg elements， you will see that will take that camera automatically。

 Now if you have like multiple cameras in your scene， it might take the wrong one。

 so we can define which camera specifically as well。

 we can just do that by selecting the Cg element layer then going into the details panel。

 look for composure， and look for input then and you should find an option here that says camera source。

 it's currently set to inherit it， which is like the automatic thing or you can also say overwrite which allows you to target the camera actor I。

One in my outliner so far。 So I'm going to select that。

 like this is the second way of selecting your camera。 All right。

 I know the first thing that you might notice is that hey。

 my colors are way different than my actual scene looks right here and you're right that's again。

 one of those bugs of composure。 And unfortunately there's no fix for that。

 I do have like little like a tiny little fix for it。

 but it's not really a fix it's more like putting a patch on the wounds anyways。

 that bug has to do with lumen， which is something completely new inside Unre engine and mostly has to do with reflections。

 You're going to see less of these artifact when you're using composure and an outdoor scene and landscape indoor。

 you're going to see more of theses。 But again， all of this is so new。

 So I'm pretty sure that all of this will be fixed once unrealre Engine 5 is going to get released。

 All right so our inputs have been set for both the Cg element which is the background or the camera view and the media plate。

 which is the actual green screen clip。 So if we select the comp layer right now。😊。

Should be seeing these two together， right， Well， not really。

 And here' is where it gets a little bit complicated。

 And I know that I did promise you that we're not going to dive into blueprints and notes and everything。

 but there's just no other way around it。 like we are gonna have to create a couple of notes。

 create again， our own material just like we've done with themissive material to make this comp work。

 So let's select comp and let's go into the details panel again。

 And you want to look for the transform compiting passes。

 There are currently no layers in here for the transform passes。

 So we're going to click here on the plus icon to add an element。

 open up that or expand that property that has been created and right here。

 you can find a material option。 open up the dropdown menu and go over to create new material。

 You can also apply an existing material。 but that's not really going work。

 So let's create a new material。 And it asking you to choose name for that。

 And let's call that green key。Composites。Material。Hit safe。



![](img/22391a9765c0bc1ef625762fbc9ea137_18.png)

And there it is。 Here's the material。 So it's already looking at that material right now。

 it's been automatically been applied in that property。 but it's not really showing much。

 And that is because we need to change what that material actually has to be。

 So double click on it to open up that material。 And here we have those notes again。

 which we are pretty scared of。 But don't worry it's quite simple to do this。

 And I'll explain it the best way possible。 First things first。

 we have to define what kind of material that it is。 And this time it's not a surface material。

 which we have set right here。 And we're gonna change that to a post process material。

 by doing that all of these other options will be gone or will be disabled。

 So that makes it easier as well as we can only work with the amissive color。

 So you can't really go wrong with that。 Now， let's move a little bit up to the because we're gonna have to create two different new notes in here。

 I'm going to right click to open up the note library。 And we're gonna look for the texture。



![](img/22391a9765c0bc1ef625762fbc9ea137_20.png)

Sample right here， parameter to the。 This is the one that you need。 Click on it。

 And now the name of this note is going to be very important。

 Let me just make a little bit more room here with this window。 There we go。 Like one of these notes。

 We're gonna create two of them should be named to the C G element and the other one to the media plate。

 Let's call this one here， media。Plateates。1。😡，Which is the name of my green screen flip。 Okay。

 we can click away， right click， and we're going to trade that again。 So look for texture。

 sample parameter 2 D， click on it， which is the same thing。

 And we're going to change the name instead of parameter。

 We're going to make sure that that is set to C G。Elements。1。😡，If you rename these layers。

 you need to rename them as well here in your material。 Al right， almost there。

 we just have to say like these two layers need to be on top of each other。

 just like in an editing program。 to do that， we're going to right click again to create one more note and that is gonna be called over。

 you can see here that this is a note coming off from exposure。 So it's specifically made for that。

 click on that to create the overn。 And now it's just a very simple matter of connecting the RGB alpha into a。

 which is going to be the top layer and the RGB alpha of the background into the bottom layer or B。

 Don't take RGB， you want to take RGB alpha。 And finally take RGB alpha as the output and connect that into the immissive color。

 And that's it。 Now we can go ahead and save that。 click on save for that material。

 And if we make some more room right now， there we go and select the Cg。 No select the comp。😊。



![](img/22391a9765c0bc1ef625762fbc9ea137_22.png)

But a， but a boom。 there we are。 We have our green screen clip playing back in the scene。

 and it's going super slow because composure is really decreasing the performance here of my computer。

 Perhaps I should set the scalability not do cinematic now but I don't know like medium perhaps there we go It's playing back。

 don't worry about all the flickering and all the composure。

 but also because we've decreased the quality， of course， but we're in the scene。 look at that。

 perhaps I want to put my meta humanman on the other side。

 let me just pin that preview window and things really starting to get small here let's select the metahu and just like shove that up a little bit to this side。

 rotate the guy there we go。 We're standing next to a chter now look tough I am。

 Now I was talking previously about that patch on the or like that little fix to fix the lighting and all in the composure window。

 Well that has to be done in the material as well。 let's make that window a little bit bigger here。

 So we have some more space to work in。 I'm gonna write。😊，They can hear and look for multiply。

Multiply is a node that really does that。 It multiplies a value。

 I'm going to click on it to create that node and it says like， hey， I'm looking for two values。

 like you multiply a by B。 and this here is going to be your output。 It's as simple as that。

 So what we can do here is bring the values of the Cg element。

 the RGB into multiply a right click again， and I'm going to look for constant。

 We've already worked with that with the three vector constant to create that amissive material because we can use the constant as a color。

 this time we're only going to use constant for one value。 you can see here it's a very simple node。

 we can just insert like one value in here， let's set that to one， for instance， as simple as that。

 So we can now connect the constant to B。 So what it's going to do is multiply what's coming out of the Cg element value with one So that's is going be the same thing。

 I mean if you multiply a by one。 you get a。 But we're going use the output now we're going connect that here to B。

 So we're taking a little bit。😊，true instead of going directly into the B value here from the background or the Cg element。

 we're first going into the multiply， we are multiplying that by a value。

 and then we're going to output that again into the B So if you change the multiply to something like point3 like8 times0。

3 I don't know what that is but it is less than8 So let's go ahead and say that and you will see here that our composure。

 the background will be decreased in exposure。 So that was the on the wound that I was talking about is it going to fix the problem No but it might help a little Now you might to think like Do like what's the use case of this now we can do a green key and all okay but what can we actually do with this because after all were seeing this kind like this So is this actually useful Well。

 I actually do have a very good use case for when you're working with a green screen and you want to composite yourself into unreal engine。

 But that has to do with live green key or setting up your lights around your green key to match what you。

😊，EnronmentsRather than to work with an offline file like this MP4 right here。

 But that's for the next lesson。 We already know how to set up the composure and everything inside Unre engine。

 The only thing that we have to change is the source of the media player to the life feed。

 So it's going to be a short lesson。 Thanks for watching。

