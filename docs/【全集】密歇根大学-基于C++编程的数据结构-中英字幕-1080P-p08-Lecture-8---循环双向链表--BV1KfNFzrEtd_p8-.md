# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p08-Lecture-8---循环双向链表--BV1KfNFzrEtd_p8-

![](img/c011374b440c6856ac8fdd77bf4f4ea3_0.png)

Well， happyapp Thursday， let me flip over to our course here， sorry。

So we've got a couple things today， we've got to talk about this project， right checkers。

 where did that go here？And then we need to talk about the next project， our last individual project。

 and then we need to finish up with our linked lists， right。So lets pull up project three， sorry。

 project two。Here and let's get started on that。So this was backtrack recursion here so we're going to try something。

 keep going as far as we can until we reach a base case in this case there's no more jumps and then we're going to undo right along with that we're going to track excuse me。



![](img/c011374b440c6856ac8fdd77bf4f4ea3_2.png)

How many jumps it took and then find the maximum number of jumps that we could do here so we got a couple options on that one here so let's do at two。



![](img/c011374b440c6856ac8fdd77bf4f4ea3_4.png)

and we get points for having a checker solver class of the constructor takes the 2D array or vector and validates it making sure it is an8 by8 board and then all the pieces are on the same color right I don't care which color there's probably a right way I don't actually know here so if you said hey they're always on white spaces great if you said they're white or black spaces that's cool to whatever way you want to validate that's fine here and then being able to do this one time for one checker and being able to do it all the time for all the checkers turns out that they just like one extra loop this is this like five pretty easy points for that one if you can get the first one done right。



![](img/c011374b440c6856ac8fdd77bf4f4ea3_6.png)

All right， so here's our main we don't actually need anything in main nothing required for Ma we're not doing any sort of user input。

 but to see if your program works， we probably need to go and feed at something either with a unit test which would be my preference here right we can say I should get this number of jumps out which would be nice and then we leave Ma empty or you maybe did it in main and just a bit a bunch of stuff out here so whatever way you wanted to go about it fine here we weren't requiring a unit test for this one here。

So let's go add a checker solver。你看。And my screen broke last night， I think my daughter did it。

 I might have done it here like the top corner over here is all black and how the screen keeps flickering on me and fairly sad I have to go ship it out for repairs tonight。

As for checkers， solveburn， private section。In public section， so for the using vector。

 we'll go include vector。And using namespace。U then。say standard， great， so we've got a board。

 which is a vector of vector。Char。Right， so some character， some character will call the board。

That's our private attribute and then we probably have the max number of jumps for a given board right I think that makes sense a story as an attribute here if we just want that to be the function we could do that as well it doesn't particularly matter one way or the other what we're doing here and then as we go we might need to add more information here so one of the things we can track is the certain number of jumps so we can make that a class level variable or we could put that in one of our functions however you want to go about that's okay we can come back to that part when we're done。

So our checker solver here takes the vector vector of char on the board。

 and we're going to go and validate it here。 So if the。Bor dot size， I don't know if。

Or dot size does not equal 8。Then we can rate or throw a invalid。Ohness see I'm going through that。

 right include。Standard exception。Throw an invalid argument， sure， why out here。Inval board size。

so does NA only do that。Then if you want to be even fancier， right， we can check to see for。

And row index or just index， rate， index is zero。Index is less than my board dot size。

 which should be eight right because we made this eight here index twice plus。It's the。

Or do app the index dot size right checking the length now' going checking we have the right number of rows now does each one have the right number here。

 does not equal 8， we'll do the same thing and we'll throw it in valid argument invalid board size。啊。

Cool now we validated this the right size and I need to go validate all the pieces on the same color here so to do that I have to go find the pieces on the board and see are they on the right color or not so if you take a second and look at a checker board I think do we do this before we looked at one of the other puzzles I don't know if we did or not here so we look up chess board here or checkers board whatever。



![](img/c011374b440c6856ac8fdd77bf4f4ea3_8.png)

![](img/c011374b440c6856ac8fdd77bf4f4ea3_9.png)

If you imagine these as indexes here， right row zero， row1， row two， row three， row4 indexes here。

 and then columns0，1， two， three4 right as we go me copy this image here。

 we'll do my screen SNip tool， maybe I can do that。Sscribe that。

This might be a little easier to look at so I have to open the SNP tool and do a new SNip new SNip there we go。

 sorry go grab that one here。Now I guess it's tree okay。

 so if you imagine those as indexes here right we get zero draw， thank you。



![](img/c011374b440c6856ac8fdd77bf4f4ea3_11.png)

0， one， two， three， four on and on and on and right， and then we get zero。One， two， three。

 on and on and on， if you add them together， this black square is zero。

this one the white square is one， this black square is2。

 this white square is three going to others you see a little pattern on the next row now one plus0。

 the white square is one the black square is one plus one is two so all of the squares are either going to be even or odd the sum of the row and column indexes will either be even or the le odd right so we can go find the first one here so we're gonna say as a boolean value pieces even we'll assume is true I guess just here here's a booleing we have to have one to the other or you could use I don't know set them both the false and set one the true that seems a little awkward here。

So we'll say four。AndThis is the row index， row index。And zero zero index。Is less than eight。

 I can use eight because I know it's size eight here， probably not a good practice。

 but usually going off length of time okay to do row index plus plus。

And'm goingll loop again so then for column index。0ero。

Column index is less than8 column index plus plus。Column index plus plus wow。

 this is not fitting my zoomed in too far。对。Yeah。Allright。So if there's a piece here。

 right so if the board do app grow index do at to column index， column index。交大灯。嗯。

Does not equal like。We're assuming there's a piece here， so if it doesn't equal play， then。

We can go and set this one here so we'll go set this value here to this is the piece that we found here actually he let's do this we'll say pieces on even is false and then we can say bullolean pieces on odd is true or is false so until we know otherwise we'll say assume both are false and then we'll go if we find something let's go set this one to be true or false so we can add them together so if the row index。

Plus， the column index column index。Nod too。So we mods by two I to make sure we force a lot of operations here so we don't screw this up。

If modD2 is zero， then my pieces uneven is true。If it's not true， then it's false。

 I can set pieces on odd to be true right so otherwise pieces on odd。It's true。So hey。

 I found a piece on an even square， or hey， I found a piece on an outs square。

