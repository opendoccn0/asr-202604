# 【Deeplearning.AI】构建具备记忆能力的智能体-｜-Building-Memory-Aware-Agents-｜-吴恩达-｜-Andrew-Ng-p01-P01_为何AI智能体需要记忆--BV1oaQoBEEa1_p1-

In his lesson， well stop by defining what an AI agent actually is。

Then look at what happens when you interact with a stateless agent versus one， augmented with memory。

You will see why conversational history alone isn't enough。

 And what agent memory really means will wrap up by introducing the agent stack and a memory core。

 the architectural foundation that the rest of the course builds on。Let's dive in in this lesson。

 we're going to cover why AI agents need memory。 More specifically。

 we're going to get an overview of what an AI agent is。

 what we mean by Staless agent and memory augmented agent。

 And we're also going to get an overview of conversational history and going beyond conversational history。

 We'll finalize this lesson by looking at two key concepts。

 which are agent memory and what we mean by the agent memory core。😊，What is an AI agent。

 An AI agent is a computational entity that can perceive its environment through inputs。

 take action through tool use， and also has reasoning capabilities enabled by an LLM。

 And more importantly， an AI agent has some form of augmented memory。

 typicallyyp to allow it to store retrieve and apply knowledge across sessions and interactions。

 This is what we define as an AI agent。Generally， AI agents should be able to operate independently。

 act on behalf of the human with almost little to no feedback。 Ily。

 they are goal and objective bound。Now that we have an understanding of what an AI agent is。

 it's time for us to get a very clear understanding of the importances of memory for AI agents。

 we will do this by looking at how an AI agent would operate without memory。

 Typically you would have an AI agent embedded within an application and in this application a user would interact with the agent。

Typically， we can imagine a user asking for recommendations for restaurants around the area。

 We would refer to this as turn1。 This message would then be sent to the agent and the agent would generate a response ideally detecting the intent of the user reasoning about the message the user sent and using a bunch of tools to actually achieve the objective such as searching for location and getting restaurants around a location before finally providing an input to the user。

We can refer to this as interaction tos。Following subsequent terms。

 we would have the user interact again with the same agent to continue the conversation。

 We can refer to this as turn free。 When a user gets the recommendations from the agent。

 The user could possibly ask to book the first recommendation on the list。

B an Asiaia without memory would actually respond as shown on the screen。

 which would be it has no recollection of the conversation the user is referring to and would ask the user to please specify。

 We could refer to this as 1 4。 in this event， we can see that due to lack of memory。

 The agent is unable to complete the task that the user as specified。

We can refer to this as a multi turn interaction。But obviously， this is without memory。

Now we've seen what an AI agent with just perception。

 action and reasoning characteristics would operate like in a real life scenario。Essential。

 we would refer to this type of AI agent as a stateless agent。😊。

Let's talk more about what a stateless agent is。A stateless agent is one that can actually still perceive his environment through input and reason over its inputs and put his outputs back to the user。

 essentially powered by an LLM， and this feedback is very crucial。😊，But one thing is， with no memory。

 as we've seen， the AI agent doesn't retain or recall information beyond a single turn。

There are significant disadvantages to this。For example。

 the agent will not be able to complete a longer horizon task now this is a task where the agent is expected to run for several minutes to hours or even days。

 but without having information of previous interaction or steps taken。

 it would be very difficult to complete the task。The agent will also have no context awareness across sessions。

 meaning if a user was to interact with an agent and then leave and come back or start a new session。

 the information asked to the user would be lost and not transferred the cross session。

 More importantly， the agent would lack adaptation capabilities。

 which means any new information provided to the agent during an interaction would not be updated or used in subsequent interaction。

 stateless agent can actually have high operational costs。

 because to keep or at least augment continuity you would have to stuff a lot of information into the context window at every single turn。

There are more disadvantages， but these are the significant ones。Now。

 we've had an overview of stateless agent， which is an agent without memory。

 but we can move on and see what an AI agent with memory would look like。

 We're going to use a similar scenario as to the previous one， but let's start from turn free。

 turn1 and two in a memory augmented agent would have been stored in an external memory store such as a database。

😊，So when we start with the user interacting with the application and also the agent indirectly。

 we would have turned one and two within the memory of the agent。

