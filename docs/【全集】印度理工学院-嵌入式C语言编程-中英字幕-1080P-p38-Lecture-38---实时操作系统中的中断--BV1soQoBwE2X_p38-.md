# 【全集】印度理工学院-嵌入式C语言编程-中英字幕-1080P-p38-Lecture-38---实时操作系统中的中断--BV1soQoBwE2X_p38-

![](img/9a8bfd1b6cb1fa6efbd7ba5fdafed43a_0.png)

![](img/9a8bfd1b6cb1fa6efbd7ba5fdafed43a_1.png)

Okay， so now we have seen various different mechanisms that can be used in order to actually activate the。

Tasks that are there primarily the either the timer or the task itself requesting sleep right or maybe they are waiting for access to a particular shared resource。

Interrupts also play an important role in how。Real time operating systems basically respond to external stimuli。

So we already know what interrupts are and interrupt can be generated primarily through external sources right so it could either be a button press or it could be a timer or it could be some other kind of event that is happening which basically gets registered。

 it could be data coming in on a network card， it gets registered as part of the CPU interrupt processing system。

And it basically invokes something called an interrupt service routine now how does that interrupt service routine get registered that is something which we need to connect up in the interrupt vector table right the interrupt vectors are basically the pointers saying okay。

 these are the functions that get executed depending on each of the different interrupts that we have。

Now。There are certain general guidelines the first and foremost being an interrupt must not be long running an interrupt service routine must not be long running right the moment I get an interrupt I should be able to service it or run the code in the interrupt service routine as quickly as possible。

I want it to be as brief and quick as possible， but what if it actually requires you to take a large amount of data。

 do some processing， make some decisions and then based on that do something else you don't want to put all of that into the ISR。

Instead， what you can do is you delegate the work to a task， a background task。

 something else that can actually work。What that means is I can now use the interrupt service routine to just pass a message to a task and then the ISR exit why is that good Because now the ISR is now free I don't have a possibility of an interrupt inside and interrupt or the interrupt sort of you know blocking everything else because it's of extremely high priority and so on I have handled the interrupt I have cleared it and now the background task can basically take the data and do something useful with it right so this is generally something called deferred interrupt handling the ISR handles the interrupt but the actual work is deferred or postponed。

To a separate task。There are multiple ways in which we can do this one of the。

Methods would be using semaphos right where what we do is in the。ISR。I give a sepho。Right。

And in fact， there are sort of you know specific functionality which allows us to give a Mpho from an ISR。

which sort of make sure that the ISR has access to the sepho and therefore has the ability to give it in the first place if the ISR in turn had to sort of take the sepho and wait for it in some way that would be a bit of a problem right so this giving from the IR basically is sort of a guaranteed it is a one way。

Approach where the IR is allowed to give access to a certain resource or you know give it is essentially sort of passing on something to this task score here which can in turn wait for that semapho it basically sits here waiting for the semapho take to succeed and the moment it succeeds it actually performs the deferred processing。

Right。Another way would be you know， just get the data and pass it on in a queue。

This does involve a little bit more work because the getting the data itself might be something that actually takes time。

 but if its not and it is just a question of maybe reading a value from an A2D converter or from a network card or from a U and just passing it。

You know， sending it into the queue from the IR， right？

The task can in turn just wait for Q receive and as soon as there is some data sitting in there， yes。

 process the data。Do all the slow computation out there。So。

Both of these as you can imagine are sort of mechanisms that we have just talked about synchronization as well as communication that can be used effectively what we are saying is the ISR by itself is doing something very simple。

 it handles the ISR it handles the interrupt it clears the interrupt and says okay you know things are going back to normal but it also alerts some other task that look there's work for you to do and posting the information here please pick it up from this queue or you know take the semapho and do something useful with it。

Okay。And a third approach， which is once again related to the idea of communication between tasks is there is explicitly something called a notification。

so a notification is something simpler than a queue in a queue。

 we actually have data being transferred whereas a notification is just sort of you know a signal saying hey。

 something happened。An event happened right and in this case， basically the task waits for that。

Notification and any time the notification。Com。It performs deferred processing mean presumably whatever data that was required has already been saved somewhere in some kind of shared memory or global variable such that this my task function can actually access it and do something with it but the actual communication between the ISR and my task is now reduced to a simple notification。

