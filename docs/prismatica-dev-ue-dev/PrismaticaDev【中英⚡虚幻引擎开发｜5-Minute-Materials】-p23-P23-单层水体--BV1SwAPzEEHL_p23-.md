# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p23 P23 单层水体 [BV1SwAPzEEHL_p23]

![](img/0282f947649259ecce5726234d5b4f18_0.png)

🎼Yeah。🎼Hello and welcome back to five minute Ma， the show where we demystify every node in the unreal Engine material graph today we're looking at the single layer water shader model so。

😊，🎼The first thing that we're going to do。😮，🎼Is we're actually going to disable my cell shader postpro because you know not everyone who's using a global cell shader so we're going do this from a regular person's perspective so the single layer water node let's just create a plane which is going to simulate our water and we're going to create a new material applyly that to this so the first thing we do in order to enable the single layer water stuff is we're going to go to its shading model and instead of default lit we're going to go all the way down the bottom and click single layer water Now you're going to be greeted with an error straight away that is to be expected so what we're going to do is go single layer water material output now this I'd probably just sit it underneath your regular material output stuff Now let's just get some stuff going we just put zero in the base color we're going to put zero in the opacity。

🎼We'll put。🎼One in the refraction if we actually just put zero in the absorption or something so we've created a flat plane of nothingness whoop do you do what we're going to do now is create a parameter this is going to be called our water absorption。

🎼Absorption value After this， we're going to add a multiply。🎼We're going to call this the water。

🎼Merrkiness， I guess is a good way to think about it。

🎼And then after this we're going to just divide it by 100 and the reason we're dividing it by 100 is because this has to be a really small number and it can just be a real penis in the anus to work with small numbers with parameters and stuff so what we're going to do we're just going to chuck that into the absorption coefficient and we're going select a slightly red color here now because this is like based on physicalness and stuff this is actually saying which wavelengths of light do we want to absorb in the water so the color will end up being the opposite of this one now you can see。

🎼We've already got something that looks kind of half decent and if we move this up you can see that the deeper something is the more red light it's going to absorb so if it's very shallow it's going to look like this if it's up here it's going to look like that our murkiness parameter can adjust sort of the strength of that。

😡，🎼So if we kind of put it right here where we've got this light nice rock and put the murkiness all the way up then you can see that you know it's doing something go team now this might be all that you need for your water you might only need to use absorption coefficient and there is the scattering coefficient which is very similar so we've now got water scattering setup and that's just going into the water scattering coefficients thing ofma jig we can change the color of this to you know blue or something。



![](img/0282f947649259ecce5726234d5b4f18_2.png)

🎼And then adjust the。🎼Intensity of it now this kind of。🎼I mean you can kind of see what it's doing。

 it's scattering the light。🎼Underneath the surface and obviously we don't want that too strong。But。

🎼You know， a lot of the time you might not need this， it's kind of an extra。🤢。

🎼Step you can kind of see what it's doing here with the shadow a lot of this is just you know experiment with it yourself see what you can come up with hopefully I've just given you the tools needed to start you know messing around with it Now there are some other bits here there's the phase G which takes a negative one to one value I've never touched this I'm guessing that the phase G input has something to do with kind of creating like chromatic aberration like you know the direction of the scattering that's going on and then the color scale behind water basically this is used for things like caustics and stuff coretics coretics。

🎼So we just pump this up a little bit and you'll see that yeah， it's kind of lightening everything。

🎼Behind the water， you might have to use some like bump offset or something in order to get this looking nice and obviously you'd want to you know。

 animate this and blah， blah， blah， but for now we're going to ignore that。🤢。

🎼If you do leave this blank and these two blank your instruction count will be lower then you can see we jump from 535 to 552 instructions so you do save a little bit of juice by keeping them at zero for stylized water this is basically all that you would probably maybe need so that's kind of what it does do the single layer water side of things you know the absorption and the blah。

 blah blah those nodes there basically replace the depth fade that you'd be using on like a translucent material but one of the advantages of this is that this is actually an opaque material it's doing a separate pass that renders underneath and then I guess it kind of projects it onto the top layer so now I guess what we're going do is we're going run over what the other。