What this means is when the user asks for some recommendations and also asks to then book the recommendation on the first on the list。

 the agent will respond appropriately， which is identify the restaurant on the first on the list and actually provide a reasonable output which would be asking the user or date and time with the book in like to be made for。

 we can refer to both turn1 and two and turn3 and4 as interaction history。

 and all of this will be stored in a database for all subsequent turns。

 essentially we have a memory augmented agent。Let's take a further deep dive into memory augmented agents and their advantages。

 just like stateless agents， they can perceive inputs and also reason over the inputs and produce output All of this will be powered by the LLM reasoning capabilities。

 but a more important thing here is， we have a database where information is stored and retrieve from。

There are many benefits to this， such as the agent being able to complete longer horizon tasks has subsequent context awareness and can actually adapt。

Let's go over the advantages in more detail。One of the key advantages is the ability for memory augmented agents to actually complete longer horizon tasks。

 mainly because they can reference previous interaction and contexts held in previous sessions。 Now。

 this leads to a sustained context awareness， which feels to the user that there is a continuous interaction had with the agent。

 Now， what we have ideally is an improved sense of efficiency and also reduce operational cost。

 This is because we reduce the amount of information we have to pass into the context window and only pass in one that are relevant to the interaction that have been stored in a external memory store。

😊，Finally， we'll have greater reliability in more to step workflow。

 This is mainly due to the fact that we can reference previous steps that we taken and also reference previous contexts。

 which makes all the subsequent steps more reliable in terms of successful outcomes。😊。

We're going to be exploring more of all of these advantages in future lessons。😊。

Memory augmented agents come in all shape and sizes。

 What we've seen might be a naive form of memory augmented agent。

 And there's what we mean Go from a stateless agent to one that can remember means storing interaction history within an external store。

 The key benefit of this with've touched on。 But the most important one is the continuation of interaction。

Essential， we're bringing continuity to an agent through the story of conversation or history or interaction。

 And this interactions are typically between the user or users or the agent or assistance。😊。

Interaction history， when is stored in an external store。

 can be referred to as conversational memory。 We're going to be looking more into different forms of memory。

 but conversational memory is one of the simplest form to understand。

 And one that interaction history lends itself to。😊。

An interaction is typically back and forth information between a user and an agent。

In conversational memory， we have very specific attributes。 We have a time stamp。

 which is when the interaction was taken。 We have the user an assistant message。

 and this will be stored in a database， in external memory。😊，Ideally。

 conversational memory will be time ordered， which means that when we return any conversational memory data。

 we are retrieving it ordered by time so we can see the sequence of actions and interactions taken。😊。

Let's see how this will look like in the context window of an LLM。

So an LLM would have a context window that can take a certain amount of tokens in the context window。

 we would place in the system prompts and instructions。 Now。

 interaction history will be retrieved as conversational memory where we'll put order more turn past interaction from the external store。

And then well place in the final user prompt。 This is a depiction of what the context window of an NLM with conversational memory would look like。

😊，But we actually need to go beyond us。 And there are several reasons as to why we need to move beyond conversational memory or just use an interaction history to create memory augmented agents。

 The first one is very simple。 conversation windows are actually finite。

 but the user relationships are not。 What we mean is that we can actually capture more relationships between users and the assistant by looking at conversation or other data associated with conversation。

 For example， information as to entities that are mentioned during an interaction。

 entities such as place， people and relationships to people。

 Not all valuable information are actually stored in a single conversation。😊。

We're going to have to move beyond conversation memory to actually extract useful information that we can use in cross session interaction。

😊，Agents need structured quetable knowledge， not just chat logs。

 data stored in conversation memory is just interaction history。

 but agents can operate within workflow where the steps taken in the workflow is actually useful information and also the outcomes。

 Now this is not conversation history or interaction history。

 Therefore we need to expand and go beyond conversational memory， which we will in future lessons。

Now that we've seen conversational memory， it's time to explore the distinct forms of agent memory you will be coming across。

The easy way to view agent memory or in two distinct form， which are short term and long term。

 let's look into short term memory。😊，Two common forms of short term memory are Sammanha Cash and work in memory。

Seymantic cache is essentially using a cacheching mechanisms that leverage vector search and previously received response from an inference provider to essentially use as response for similar queries in subsequent interaction。

While working in memory can be seen as the L L M context window and any session based memory。

 this is essentially seen as a scratch pad where the L L M can operate within。

 but is lost after an interaction or session。 These are all the different types of short term memory。