Now I'm going to loop through and check all those different pieces and then if both of those things are true。

 if pieces on even and pieces on odd。Well raise a value error in。Right。This is invalid。

Pies I don't know on board whatever we want to call here right does it make sense so we went and check are they all in the same space lots of different ways of going about it here this is just oneble here right there's not a wrong way as long as you solve the problem here I think that works out pretty well right Okay so that's our constructor we're five points in of our 15 points right？

Okay， got that going now we actually need to go and solve the problem here so now that I can make the board。

 how do I go and solve the board so we'll write a void for solve or maybe an。

Infer solve right this would and then we'll return the maximum jumps here。Right。

 so eventually we'll return some max number of jumps。Great。

 so we'll have like an inch for max number of jumps jumps is zero to start。

 we'll go do a bunch of things and eventually we'll return this max number of jumps here。Okay。

 we can do that now this public function here is probably not going to be useful forcurs recursion。

Because it doesn't take any arguments and I don't want them to have to go give me arguments because it makes it harder to use right you just say solve or maybe get max jumps。

 max jumps so that makes more sense right， get max jumps here you go do that。

We can have a private recursive function that goes and has all that logic for us here and how do we go do those steps here。

 Okay， well let's go do that we can have a private function here for well this will be it for yeah solve our gi gim jumps again here right gim jumps as long as we take some variables here So I think a row index and a column index。

喂。We can have the row index in the column index here now。

Cracking this gets to be tricky if we don't have a class level variable you can do it and a lot of people who copy paste solutions from online start passing things in here and they deal with all sorts of weird things here。

 I like the easy approach of let's just have a class level variable that tracks this here so I don't need to be passing these things through all the time otherwise you have to tell it here somebody jumps I currently have done these sorts of things we have to still manage which one is the biggest one and that just gets to be a little bit awkward so we'll have an int for max number of jumps。

We'll chart it off in zero and eliminate for a current number of jobs。

Start it off at zero so in this sequence here we'll go through and be able to track hey。

 which is the max which we've stored once and we'll be able to track where we currently are without having to pass them as additional function variables just a time saver for us right we could go do but then it gets to be really awkward and trying to change them here just gets to be kind of tricky here so for this one then we don't even need to calculate the max number jumps here right what we need to go do is go and find all of the white pieces and call get max jumps for that。

even this could probably just be avoid void function too right this will just take care of that for us here we'll say okay so for every piece in that board here again we need the row index and column index because we need to pass that through so I'll keep。

I'm personally going to keep all of it here and I'll just remove this inner chunk。

So if it equal the white piece here， the white checker。

Then we'll go and call Gi max jumps at that location right we're just kind of skipping over maybe let's just do one to let's just do a all right we'll give the five points having this loop in here as we go so we'll call Git maxax jumps given right the row in column index here so this function we've overloaded we've got one with the H2 arguments one that doesn't take any arguments we'll take the row index make the column index here。

Okay， eventually then that will calculate whatever this class the attribute is。

 it'll go and set that as we've called maxome for every white piece we find on the board， right？

I don't why that didn't show blue， that should have showed blue， but that's okay。

So in here then we need to go and do the things we're in the tribe cursing right or do all of it so if we reach the base case is we can't jump anymore there's no work to do you really we to say hey if can jump and where do we want to jump to well for which which order do you want to go in right with the mace solve we did like up down left right or north。

 southeast westt， whatever we did do you want to do which diagonals first？

T left okay and so if jump so then that's my row index so that's going to start at row index and the column index right column index。

And then our destination right is going to be row index minus two to go up to rows and left is minus two columns。

 so column index。Every time it's stupid coldmate， column index minus two。So if we can jump to there。

 let's go do it again we'll come back to add in this logic here if we Ken jump here which other direction we want to try next。

top right okay， so that's row minus two column plus two right to move to the right right two columns。

 right which direction next？Down left all right so that's row plus two column and minus two to your left right and then last one then must be down right。

Okay， so that's row plus 2， column plus2。Right， so if we can jump， we'll go do it。

Right if we can't jump then we don't do it so this will track each of these for us again fancier solutions have like a list or a vector of these things here and they go through each of them it feels like a little bit of a hassle。

 but sure whatever you want to do with that one here。So if we can jump。😡，Then we're going to go jump。

 right？This will take care of all that logic for so we can we can check right so we can say， hey。

 here's our booleing for Che jump， you're going to row index。And Im sorry， and for row index。

And then for column index。An in for destination， row index and an in for destination。Destination。

Coll index。So first thing I want to check is is it even on the board， right。

 can you go to this destination？Right， so we can check hey。

 if my destination row index is less than zero。Or my destination row index。

Vestination row index is greater than or equal to eight。8s no good， I could say greater than seven。

 but this way I've got 8s everywhere we could put that out as a variable somewhere。

 so that's an invalid row index right or invalid column indexes right my destination column index。

Is less than zero or my destination column index is greater than equal to eight invalid column。

If any of those is true， I can't go there， right？Or。If there's not a piece for me to jump over。

 so I need to find the difference here， this gets to be a little bit awkward here。

 this arithmetic is not my most favorite here， but we can take the difference and divide by two right or can you take the average？

I think I take the average right of the rows， we'll give you the middle row。All， so we'll say hey。

 if there， so we need the。It gets a little long here， so we'll say how about an in for middle。

Row index。A mid row index。 mean a middle mid row index。

live I need to know if there's a piece there so I need to know what the index numbers are so if i'm saying hey。

 I want to jump from44 to 22。Where is there the thing at 33 well I need to how do I get from three。

 how do I know what that I should be checking 33？If you give you44 and 22 right so I think if we just add them up and take the average it should give us that right so from 44 to 22 would give us33 from 44 to six two would give us five3 I think that's right so we'll take the row index what's the destination row index。

Some of those together divide by two。Right and integer division should be fine right we should always get a nice number here and then an in for mid column index column index is column index。

Plus the destination column index divided by two。Right so now I have got those index numbers right and if the destinations are invalid we didn't even go there so we know this will already returned to true it's going to stop because we're short circuiting so then if we can jump then is if they're a black checker there so the next thing we're checking that is my selftop board。