🎼Inputs can be useful for things like you know water for example the colour up here isn't really going to change much you know if I put this to one it hasn't actually changed anything and that's because our opacity is at zero so if we got a texture。

😡，🎼And it was like cloud or something。🎼And let's run it through like a contrast。

🎼We're going to put one into that maybe two into the contrast and then we put that into the opacity。

 then some parts of this are going to be zero opacity。

🎼And other parts are going to be one opacity let's actually put this up a little bit higher so this is what you'd be using for something like foam foam water the refraction。

😡，🎼It actually works a little bit weirdly， I' found that 1。

033 is a good refraction index to kind of start with even though 1。

33 would be more appropriate for something like water and so the refraction interact with the normal input output as usual let's just grab a。

Water。Normal math。🎼There we go， let's grab another one， let's grab a pan。

🎼Let's put that in there and this in there。🤢，🎼And we'll make this one go 0。1 and this one 0。

01 in the other thing， we're going to grab text codes。

 pump that into one of them and just make this one like 1。

73 times smaller Now I just compile that without actually plugging these in so we're going to go blend angle corrected normals。

🎼And we'll blend these two together and now we're just going to chuck that into the normal。🎼Cool。

 you can see we have some you know， waviiness if I had put this up higher like 1。

33 then it kind of looks a bit crazy， I mean maybe that is correct but it's just，🤢。

🎼It's's not as nice looking。🎼I'm going to get rid of this colour and stuff as well because it's really annoying me we'll put zero in the opacity so one last little tip that I have is if you're doing anything like world position offset to make you know ripples appear around here and stuff welll position offset isn't actually going to affect the normals so what you can do as a little hacky method if we were doing something like distance to near a surface if we wanted to do something like shore ripples you can actually just add to the。

🎼Refraction index to kind of fake these ripples having bumps obviously like these don't actually have any any bumpiness。

 but you know it obviously gives the effect if it was a little bit slower， yeah damn。🤢。

🎼Five to four times slower， so you can see now that it kind of looks like this is。Doing that thing。

🎼That everyone likes so that is the single layer water node very quick rough explanation hopefully that's enough to get you started using it it can seem very convoluted at first。

 but hopefully this kind of，🎼Gave you some ideas of， you know how it can be used。

 So just as a little example of what we can do with this shader model here I've got some clear。

🎼I guess lake water pond water it's got this algae stuff on top of it and you know I can skim that off this is all a part of my landscape interaction system and whatnot so this algae is full opacity the water is zero opacity I've got these ripples around you know distance fields and that kind of stuff if you want to know how to do this thing with the distance fields a bit better check out this tutorial here in which I explain how distance fields can be used。

🎼Um， and yeah， we've got this foam that， you know。🎼Appears when the player moves and that kind of stuff。

 if we go to this level here， you can see that I've actually set up some proper waves and stuff and I've got these nice foam trails that are all a part of my interaction system and that kind of stuff and you know same thing as the character moves through we get these ripples。

 we get some foam that the character creates。🤢，🎼And yeah this is all made pretty easy I mean I say pretty easy it took me like two solid days of work you know itss it's made a lot simpler with the single layer water shader model it's a lot easier to get a nice looking result basically so I hope that you found this video educational and or entertaining。

🤢，🎼And if you do want to find out more about you know how any of my water systems in particular work。

 feel free to join our Twitch streams which happen most days of the week so you can ask questions live there and that kind of thing if you run into any kind of problems with you know single layer water node and whatnot and you need to ask me something feel free to do so in our Discord which is always linked below and if you do want to go one step further in supporting these tutorials and the rest of this channel and the development of this game then you can do so at our Patreon which is linked below or as little as $1 dollar per month so I guess with that。

We say goodbye。Goodbye。🎼风。🎼啊不利。🎼爸哦。🎼Oh。🎼当懂。🎼当我。🎼哦。

![](img/0282f947649259ecce5726234d5b4f18_4.png)

🎼欧美。🎼哦。🎼啊。🎼当。🎼。🎼嗯。