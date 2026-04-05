# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p37 P37 切换节点 [BV1SwAPzEEHL_p37]

🎼Hello and welcome back to five Min materialsterials。

 the show where we demystify forgotten how the punchline goes。

 but they're going to be looking at the switch node。😊。



![](img/1f56781511d4d1b7d2f32db5cb7a7b79_1.png)

🎼Now this is one that actually went under my radar for quite a what， why is my screen？😡。

🎼Now this is one that went under my radar for a little while。

 I believe it was introduced somewhere in Unreal5 and if we just take a quick look at it。

 I'll show you what it does do。😡，🎼So if we search， switch。

🎼Now this is different to static switch so this switch node you'll see it has a switch value。

 it has a default value and then it's got just an empty an empty boy however if we take a look over here and see that when I click on this node we have the ability to create an input and another input and another input and another input and another input and we are also able to name these pins so this one can be I don't know linguine Now you're probably wondering Aaron Cheney isn't actually a form of pasta but we're going to ignore that for now so if we chuck this into our base color。



![](img/1f56781511d4d1b7d2f32db5cb7a7b79_3.png)

🎼We get an error straight away because we're not putting anything in so something has to go in all of these values and let's just put let's put some colors in and let's just go and randomise all these colors The default is 0 the current value is also0 so what happens when we change this to I don't know 0。

5 Well nothing happens what about 0。9。🎼Also nothing happens。

 but as soon as this cracks passed number one。🎼We are now using the different switch switchy thing so you can see we can cycle through these whatever whatever very cool if we go outside of our value I believe it uses the yeah the default so the value isn't present or we put in like a negative number or something then it will use this thing this switch here。

🎼iss a some sort of ternary operation it isn't a true branching switch like the static switches are so static switches can only be changed in a material instance and when you do actually click。

🎼You know these switches it will actually recompile the shader which is why they can't be done at runtime so you can create like a master material and then you can have a switch that says you know use detail texture or something and it might be like an expensive operation and you don't want it to be running in like the background of anything that inherits from that master material so you know that's a way that you can like turn on and off features per material however this switch on the other hand isn't recompiling the shader every time the value changes so all of the you know you could call them branches all of the selectors are running over the top of each other even if they're not visible you know on the shader so if you've got you know10 different things going into this switch all of them are gonna to be running in the shadedr now GPUs are like。

😡，🎼Giga fast at doing that kind of thing it's usually much more expensive to actually do a branching operation so for a GPU to evaluate a branch and then not execute you know anything past that point is usually a lot more expensive than just doing all of it even though only some of it is actually visible you know on the screen however one thing to keep in mind if this is a static value。

😡，🎼I'm pretty sure it actually does only include you know the one that it's set to I don't know when that would really come in handy I guess in like a material function where you've got like a bunch of I don't know different effects or something and you're just chucking them all into here and in your master material you're like which you know effect do I want to use oh we want to use number two in this one anyway moving on to some actual use cases now if you've been following my channel for a little while and you've seen either my video about reducing draw callss getting rid of material slots by doing like a big giga blend material function or the video about like my character megamate setup which uses functions that look like。

😡，🎼This。🎼So as a little refresher， all of the props in my project have a like a secondary UV channel where all of their UVs are like collapsed down into little groups and put in kind of columns and then we use those you know the values so like one。

 two， three， for etc etc， we use them to separate you know the colors and the textures and the effects and all that kind of stuff which eliminates the use of extra material slots which reduces the draw calls that were you know。

🎼that we're shooting from the CP to GPU so if we take a little look inside here。

 you can see that there is a little bit of math going on it's very light math， it looks like a lot。

 it's also got light little elimination switches some people set up。🎼This using like a like Lp。

 like a chain of Lrps or a chain of if nodes which aren't true branching if nodes。

 they're just ternary， you know it evaluates both sides this whole setup here could be simplified by just doing our switch node。

 get the text coordinates we want to just get the R channel like they the horizontal access。