I'm sorry， board。@ the mid row index。at the mid column index is equal to a black piece right then we also need to check is the destination empty right is there a piece to jump over and can you actually go and land there we know it's a valid location it's a valid index。

 but let's go see then right and the board dot at the destination。

Row indexd app the destinationation column In is a space。If all of those things are true， then yes。

 you can jump。so really， I don't need to say if true， return true， I can just return that。

 maybe just say return this value。It's a little long and unwieldy。

 but valid indexes for rows and columns， there's a black square to jump over in the middle and there's an open space for to land it。

Right then yes it's possible to jump right so if we can jump this direction okay let's go do the jump that direction so to do the jump then we need to go in go do that so we're going to take my current number of jumps plus plus hey we've added a jump right then we need to remove the black piece and remove the white piece so we'll take my board at the row index at the column index。

Column index equals a space right the white piece is moving here right the board do at the oh shoot that to calculate the middle again。

 that's obnoxious。That's fine。Oh。Thanks。I have to do that every single time。是。啊按将你嘅 t v 边度。

It's so annoying。对。Someone have to calculate it again。😊，呃。Okay。I's there a way to make that easier。

 I don't know if there is。I mean' calculatedalulating again here。 I feel bad， but that's okay。

 So this is row minus2。So how can have know because Ive created them in a different function here。

 the Ken jump。So if they don't exist in the max jump function here， we don't have those variables。嗯。

Ifbody。He maybe we'll just call， let's just do that we call。Don no， that's fine。

 we'll calculate it here。7。This is row index， column index。two did I do that wrong。

 this was this was wrong here column and column column and column no okay。Colum a column row and row。

 okay。What did。Oh I don't even need to do all that arithmetic right I can just take it minus one。

 right？Be index。inus1， do I know I'm going up left， and this will be column index minus1。minus one。

 yeah。Colum。I justfill this how to am， look at column index here。All right。

 so we go calculate those things here。是。Okay， so current nerve jumps goes up by one。

 move the white piece off the board， take the black piece at the mid row index。

At the mid column index。Assign that to zero， take the black piece off the board and then put the white piece on the board at the destination。

 likeness we need the destination now too don't we shoot？😊，嗯。

Describe during started meeting and now I'm actually home to it like so therapist destination。

Hm index is row index。This feels like so much repeated code output index minus2。In a destination。

row index sorry this row index home index minus2。Do you。

We could calculate it and then just have a change a bunch to make it a classical variable we would just change a bunch Yeah it would have to be like a class level variable we could go set them here just private variables and then we wouldn't have we still need to go calculate what it should be in set so I don't know if that saves us a lot of work here。

I'm not sure that's the destination。Row index。At the destination column index here equals to white piece。

so this is what we're doing here right this is the manipulation here then we recurse right we're going to keep on jumping now okay。

 here's your new state board now go and jump again so now we'll call gi Max jumps。

Given the destination row index and the destination column index。Now try again。

 can you jump from the new position when this is done？😊。

We need to go and undo these changes so we can try the next thing in the path right so we're going to go reverse these now and put them all back all to go one line at the times。

Now this is the backtracking thread so we're going to go undo that step here。Great。

 so now we'll put that one back to empty and put this one back to black and put this one back to white。

And then take away that jump that we did here。Okay。Now at some point we need to see。

Have we reached the max number of jumps right so probably at the Git Max jumps function we should see。

 hey， is this the new max or not because we don't need to do that every time here but every time we call Gitm jumps we can check hey。

 it's for my current number of jumps is greater than the max number of jumps。

Then my max number of jumps， not max number max number of jumps equals a current number of jumps right I have a new max and we can just check this every single time hey。

 we're trying to jump from here。Are you your new longest path and every time we recurse we'll check again。

 we'll check again， we'll check again so eventually this will get set to that maximum number of jump which is nice so this is like。

Do the jump， I guess， right， and then undo the jump here。So this piece here is going to be identical。

For every one of those four kinds here right for jump up or can jump out top right down left down right it's the exact same code。

 the only thing that's different is how do we calculate middle and destination right？

So this could be like we pull that out into a function if we wanted here。

 pull this one out into a function if we wanted here so we don't have as much copy pastted code。

 I'm just going to leave it and feel bad about it here is that okay for now？Its bad man。

 but that's okay， so I'll just copy paste all of this here。

We could come back and make it cleaner later， so if we're going top right。

 then our row is still minus1 minus1， but then our columns go plus one plus one or plus one and plus two。

 right？Right for that， and then everything else is the same。RightBecause wherever we were。

 take away the middle we computed， take away the destination we computed here。

' same for down left then so down left then will be plus a row and minus a column and plus rows minus columns here。

Great， and then downright， same one here now this is going to be plus rows and plus columns。Right？

Same thing so maybe we have this okay， I'm feeling too bad about this now is this is awful here。

So let's call this。It's called this do jump here so we'll take this out we have to give it all those things here。

 but that's fine so I'll take all that out here of these ones because I'm embarrassed now。

I'll cut this one here or no copy for that here and then we'll take this one out we'll add another private function。

 this is a void do jump here。do jump needs then six things。

 it needs the row index and needs the column index it needs the destination and the myth who needs all of those values here。

 it'll be a little bit long but that's okay because this'll to make life easy for us here。

Column destination in for。I don' know， before that so end。

Mid row index and mid column index right and we can just do that same thing here from each of these。

Right so once we calculate our values here， we can use it in a do jump。

 we'll go and now one doesn't feel bad anymore right take our current jumps up by one the place there and place there move there recur so this calls the get max jumps which so we're kind of recursing between get and do get and do get and do but it's still recursive because they're calling each other in this cycle here doesn't just have to be the same function right so it's technically calling a different one but that one calls the original here so then once we calculate all those then we can call do jump。

Right， at the row index at the column index， all those things here as we go。No。The can jump。

 we already calculated one of these things here， so wouldn't it be nice to say try jump and combine those。

Let's try jumping that way here， so if you can do that， go do it。Right why not okay。

 so let's do that， so let's call this one cry jump here。Given the row in the column。

 I don't need to do any of this here。Heello， we need a。Kiff here， I'm just going to go try it。

try and go figure out all of that for us， so if we know where we are where we're going。

 we were able to calculate that middle point here as we go， so this will be triju。Here。

So then this is meant if we can， we'll put back in if here， if we can do those things， right？