In some sense， its a form of communication if you think about it。

 semaphoes and cues are also a form of communication。

It's just about how much complexity is involved in each of these cases and complexity meaning that how many clock cycles are going to be taken to actually execute the code corresponding to this。

So because of that is why we have multiple different mechanisms for doing all of these different approaches。

All right， so finally what we are going to do is look at a small example， right？

What Im going to do is show you the code which basically implements some kind of a complex task and the idea is to sort of think about you know if you were to design a larger system。

 how would you go about using an art in order to actually break it up into different tasks each of which has a specific responsibility。

And those different tasks need to sort of you know communicate or balance between each other in order to get the overall work done。

So the task that we are going to look at will be that well have a sensor task that basically simulates reading a sensor value and pushing the data into a queue。

There is going to be a processing task that accesses data from the queue and processes it。

But it doesn' not do it every time there is data sitting in the queue right the processing task in turn waits for an external event。

Let's say that we are looking for a button press。And only when there is a button press that is actually going to happen will the processing task actually wake up and performance work。

And。Something that we have not discussed over here but can also be done is that there are certain issues related to memory allocation and so on in an arts and an arts provides you with custom functionality for that right which basically allow you to decide where different variables get mapped and how much memory is available in the system and so on can also be identified as some function calls within the arts itself so what I'm going to do now is just look at what a code for an example like this this is a completely artificial example but you can sort of related to potential you know real life scenarios and see how you know accessing data from a sensor。

Collecting it into a queue or a buffer and then processing it as in when certain events happen could be implemented with the support of an art。

So the code for this entire system looks something like this。Right， you can。

Imagine that you know there are a lot more header files over here there is a task header file。

 there's a queue， there is a sepho， theres a timer， right？And apart from that。

 we also have certain things which we are still using the， you know。

 loop and setup kind of structure。 It could have been written using the main function in the。

regular C program， but since we are using the we know we are sticking with this。

You can see that there are a few global variables that are defined over here right the Q for example is a global variable。

 the semapho that is going to be used for communicating between two tasks is also global and there is a timer which is a global。

There are some macros that are basically parameters right one of them is the Q length， which is5。

 the stack size is something related to the。Memory management in the system again something that we have not really looked at in detail。

 but there are functions in there that allow you to you know have different kinds of memory allocation dynamic allocation as required at run。

Okay， so what does the overall system look like， right？

In the setup you can see that we first start the main routine we attach and interrupt okay so what does this attach interrupt do it's once again something provided as part of the Arduino libraries and in this case what we are saying is I have a push button。

I am connecting it on one side to pin number  two of the Arduino and on the other side to the ground pin。

Okay。every time I push this button， I can sort of what is going to happen is that this pin2 is going to get pulled down to ground。

Okay。And so what we say is the falling。Edge of that transition， that is to say when。

This signal gets pulled down to ground。is when the interrupt is going to be triggered。

 so this digital pin to interrupt basically says that register and interrupt handler for this pin pin number two。

Falling edge that is to say when it goes from 1 to0 right which in turn means of course that you know by default this pin2 should have been pulled up to ground right otherwise if we did not have a pull up over here it would mean by default that I dont know what the status is it high or low right but if I do have a pull up then every time I push this button。

I should see that this value goes down to ground and if I release the button。

 I should find that the value goes back up to VtD or whatever is the digital voltage supply。

And what this function attach interrupt says is whenever does an interrupt on pin number two。

 call V IR handler。What is V IR handler， it's one of the functions that we have written and we will look at that in a moment。

We also create a queue with。Q length which was defined as5 over here。Integers as the capacity。

Okay and of course you know generally good practice while writing any program you should always check the return state of every function call right in other words if the queue could not be created you should actually sort of catch that as an error and respond to it right very often we tend not to catch or not to look for all such errors and that is not good programming practice this is just you know simple and clean which basically it says first try to create the queue and if it failed then immediately get out of this function you have to stop you can't really do anything。

In this case， this is not quite correct， it says return 1。But setup is of type wide。

 so return one does not really make sense in this context。

 but okay let's it should just be a return over here。Similarly， create the semaphore right。

 I'm creating a binary semapho， which basically says either I。Take or I don't take。

 I don't have account， I don't keep increasing it up to account。

 so I don't have to specify the number of possible entries in the Sepho。

