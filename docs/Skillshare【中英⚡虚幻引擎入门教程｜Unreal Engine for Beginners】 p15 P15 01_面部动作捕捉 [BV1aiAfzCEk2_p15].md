# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p15 P15 01_面部动作捕捉 [BV1aiAfzCEk2_p15]

Motion capturing my face and bringing that over to the metahu。 How cool is that Well。

 it's actually super easy to do。 So let's get started with this really fun and short lesson Now when we import the metahuman we were already prompted with a message saying。

 hey， we need some plugins in order to make the metahu work if you have that instead of clicking on enable those plugins。

 we have to go to the plugin window to enable them back let me just show you where that is on the top here。

 click on settings we've been here before to change the project settings for if you want to change your key bindings and all and right here。

 you can find an option called plugins clicking on that we'll open up the plugin library from here we can just enable any component that we need Now by default a whole bunch of plugins have already been enabled because we picked out a blank video production project instead of a blank game production or game development project which on their end is going to enable and disable other plugins Now by default。

 you don't have that motion。Capture the plugin enabled。 So let's look for that。

 Just search for life link on top。 That is a plugin that we need。 And here it is。 Lifelink。

 let's enable that。 and you also want to enable life link control which already seems to be enabled while was preparing these lessons。

 All right。 And then you want to click here on restart now every time that you're going to enable or disable plugins。

 you need to restart the engine。 but that's okay。 everything is still running fine and with life link enabled。

 we can now close the plugin library， we can now go over to the window on top go to virtual production and from there find life link Click on that which will open up a new panel and from there we have to select the device that is going to capture the motion。

 And in this case， that device is going to be the Apple iPhone。 unfortunately。

 it only works with iPhone。 And that is because the app that we're going to work with is called life link face。

 which is created by Unre engine to make this whole。



![](img/8ce382fed111913003bc661cc63bfb96_1.png)

Process super easy。 Of course， you can start creating your own blueprints and all and make your motion capture suit from any brand work with Unreal。

 The meta human is already prepared to do that。 But again。

 you're gonna to need knowledge on how blueprints work。

 or you just use this app and you don't need to create any blueprint。

 So let's open up the life link face and straight away。 You should see yourself， which is weird mesh。

 which actually is the motion capture。 Now we're going to have to go to settings here on top。

 tap on that。 and you'll see here life link on top。

 it certainly says Jo iPhone tap on it And right here， you'll find a target。 tap on that。

 and you want to put in the IP address of your computer that is running the Un engine。

 Now there are multiple ways to find the IP address on your computer。

 if you have absolutely no idea where to find that。 Well， here is one way locating it。

 if you go back to the settings then go into project settings。

 We can scroll all the way down here and locate UDP messaging right here。 Click on it。



![](img/8ce382fed111913003bc661cc63bfb96_3.png)

And you'll find here Unicast ends point。 by the way， you want to make sure that this here is enabled。

 otherwise things might not work。 but by default， it's already enabled。

 So no need to worry about that。 But anyway here Unicast and point there are two always default IP addresses in there。

 one with all the zeros and one with 127。 And in the last one here is the IP address of your computer my case it's 10。

0。0。60。 don't change anything here doesn just close that window because we need to enter that IP address into the app。

 just do that10 do 0 do0 do 60。 there we go。 click at and now you should see your iPhone appear in the life link window If it doesn't then it's verbal like a firewall issue or something So try to look at your network settings but it it should appear in there and there's nothing else we need to do just make that it's there。

 we can now do is simply select the metahu itself and here on the settings you'll see。



![](img/8ce382fed111913003bc661cc63bfb96_5.png)

Link face subject。 And if you open up that dropdown menu。

 you should see your iPhone in there select that。 And're also going to select link face head。

 And these are two different motion trackings。 One is the face itself of the expressions and the other one is the head movement。

 Now also in the app， you have to make sure to go to the settings and make here that stream head rotation is enabled otherwise it won't stream the head movement capture everything is set we can now go into the simulation mode。

 We are currently here just in the editor mode， the mode in which we build our environments。

 But on top of here we can start playing the game or go into simulation mode。

 Now if you click here on the menu， we actually have some different options on how we would like to simulate this we can start sulating it in a new viewport as a standalone game。

 obviously these are for when you're developing a game。

 but we are using under real engine for something different。

 So we're usually going to just pick simulate。 click on that。😊。



![](img/8ce382fed111913003bc661cc63bfb96_7.png)

There we go， we are now in simulation mode to look at this。This is so cool。

 It just works straight out of the box and it's so fun to play around with。 Look me， That's me。

 That's my metahu。 I can just turn my head around。 It will just follow that movement。

 I can talk and it will also follow my expressions on all really fun to play around Now let me talk a little bit more about this whole simulation mode。

 let me just put my phone over there to go out of this simulation mode and I can just talk to you guys like this now inside of the screencast。

 but anyway ways to go out of it simply hit the escape key on your keyboard or here click the stop simulation button which will also take you out。

 So these are the two different mode editor mode and simulation mode。

 But why is there ass simulationim mode。 Well， we just can't do everything in editor mode and to showcase that better to you let's create an object with some gravity for instance。

 this chair here in the back I'm just going to zoom in a little bit more that Let's say that we want to let that chair fall maybe that's part of our scene Now if this chair would fall in the editor mode。

 and it's just impossible to create。😊，We don't want everything to keep falling as we are building something。

 Now， by default if we go back into simulation mode here， that chair won't fall。

 And that is because we haven't given any physics to it yet。

 So let's go out of the simulation mode Now with that chair select it here。

 we can then go into the details panel。 and you should find an option here called physics。

 and we have the option to simulate physics。 Now unfortunately。

 we cannot enable that option because we haven't set any collisions yet。

 You see an object or a 3 model， just fly through other 3 models， it doesn't have a collision。

 we need to give an area to that to tell unrealre hey。

 this area has to bump into other 3 models and not go through it。

 Now that can be done from within the mesh itself。 So if we scroll up here。

 we should find static mesh right here。 if we double click on it。

 we should see the chair itself and on top here， you'll see an option called collision click on it。

 and we have a couple of options。 I'm just gonna pick the very simple。

B collision as you will see that will just kind like draw a cube around my chair。

 and that is going to act as a collision box。 Now obviously。

 you want that to be a little bit more precise so we could add multiple box is in here to go more around the legs of that chair and everything。

 But for this example， that box is fine。 And also you need to keep in mind that the more collision box you create or the more complex that becomes the heavier it will also be for your computer and we've seen with the engine what that can bring。

 So let's save this mesh right here so that the collision box is safe within a mesh close that window。

 And now we should be able to enable that simulate physics option there we go。

 and we could even set a certain mass and that's going to define how heavy that object is and how fast it should fall down a chair。

 What is that I don't know like 20 kilogram or something I'm not sure anyways if we go now into the simulation mode。

 you'll see that the chair will drop and fall on the floor。

 So that's the reason why we have a simulation mode。😊，And editor modes。

 Now all good to know is that once we're going to make an export to actually rendered this out as a movie that we can use in something like premiere to edit w it's always going to run through that simulation mode。

 So if you want to film something like a chair that is falling。 don't worry。

 once you've set everything correctly and it's working in a simulation mode。

 you can also be sure that it will be captured once you're going to render out your video。 Allright。

 and that was the basics of life link， how we can use that。 and， of course。

 the difference between editor and simulation mode。 in the next lesson。

 we're going to place some lighting because let's be honest， this indoor scene looks like crap。😊。