Then we'll go do those things here because this one。Right， so where does our cur gray go。

 this is the if we can。We're go do it here。Try jump now it doesn't know what gi Max jumps is undefined that's okay so now we don't even need a do jump function here right we're just going to go and try so each one of these will be a try jump here and we don't have to go calculate anything。

Isn't that a little bit nicer？是。Try jump and we don't have any copy paste code and we feel a whole lot better about ourselves and we feel like we're professional programmers you know what we're doing All right。

 if you have the single twice you feel bad about yourself。It's my general rule of thumb here。She。

Observe。I。Ill try jump and then one we here you keep that clearly race okay。

 do we clean all that up then？So we're just going to hey try it if you can go do it if you can go do it right we've got all of that in here and we try and jump so we'll try it and this already calculates the mid forest us which was nice so there other fancy arithmetic and they goes and checks hey is it valid can we jump over it and then it goes and jumps a lot of work just to avoid some duplicate code right but sure does that part make sense why we removed all of that here。

Now it just doesn't like the gi Max jumps here， shoot that's buffer here because our order is messed up now。

 right？What is it not， is it because it's down below here？Checker solver Git Max jumps。Okay。

That didn't do it。SQL plus is double here。嗯。missing oh I've got too many curly braces that's why or not enough curly braces Okay there we I never ended this if block here so if I end the if lock great okay so our try jump calculates the midpoint checks to see if it's valid location if it's a valid possible to jump that goes and does the jump recurs here eventually it'll come in undo right so we're able to just try jumping left to left right down left down right when that's done。

 it will have set the max number of jumps to the value right so when we call get max number of jumps here right eventually it will set the max number of jumps to something here which which should be the right number of jumps。

Ire okay so far？So I think that's it， that's the recursive bit here。

 that's the backtracking bits're going to recurse， and then backtrack is undo， move the piece back。

 oncount jump here， and which is great because Max got set。

If we were the furthest along in this path， right？We just check， hey， did we reach New Max？

If we did great market and then see， can you go this way， try this way， try this way， try this way。

 try this way。right let's give it a shot， do you want to do a main function or you want to do unit tests。

All right， so let's go add a unit test here， so go go to。

And so insert insert the max number is normally year the tri jump。No。

 it's going to keep always doing the try， but every time we jump again， when we call gimax jumps。

 it's going to， okay， on this path you've only done two jumps， my max is five。All right。

 keep on trying maybe you'll get to five eventually here right so we got some options here so let's go add a new project then。

Add project， will our test code here， native UniT project， here's our tests。

IIn up a directory right slash。Project two， oh， are we already in Project two？Checkers solver。

 not that we got to go up a directory。是。What happened here， what is this project two there we go。

 Project 2， Checker solveer。I don't other file， those other files were， Okay， so to test here。

 test method， checkered solver。Again we should if we wrote the code we should test it。

 so it'd be nice to know if my bound checking actually works right now。

This line of code will run if it's true， but we haven't really tested， hey。

 what happens if it's right， Oh shoot， this should be this is the opposite right if it's less than zero that's bad。

AlsoI had a bug you guys got like stop me I do stupid things。

 so this is if it is good then it has to be greater than equal to zero right and it has to be less than eight。

Great greater than equal to zero。And less than eight。And it's a be and it's empty。

And so if it's good， then we go。Right because we flipped around if we could jump or not here to this try jump here in fact。

 we've thought that before you even ran it right so if I don't test the case when it's false。

 I don't know if it actually works or not here right or I wrote a bunch of code and I never try we're not going go and unit test it to death it'd be a nice thing to do here where you try here's a negative row index here's a negative column index here's a negative these sorts of things here it's okay we're gonna make sure it works and then just know that that's something further we could do here not feel too bad about is that okay。

So we get how to make a board right so we have a vector vector of char foreign board。

Right equals a vector here so we'll have a bunch of one two。Three， four， five， six， seven， eight。

Rightい。And then 8 of those， right，2，3，4，5，6，7，8。 And we' got to set up a board here。 right。

 So I think we did a couple samples in class and terms remember exactly what they looked like here。

 We had like。There little white checker here and a black checker here。We were over one more， right。

 so we had to do further。Black， this was empty here and then this one is a black checker here。

I this one with the black checker here， right， I mean it would land there。

 And we have like another black checker here。And then like another black checker here and why do we have like a white checker over this way too or something so they can more than one jump path so this should be able to do one。

 two， three， four， five right going either direction here it should end up with five。

So if one the check tests all the directions， we can add another black checker here。

And then maybe like another black checker down here。So if it goes this direction boom boom boom。

 it can keep going here for six if it goes this direction first it ends with five right so we should have a couple paths this direction just gets two so we have a two we've got a five。

 we've got a six right this white checker can go one， two， I can go one， two， three。

 or a bunch of different options right one， two， three， four。So lots of different paths here。

 but ideally this one then will be six right we got to jump over this one， this one， this one。

 this one， this one of that one right so then we'll have that's my board so we'll make a checker solver。

Solver given the board it should validate just fine So this is our range section here so we're arranging right and then we'll have an int for expected max jumps right we said with six that's what we we'll calculate my hand and we're going to act we're going to call the code so then my int for actual。

Max jumpmps is my solver。 get Max jumps。All， and then we're going to assert you think it would be expected assert equals。

Or is it a certain colon colon， yeah are equal than I expected？A my actual nextomes？All。

 so we should test it out， do you think it's going to work first time you guys have a lot more faith than me than I have。

I bet it's going to fail， we're going to get some error or somewhere right， let's try it。

Try whateverOh see see， try jump must return a value， oops。

 hope this can be void now right because we don't need to return anything we're not an if jump。Okay。

 try we had an error you shouldn't have believed to me try again to let's see about it。

There wasAn exception on Gitm jumps line 91。91 born at the row at the column。

What was it invalid were you not8 I mess up1，2，3，4，5，6，7，8 and one2，3，4，5，6，7。

88 eight by8 right we didn't get an exception here where。Howhy was that an invalid index？

Spe some surrender。Did I set the board， I never set the board。Coroups。

This board equals the board with help of our board of actually existing。All right， there we go。

 we're getting there， let's try to again so the board was now， we just never saved it。是。Okay。

 now as we get here unhandled exception， what is the exception get max jumps 43 try jump 22。