Then I create the tasks right there is a sensor task which we will look at in a moment and there is a processing task and finally I start the scheduler。

Now the interesting thing is in a lot of programs， you will actually find that embedded programs。

 you will find that there is some comment out here with for or a while one loop saying the program should never reach here。

Right。Well， that's a fact the program should never reach here because once the scheduler starts。

 it is itself supposed to be an infinite loop， it is never supposed to come out and come through to the end over here。

And similarly， you will also have a return， it should not be a return0 like I said， you know。

 that' is actually a mistake this function is of type Y， it should just be a return。

right but that's okay we are just ignoring that for now both of these should never get encountered in practice but it is common to actually see this in embedded code right and in fact sometimes you will even have a print or some kind of an error message print over here which says actually print something if you get to this point okay now。

The utility of that is debatable because。You should never hit there and hit this point and if you do then it's unlikely that your U or console or whatever it is is actually functional either。

 but it is more a sort of you know safe practice just to put it in there。All right。

 so now let's look at the tasks that we have created as we know we have two tasks。

 a sensor task and the processing task。What the sensor task is going to do is basically simulate reading from a sensor。

 just generate some random data， right print it out over here and send the data into a queue。Okay。

 so that's all it just does that every one second and then it goes back to sleep for one second。

 Okay so the sensor task is going to read。Generate some random data once every second and try towrite that out into a cube。

What about the processing task？the processing task， interestingly enough。

 it first waits for a semapho right it doesnt just。Pry to receive data from the queue。Okay。

Now this has an interesting impact basically what it says is where is the semapho coming from I dont know yet Ill have to look into that if I did not wait for the semapho what I would do is any time that data has been written into the queue I would process it。

And in this case， just you print out processing task and print the value that got processed。

But because I am waiting for a semapho。As you can see in the comment above here。

 I am actually waiting for the IR to tell me go ahead and process。

So the Semapho intern is coming from the ISR handler。

And what it says is that whenever the ISR is invoked。

 it' is just going to give the sepho from the IR。Okay。

This port yield from IR and so on is just standard code which is required to handle the scenario where higher priority tasks could come in。

 what is important or here is the XM4 give。So what the ISR does is it basically gives the signal。

It is an artificial you know example that we are creating over here you did not really need this。

 but you could have but what this allows us to do is model for example a place where sensor data comes in。

 I don't always process it until some condition has been satisfied。

In this case what is the condition the ISR got invoked how is the ISR going to get invoked when I push the button？

Okay， so let's start running this right and what you can see is I start running it and it basically says sensor task it has started reading。

And you can see that， you know， it render up to this point and now it's basically stopped。Okay。

 it was supposed to be writing something once every second。

 but what has happened is the queue filled up。because the queue had a size of  five。😊。

And the queue filled up， which means that the sensor task has actually blocked because it cannot write into the queue。

The processing task has never。Got a chance to run because it's still waiting for the sama4。

How do I give it the M4？Click the button and you can see that the moment I click the button。

 it basically runs through and processes all the data that arere sitting in the queue。

Now you might wonder， okay， you said the Q size was 5 but it has six values that' is typically because there is one last value which is ready。

 but is not yet written into the queue but is just sitting over there waiting to be written as soon as space freezes up in the queue。

Okay。So once again it blocks after getting another five values right once again I press the button it immediately processes all five of them but now you can see that if I press the button you know more often it will process the data as and when they are presseding over there in other words the IR is waking things up and you know getting things ready for me as and when needed but if I wait。

Allow the queue to fill up。At one shot， it will process all of those once again after that。Okay。

 so the purpose of this example was to show you how you could maybe construct a larger system involving sensors。

 processing interrupts。And tie them all together by using the facilities provided by an art。Right。

This works on the Arduino using the Arduino Ris free Arts library。

 but pretty much exactly the same code with probably minimal changes should also work on an STm 32 where you have got the free Arts libraries port onto it。

Or some other arm processor。And that essentially is the power of the OS by providing a neutral or common set of programming interfaces As。

 it allows you to write code in such a way that you can stop worrying about which processor or which kind of system you are actually working with and write code at a higher level of abstraction。



![](img/9a8bfd1b6cb1fa6efbd7ba5fdafed43a_3.png)

![](img/9a8bfd1b6cb1fa6efbd7ba5fdafed43a_4.png)