🎼We multiply that by however many segments we want， so let's just do 10 for now。

🎼And plug that into switch value Now what that's doing if you're having trouble visualizing it is our UV space is usually zero to one and zero to one in this direction but we don't care about that for now so let's imagine this is zero and we have like a slight upwards to one。

😡，🎼What we're saying is multiply all of these values by 10， so the line now looks like this。

 where this is 10。😡，🎼And you know， if this was 0。9， it will now be just9， the integer9 and 0。

8 is now。

![](img/1f56781511d4d1b7d2f32db5cb7a7b79_5.png)

🎼etc， etc So if we plug all those colors back in you can see that we instantly have our 10 little segments and they all just get spat out here obviously I don't have anything in the extra segments Now if you wanted to do a grid so like horizontal land vertical you could simply just get the G channel the number of columns and then you would simply just chain these together so you would have one of these going into there one of these going into there one into there this would go into all of these this is going to take me a few minutes so I'm probably just gonna skip ahead and then I just have to hook up the colors I'll do the colors so that they're in like a kind of crisscross pattern All right and now when I hit compile。

🎼what the fuck I didn't like this in there we go， okay。

 we have our our grid pattern so you could use this to separate UV islands you could use this to I don't know。

😊，🎼If you just wanted to make a funny pattern then good for you Another thing you could use this for is just switching between textures so maybe you've got like a really high resolution like facial texture。

🎼You know， like like kind of cartoony style where they just switch between different face textures。

 but you don't want to pack them all into a。🎼You know。

 like a 16 k texture atlas and use like an actual flip you just want to be like okay。

 here's this character's happy texture， their sad texture there whatever texture you whack them all into here and then you just have a parameter that you can change on the fly so you just be like okay when the characters sad we want to change this to one and when they're happy we want to change it to three and that would just you know update the that would do all the the kind of switching between the textures for you All right so it's time to set up our our kind of。

🎼Test scenario to see if either is cheaper than the other so our test conditions are going be we're going get。

 I don't know 20 of these maybe we're just do 10 or I think what's my material props Atlas go to it goes to 16 so we'll do 16 and we're going to hook up all of these things so we now have our 16 little segments so we're going to get one and then we're just going duplicate it and then we're going duplicate that 10 of them okay there we go okay now we're starting to a to dip under my frame rate cap so our test is thus we have 200。



![](img/1f56781511d4d1b7d2f32db5cb7a7b79_7.png)

![](img/1f56781511d4d1b7d2f32db5cb7a7b79_8.png)

🎼Translucent planes over the top of one another so in theory we are running the pixel shader 200 times per pixel we're going to keep the camera in the the same spot if we just put in just a static value into the base colour our baseline is just around 90 Fps if we put in a texture we go to about 80。



![](img/1f56781511d4d1b7d2f32db5cb7a7b79_10.png)

🎼58687 now using this switch we're at about 8087， 88。

 89 cheaper than a texture at least relatively speaking， then if we use my old。😊。

🎼Atlasing function 8887。🎼So maybe one。🎼Frame lower than than this method I'd say this has a slight edge。

 which is great because， you know， it's it's much simpler and cleaner now in terms of。

🎼Instruction count because I know everyone you know cares about their instruction count and how you know how green their materials look in the shader complexity model my old Atlas 179 instructions and the switch has 186 instructions so like according to you know shader complexity enthusiasts。

 my method would，😊，🎼You know oh it it's cheaper it's cheaper but in reality it's actually very slightly slower according to our extremely scientific testing that we're doing right now well there you go so that's gonna to conclude it for today's video I hope that you know having this node brought to your attention has opened up some new new avenues for your your shader journey as always if you want to support monetarily the best way to do so is through the Patreon for as little as $1 per month thanks to all of the existing patrons you guys are spectacular if you want to see me do live development I'm streaming on Twitch most days of the week and with that we say goodbye。

😊，Goodbye。

![](img/1f56781511d4d1b7d2f32db5cb7a7b79_12.png)

🎼。🎼，🎼。