A 22 calulating in the mid。How is that invalid？Miral。Oh， okay。

 so if no it shouldn't have gone there if I was invalid， though destinations valid。

Is our mid calculation wrong here？Okay。Could that have given us a bad value？to啲嗰嗯。

Where was that tourist explorelorr， how did that say。

 it didn't tell us what the value was here shooting。At the range 32， y。

 all right that gets to be annoying that right so try jump here and up the row and have the column we calculated row and column right mid row mid column row and row column and column。

Thankfully， appreciate it。I think that's working okay。

 but it let's not be let's go see so what do we calculate those to me then？

So let's put this in a try block here， it we'll say try。Here。

And scroll on down a bunch here this way and thenll catch。Oception。E then we can see how E that what。

This is terrible here， but that's fine standard。I don't have the  stream cheese food I stream shouldn't need to do that。

 but that's okay so I'm going to put a breakpoint here because I actually want to just pause when we get there and let's go debug our test so let's go the test Explorer and we can debug the test so it should pause there when that exception happens hopefully。

See whether wrong。All right， so we caught our exception our mid was negative one and negative why didn't this not go so destination was negative to destination negative two so how did this get passed here because negative two。

Is not greater than equal to oh， I still have ors。If I add them all together。

 we'll short circuit here， right this one and this one。And this one and this one here Yeah。

 it doesn't that always。Right thank you and and okay fixed a couple of the ors here all right again you guys are let me do stupid things let's try to get so now hopefully this one runs here and we don't need any of the let's stop it here go back to our test explorer runner test third times the charm right that was our third error。

Tell。Okay expected six actually three getting closer here right so we only jumped three times that I' mess up my board setup here。

You you don't think so， so here's our checker solver。So we're trying to jump here， okay。

 we can get rid to this trip block because that was annoying here。G to the catch and that one here。

Yeah。系。All right so get max jumps right if the number of jumps is greater that max jumps to the current number of jumps。

Let's put it in here let's see what's happening with our board as we go and we can go debug the test here the other thing we can do is we can just spit it out every step of the way which gets to be fun so maybe that's why it's nice to have it in a main here。

We didn't do that for our board yet we could represent this as a string here or we could have like a print board function here to print it out so we don't have to like open it up every time but let's try it here so let's run this in debug mode。

I only gave us three that's interesting so the first time here number jumps is one's okay let's continue now number of jumps is two let's continue number of jumps is three okay。

 so we're at three here right so we kind of have to open this up this one gets kind of ugly here though so our board then with three jumps in。

Looks like we've moved a couple pieces here right so we started off with what do we start off with which one do we take out so we've done some white piece here we never got rid of the original here right it went here and there right？

So how did it not remove the original here？we shouldn't have three white checkers on the boards。

 we did something wrong with our replace here right。Set the destination， recur， set the destination。

 we're probably mixing up row column sorry that's row that's column， that's row， that's column。

 that's row that's column， that's row that's column。That's row， that's column。 That's row。

 that's column。 that's row， that's column。 Okay， those ones look okay。

So we put them back where they were？Let me end that re。Yeah。S。So we started， okay。

 so something screwed up even earlier then right in here。All right。

 let's go back to our first very first jump but I don't want to run it here that was not it。

Let's go debuter test here。She。Okay。So the first step here then here's their board。

How do we get another white piece there？Where did that show up here？Okay。

We have the three black pieces， I have three white pieces here。

It even know which one that jumped or some of our minuses not in the right spot here it's like we removed this。

There's black piece and black piece。There's two there should be three black pieces here where there's only two。

 so we jump one of those already。And then we ended up in a different spot。

 so somewhere our calculations are wrong here， right？Tture。What do we do here。

 so this was which jumped here？At row three column two， so at three two。

 how do we get next jumps at  three2？Is this one so row 30，1，23，01，2？

Is that32 column index row index， row three， column two？How do we get here？Right。

 so I think we did something wrong in this one here then are we not？Back getting that right。

 row index column index right the board at the row index at the column index is not a white square。

 oh my goodness guys。We need to check this if it is a white square。

 we've been dumping from the wrong location here。😊，This is part of fun you guys have debugging。

 right， that's normal。Happens all the time。 Is run one more time。2 that time。

Sometimes fact people say， well， don hey you passed， okay， so four errors。Not too bad， right？

Think that one worked finally if we do all the right things check for actual white squares here now if we wanted to remove one of these and make sure it still calculated the right thing right we could so this white square should really go one2。

 three，4 or one，2， three like we could go and add more tests here right that would be the nice thing to do add a bunch of other cases make sure we don't jump off the board do all those sorts of checks here but at this point I think we've we've done pretty good we got half an hour left okay we how this compare to yours would you all make a can jump function or try jump function right。

Nice， yeah， it saves a little bit of time， right just calculate it once。

But you didn't do that that's okay yeah lots of ways so having the same codes okay don't actually feel bad about yourself。

 I say that jokingly here you can always go fix it up later right spending lots of time to optimize it and take out a bunch of code it's fun and all but you know if it works it works that's okay you don't get points for having less code that's definitely not on the rubric here so but anytime you see the same sort of logic happening more than once you think to yourself oh hey this could be a function right if the only thing that's difficult is my variables let's try it。

take care of your functional decomposition all right。

 so let me go post this one here on GithHub we did pretty good winter。So here's Project two。

All right， and then we'll go back to our linked list here， so where's one of a recent。

We'll go back to linkedlist so we spent some time Tuesday looking at these linked lists。

 this is a new way of thinking about stuff here where instead of it being an array where I've got fixed number spots in memory and I can put stuff in I just say okay I know what comes next and I know what comes before me so I can put something in at any given location really quickly now the only thing we've done is the front in the back。

because that's really quick here in front of the back。嗯。嗯。

But the code here is a little bit awkwards we can make this better because we have to do all sorts of weird handling for checking with null pointers and null pointers and it gets a little bit awkward and dealing with null pointer sucks it's a little bit not so the way we can make this little bit nicer and a little bit easier here is to have a dummy node that always exist so I'll never have null pointers and then we essentially make this thing a circle So what we're gonna do is we're gonna to add every time you make a wlink list here we're gonna to add this little dummy node at the top here and it has null data。

 nothing data here It's next is always going be the first thing in the list here it's always the first thing it's previous is always going to be the last thing in the list right that way will always have a node to exist I don't have to bother checking for null pointers here Life is going be good so to add something to the front we put it between the dummy node in the front it's next to put something。