😊，For long term memory， we have three main forms such as procedural， semantic and episodic。

 Let's look at examples of these types of memory。For procedural memory。

 a common memory type we're going to be using in agents is workflow memory。

 This is where we store the steps in interaction that an agent must take to achieve a subsequent objective。

 And these steps could include the calling of tools and other processes。

 It's ideal to record the steps in a form of external memory。

 which can be referenced important in subsequent interaction as a form of experience for the agent to refer to。

 We call this workflow memory。😊，A good example of semantic memory is simply the knowledge base。

 which is any external knowledge that an agent needs to know to complete a task。

 this could be domain specific knowledge in regards to the domain that the agent operates within。😊。

Then conversation memory that we explored previously is known as a type of episodic memory。

 typically because we have the timestamp attributes on the information captured and we could reference this specific data using time。

Now we have a good understanding of different types of agent memory。

 It's time to understand what specifically is agent memory。

Agypt memory can be defined as the composition of system component with some architectural components as well in order to enable an agent to adapt and learn。

The system components that you will find in agent memory are typically embedded models， a database。

 and a large language model。 Idely， the combination of these system components。

 along with some control mechanisms and software harness。

 which is called will enable an agent to store， Re and recall information that allows it to adapt to interaction and learn。

😊，To understand agent memory， we can use your previous knowledge on retrieval augmented generation or rack。

We're going to see our wrap works very quickly and then bring that in and connect it to Egypt memory。

😊，Let's go over a typical rag pipeline。First， you would have a data source。

 which you will pass through a data processing pipeline。

 which will include the break down of the data object into subsequent chunks。

 This chunks are then passing into an embedded model where an numerical representation of the data object is created。

This numerical representation captures the semantics and context of the data object that was passed into the embedded model。

long with the embedded model and of a metadata， we can pass in all different data types into a single database for storage。

Now， we would have a user which will interact with an application by passing in a user query。

 which would then be vectorized by passing in the user query into the embedded model and generating a numerical representation of the user query。

 typicallyypically， the embedded model used to generate the embeddeddding for the user query would be the same we use during the ingestion pipeline。

Once we retrieved the semantically similar rows to the user query。

 we would pass this row into a reranking model。The results of the reran rows are then concatenated at the user query and passed into the LLM to ground the response of the LLM in domain specific data。

 Now， this is a typical rack pipeline。In order to make a connection to how rag relates to agent memory。

 we will be taking the following steps， we would have the typical ingestion process in the earlier portion of a ragG pipeline。

And we would also bring in our knowledge of an AI agent in the main characteristics which are the perception。

 memory， action and reason capabilities that we covered previously to make the connection of rack to agent memory what you would have is the abstractions or the memory types that we covered in previous slides as computationalal form within the database ideally。

 this will be tables within the database， So you'd have your semantic memory。

 your procedural memory or episodic memory which can be conversational memory as tables represented in a database。

😊，A memory manager could then be used to abstract away the methods and program used to read， write。

 updates and delete data from these tables， and our agent would have access to all of these capabilities by connecting a memory manager through tools and providing these as capabilities to the agent via memory。

And this is how we bring in our previous knowledge of rag and also the characteristics of an agent and different forms of memory into agent memory。

😊，Now， we're going to cover the term agent memory call in an agent system。

 There are three main components where memory is located or could be said to be located。

 This would be your large language model， which has parametric memory of all the data has been trained with。

 and also your embedded model， which has memory by which it could draw semantic and context information from when generated embedding。

 But also you have your database。 This is where you're going to see the most traffic of data within your agent system。

 This is where data is stored， Red and optimized as well。😊。

These are all the main system components associated with agent memory。

But the agent memory call would be your database。 This is where the most information and data would be stored and retrieve from in the entirety of your agent system。

Most of the data traffic we see in AI agents flow through an external memory which is baded by a database。



![](img/24871dabe39297e9489ab403998aabda_1.png)

An agent memory call can be defined as this primary infrastructure that will see the most data traffic within your agent system。

 It should be able to handle the storage of information。

 the retrieval and the optimization of information within the story itself。

 This is where we refer to the database as the aged memory call。

This is an important concept to take along with you， Fless course。



![](img/24871dabe39297e9489ab403998aabda_3.png)