![](img/c011374b440c6856ac8fdd77bf4f4ea3_13.png)

![](img/c011374b440c6856ac8fdd77bf4f4ea3_14.png)

we put it between the dummy no and its last。Now the fun part here is when we make the dummy node。

 when we make a doubly linked list， circular doubly linked list， it actually points to itself。

It's the thing。I'm the first and the last。Because there's nothing else here。

 but then the logic is still exactly the same to make a new first here。

 you put it in between it and what is first。so the add a new node here at the front here will add and say like one right its previous will be that dummy node。

And then we tell， hey， dummy node， you don have something that comes after you， it's not you anymore。

Right now you point here and then hey， your new node。

 the thing that comes after you is what used to come after dummy node which was itself。

 so it's next here then is the dummy node。Right and then hey thing that comes after you I now come before you。

 so now we change the previous here it's no longer itself here what comes before this one is the first node so the code is exactly the same because we have this dummy note here and then to add another node we just put it in between hey if we want to add to the last let'll add a new last item here。

We'd say hey we're going to add in between the dummy node and what used to be the previous of the dummy node。

 so hey， the thing that come after you is now me， the thing is before you is what used to come before me so now we point to here。

 we now point this one。And then we tell the node that comes after us， hey， we come before you， right。

 you're no longer this one here， you now come before me。And then hey， thing that comes before me。

 I come after you and says no longer this doesn't come after you now I come after you right and we have this nice little circle here。

I promise that's much easier so it's a little funny looking here。

 but this is really nice so when we copy all of this we'll have a new class in here。

So I'm not sorry to headers add a new item this is。Circular doubly linked list here。

So we have a circular double linked list here。It still uses a node with has some data。

 has an X has a previous life is all given with this one here that's our private inner class here we still have a but now I don't need a first and last pointer here right I now have just a node of type key oh do they call those what's here y。

嗯。Redo， redo， redo。Let undo that one I have a node of type T here。

 we'll call the dummy node here Okay， so now when I make a U w link list here。

 I don't have a first to last， I have a dummy node so dummy equals a new。Noode right of T node of T。

And it's data。For the T data is just an nu pointer， can I put a null pointer in here？

I don't know I can put a null pointer in there。Oh I put in there that's fine so I want to want to add to frontier。

 I'm going to add a new node here。It's next is the。Dummy nodes。Next， right？

Its previous is now the W note。Because we're putting it in between the dummy node and what used to be first right because you're the new first here now I don't have to worry about any of these。

Checking in here， right， I'm just going to put myself in between here。

 so I don't need to change first here。I put myself in， I make a new node。

 and then I have to go fix my links so I say okay， hey， new nodes next。The thing that comes after me。

 previous is the new note。New note。New nodes， new nodes previous next is a new node it holds the data and holds the references so it's one of the nodes in our so it has these linked objects with the pointers to the other nodes。

So like contains one thing， the linked list has all of them here。Yeah， no。

So we put it in between the two， it's okay， it will never be null， so before we had to say hey。

 your next might be null， you can't set the previous of an next if it's null。

We had to do some extra checking for that with this way it's never null so we can always go and set this here so really we're just putting it in between here。

 here's my number of items。So adding to the last does the exact same thing here。

 except we just change around。What happens so again I've got the same code more than once here feel a little bad about myself so we could fix this up here right we don't even need to do this here we'll have a ad between here so what do we want to add between well I want to add the data in between so if we're adding to the last the thing that'll come next is the dummy node and the thing that comes before it is the dummy nodes previous。

right， same with this one here， and let's pull this one out here， adding to the front。

 then we go and add a little private helper。Avoid add between。T data。

 a node of T pointer next and a node of。T pointer previous。Right， we make a node， given the data。

 its next is the next。It's previous as the previous。Right。😊。

Sure you tell me what comes after to you it comes before you I'll go make a new node。

 point my previous and next to those ones here right and then I'll point hey my next previous is me。

 my previous is next is me fix the link I'm in the chain here so now'll add between and then add between should take our number of items plus plus right so now we need to do that so adding to the front now is just one line of code adding to the last is one line of code maybe we add between so add a new lap we have the data the next one right should be the dummy node。

I'm sorry， add front， the next one should be the dummy nodes next。

 right whatever was the front node now comes to this one at the new front。

What comes before that one is now the dummy note。Right so adding front and adding back now are one minorrs because that same logic happens no matter what and we'll never have nu we don't have any special handling that we used to have here so this is a whole lot cleaner and easier than dealing with the last one before so this is a circular right circular。

Yeah。Wub linked list had last now we never need to check for null pointers here right because we're never going to have null pointers we don't have a first so we can check hey if the number of items is equal to zero。

 we can throw it in exception， otherwise we'll return gummies next beta。

Because dumm's next is always the first thing right same with last we'll check for number of items as zero。

 I don't need to check this last pointer here。Otherwise， then the last thing is dummy's previous。

Data right things that was before the dummy node is always the last thing here。

Now remove move from the front again we can still check the if number of items is zero here now this we've got the same code more than once here again right we feel bad about this so let's go I want to quick actions extract the function call this check empty here。

We need to say check empty now this can just be a private one though it doesn't have to be public here。

 what is called check empty every time。系多。Check empty。Remove front， check empty。We were back。

 check empty。So removing from the front gets to be a whole lot easier here right because we can do all of this with one function here right eventually we'll return that piece of data here we can take all I guess I should keep on that for a second let cut all that out here so let me cut all that and we're going to return remove node here。

What node do we want to remove when we want to remove the gummies？Next。

That'll be the front node here。So we're going to write a little private helper function here that returned a T for remove node takes a node of type T for the node。

 node of type T pointer for the node。Great， so to remove it， okay。

 we're going to take out an item here now。Removing the node here， it takes the nodes data。

 the T data， then is the nodes data。No data， right？

Now I don't have to worry about this first and next in all sorts of this nonsense pointer stuff here in order have to worry about checkinging fornollles here。

 eventually we're going to delete the node right so we'll delete the node here which is nice and then we'll return that piece of data so to remove a node then I need to have it jump over me so this is going to look ridiculous but that's okay the nodes previous right the thing that comes before this node thing that comes after that is now the nodes next。

he， thing that comes before me， your next isn't me， jump over me。😡，Right。

And then we do the same with the thing that come after me， so hey， nodes next。

 previous is the nodes previous。Hey， thing that comes before me。I don't come before you anymore。

 jump over me。Great， so draw that one out？So let's put a couple nodes in here， let scroll down。So。

Just put a couple nodes in the list yeah the linked list manages all that for us but we had added front and add back for now because we just have that EQ deck structure later we'll look at positional linked lists and that could feel a lot of fun we can make these little bit fancier but essentially right this is here and there's the dummy node right it's previous sorry it's previous the last one this gets a little funny depending on how you want to look at these here so this is first on the left here it's next is the first one here and it previous is the last one here right and then the next of this one is the dummy node right and the previous of this one is the dummy node。

Just because otherwise your circle looks little fine that's all so if we want to remove the two right we say。

 hey thing that comes before me， I don't come after you anymore。

 change your next to my next says okay， jump over me hey thing that comes after me I don't come before you anymore jump over me from my previous so breaks those connections here right breaks those links and then we delete it that's all that one has to do so we can delete a node right taking its data right jumping over it deleting the node right because it's a pointer we'cate it and return the data。

😊，So。Remove from the front then we're checking empty， remove dumies next， that's the front here。

Remove from the back。Exact same thing here， right we don't have the same code more than once here。

 removes dummy'ies previous。Right because Bell means's previous is always the last thing is empty now this is empty now is just going to be。

Number of items equals zero， five zero items' empty otherwise I have a size we can get a given index I know this one it starts slightly differently the code is still the same except for we don't start at first we start at。

Mmmy's next， right？Because I don't have a first， I just have the doneies next is the first thing here。

And then we're checking for invalid indexes that should be fine here if I have zero items。

This will still fail I don't have that same check for empty this is a different check here and if the index is zero I just I'm dummy's next and I never go anywhere I don't do any of this walking here right we don't we don't traverse the links here as we go。

How's that feel？This is a circular doubly linked list here very performant right we can add from the front we can add from the back in constant time same performance as our doubly linked list。

 but now the code looks a whole lot nicer I feel like maybe we don't have all those null checks and the null pointer checks because we have that circular one here yeah when do we use this。

Linkked lists are great if you need fast addom。We'll get to the positional linked list eventually we're running short on time today where you can give someone we use iterators to loop over vectors and when we use iterators for we use them for our pointers。

 I think you for the pointers you can hold a given location so with that idea I can make a link list of like 10000 things and maybe I'll have 15 different iterators at different locations so I'm gonna know hey there's 15 different spots it might add a remove from from any given one of those spots。

 I can add an item in constant time so we're gonna trade off holding a little bit more memory for being able to add a remove instantly at any given location if we know what that position is so if we've iterated to that location。

 I can add a remove really quickly here so it gives us a chance to trade off some memory usage for performance here now if we're just looking things up by index every single time。

 it's terribly slow， don't go do this thing but if most of what we're doing is adding a removing items and maybe every now and then we look something up but most of the time it's。

Not I give a position we're at an itertor we're using super duper fast。And that's what we're doing。

 so we're building out looking at some of these foundational data structures to see， hey。

 this is fast at this thing and slow at this thing。

Right so that's a tool we have in our toolkit when we get to that point we need to optimize our solutions。

 so we're moving a little bit beyond now hey， just solve the problem to how do I solve the problem quickly？

Here and then you'll dive deeper into that in 350 year algorithms analysis data structures and algorithms analysis。

 look at more data structures， really smart people have come up with some really cool stuff。

Even faster ways of doing things here， so we're sort of entering the topic talk about our linked lists here。



![](img/c011374b440c6856ac8fdd77bf4f4ea3_16.png)

We we're going to talk about the next project， right that's our last project yeah。



![](img/c011374b440c6856ac8fdd77bf4f4ea3_18.png)

No it doesn't I don't think it gets into that I don't think I've had a last time I was so this was all just the supplemental stuff。



![](img/c011374b440c6856ac8fdd77bf4f4ea3_20.png)

Yeah， this one doesn't have the linked lists。So it talks about pointers like your first linked list is the sinks oh my goodness singlely linked list is sort of that idea here with this idea so they have the node for next right so we know where those things go that's all but this one here and this one uses a bunch of pointers for things right so you can insert after if you have a given pointer here so this idea if you know where you're at you can add before really easily you're at after really easily here with those ones so that's their intro to it we take it a little further as we go here。

All right， awesome， so the next project here then let me go shamelessly copy paste a little bit here。

 give me a second。Exact。When does this one fall？😔，So three， can you do these on a horn， yes， okay。

All right Is been playing a lot of magic gathering so I got got into that here about to to be fun so linked objects here we a lot of people like to do polynomial。

 but that's kind of over in here so this one at 330 pm。Here for 20 points。

 right it was a 20 I think it was 20， you got 20 points or options。Yeah， yeah。

 submit the URL the project。The repository。I'm going to read me the。Top assessment， using the rubric。

And screenshots of it running Okay so not a linked list but linked to objects so the class itself will know which one comes next here so we're going to write a class for commander。

This is the main class this is a terrible dumbed down version of here。

 so just bear with me if you play magic the other start at 40 hit points and we have an attribute for first creature。

So creature is the linked object this is just the first one that we have here it's null pointer if you don't have any creatures or it's a pointer to a creature right then we have a method for add creature given a creature make sure we're doing a deep copy of this right if you give it a pointer。

You don't just take that pointer。Right we have to get all the attributes out and copy them over remember we did our copy constructs and all those sorts of things here make sure we have deep copy。

Ensure the collection of creatures is maintained in order of highest defense if the defense is the same but the higher strength first they' both have the same it doesn't matter so creatures when we add them should be in a specific order in this linked list here with the highest defense first so the creature class here has an attribute for strength should be a positive integer an attribute to defense a positive integer and an attribute for the next creature which is a pointer to the next creature so it knows what creatures come after it here okay。

Mda reaches zero hit points to the and the game is over so how this works then is we're going to have some functions so add creatures right it's fine and then when we battle so we can battle one commander given another commander。

Yeah really awful version of this I apologize here but just go with me so we go and order list of our creatures the first first creature battles the first creature of the other commander so my first creature versus their first creature right if this fight sequence then each creature when they fight deals its strength damage to the other if the damage dealt is greater than its defense it dies remove it from the collection both creature can dies they could kill each other here sure one creature could die or no creatures could die so if my strength is higher than their defense that creature dies if that creature strength is higher than my defense I die to the creature fights。

Or just one of them dies， or none of them dies If there's a remaining creature and all of one commander's creatures are dead。

 now their first creatures are no pointer here， the remaining creature strength。

Is dealt to the commander。And the commander loses hit points。

 so if you have no first creature or I killed all your first creatures。

 all the rest of mine deal their strength damage to that commander。

OkayIf both creatures survive the fight's done nothing happens so if we both have low strength but high defense creatures first nothing happens right so three things can happen the fight stops when both creatures survive or one commander takes damage from the other creature or both commanders。

Are left with zero creatures。Right， so。Either。Both of our creatures survived that round or one of us took damage from all the remaining creatures here or both of our creatures died and we have none left and one of those three things will happen so that's like here's the fight round that happens and you don't actually need a main function here doesn't you don't need any that were just having the logic you probably want to write one or write some unit tests to make sure this stuff works okay？

It's a little nonsensical， I apologize。And just practicing a linked to object so dealing with the creature that knows its next creature dealing with the creature that knows its next creature so the commander has the first pointer right like our singlely linked list it had the first node and the node knows about the next node knows about the next node knows about the next node。

 but now we're adding some attributes and going to do some logic with it here we're going keep those in descending order of defense see what your highest defense creature first to take the most damage so when we go and add them into the list here。

If it's a higher defense， add it there， if it's not， go to the next one， right。

 if it's not go to the next one， eventually you either have a noll point or there's nothing next right or you found where you're going between。

Right。一。😡，But all of do so only your creatures will do damage。Okay。

 so your commander class is going to be five points here。Okay。

Oh goodness commander class is five points here， this copy paste is the worst here'm。

And the creature class there creature class。It's5 points and having add C does a deep copy and make sure we stay in the right order。

 five more points。So just having the class get you to points。

 having this actually work five more points right and then the last one is the attack function here。

 commander。好。Commander attack function actually does what it's supposed to do here right 20 points for this one here。

If it doesn't work， you can still get a lot of points right you get points just for having the class here points for having the class here if it sort of works。

 you get partial points and if it sort of works you get partial points again get started。

 get me something。working on it early we got two weeks to work on this one here linked objects are a little weird dealing with hey here my current one here is the next one is the next noll or knot gets to be a little bit all but that's why we're going to want practice in here so we get familiar with using pointers going to the next pointer here making sure it's not nu those sorts of things here Re logic itself is kind of stupid right hey check your strength check your defense see which one's greater those sorts of things so we need to be able to remove creatures you need to be able to add creatures。

the removed that's kind of implied that that will happen when you're fighting if your creature dies it gets from。

right。So we need a way to remove， there's no points for that because it's， you know。

 part of this attack function here has to go and remove creatures so that that's implied you'll have a way to remove a creature from a list here。

 okay？That makes sense so you can use singlely links。

 you can use double double links whichever way you like here。

 double links are nice because to remove it you know what comes before and after you already that's an option here so you're welcome to do that you're welcome to use a single link here so it says hey it has to have at least a next here。

You can do that one here right and if you want to add the previous in you can you're welcome to do more。

 but this is the minimum one here， right？All right cool that's all we got for today so we will come back next week right let's see let me double check what we're doing again here because I can never remember yes the midterm review so let me give you all just at it here we've got the other class open actually here let me pull up the midterm from then。

Go to the midterm here and I did post the quizzes right I tell you guys about that I didn't put a due date on them。

 you want to have looked at them before you take the midterm。

Right because the same kind of questions will be half the midterm here so it's 15 short answer questions and then three long answer questions ideally you can take it in an hour 15 minutes I don't care to watch you take a test I don't need to watch you take a test not everyone tests well at 330 in the afternoon right I particularly have my coffee slump where I start to get really tired at 330 it's a bad time for me so it's open book open notes open internet not open neighbor don't get on group chat please right this should be easy。

If it's not easy， you and I need to talk right this should be pretty easy for you here。

 so we pull up this last make and we'll going to preview it here。W。

So you agree to follow that integrity policy again that you did some research on this if you agree ahead of time you're less likely to cheat than at the end you say oh yeah I acknowledge I didn't cheat you're more likely going be like oh I cheat it what I do now crapab I'm just going say I didn't cheat so sure to get a three point for that and then some questions here again we'll go over these next week we do the midterm review itself here and then long answerw questions here we have three long answerw questions so one of them will be on recursive functions it'll be a different version of this but here's a recursive function question that does something so here's one example it'll be like this but with different words a different kind of recursive function and then another question on two dimensional vectors do something with a two dimensional vector and then the third question will be on writing a class and then using inheritance to override something here so those three questions ideally I aim for these to take about 10 minutes so that if it does take you 20 double the amount of time you still will be able to finish this all in an hour。

15。Sometimes I'm a little off my estimates here， but essentially the idea is I figure out how long it takes me to do it and then I triple it for you guys。

 so I think this is a three minute question for me。

Right that just for a scale here right this is not super long right it's got some names and attributes get methods it's got a constructor。

Sure and then we extended it here this is like 15 lines of code right there's not a whole lot happening here that's all okay。

So I'll export this out or I'll print it as a PDF actually it gets super long because they're all long answer questions but that'll be okay yeah。



![](img/c011374b440c6856ac8fdd77bf4f4ea3_22.png)

![](img/c011374b440c6856ac8fdd77bf4f4ea3_23.png)

Yep so it'll open 330 next Thursday and then it'll be do the following Tuesday by 330 so whenever you you can open it read it fall asleep you know come back to it have your shower aha moments and like you soft code that sort of thing here so let me go add that to files here and i'll go upload that one here for my desktop。

There 30 it'll open 330 next Thursday yep and we'll be due until 330 the following Tuesday。

 so untimed yep。Great， any questions？All， awesome， folks take care， I will see you Tuesday。



![](img/c011374b440c6856ac8fdd77bf4f4ea3_25.png)