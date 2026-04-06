# 【Deeplearning.AI】构建具备记忆能力的智能体-｜-Building-Memory-Aware-Agents-｜-吴恩达-｜-Andrew-Ng-p03-P03_构建记忆管理器--BV1oaQoBEEa1_p3-

In this lesson， you will build the memory infrastructure that powers everything else in this course。

 You will design persistent memory stores for different agent memory types。 Model。

 memory data for efficient retrieval and implement a memory manager that orchestrates how your agent reads。

 write and retrieves memory during execution。😊，All right， let's dive into the code。In this lesson。

 you're going to be constructing the memory manager。

What you cover this lesson is a good understanding of the agent stack。

 but also what we mean by when we refer to the memory layer and memory manager。

You also get an overview of memory operations， and will' also look into terms and terminologies such as memory engineering。

 memory units and context engineering。 Overall， we were to implementation of a memory manager and memory operations。

😊，The agent stack refers to a bunch of tools and technologies that work together to enable an AI agent to perform reliably and efficiently in production。

Theage stack typically makes up the layers you see on the screen， but for the purpose of this course。

 we're going to compress it into three main layers， the application layer。

 the data layer and the infrastructure layer， but again。

 because we're talking about AI agents and looking at things from an agent perspective。

 we can switch out the data layer for memory layer。Now。

 let's look at the memory layer in more detail。 It's typically the part of your agent stack that contains the memory core。

 which recovered covered in a previous lesson and also the memory manager。

The memory call and a memory manager work together to essentially create memory augmented agents that can handle continue tasks。

 operate on longer horizon tasks and adapt and learn to new information。😊。



![](img/78f72bbfb9113236df7ceac555b02139_1.png)

If we zoom in on a memory manager， we can understand a memory manager as an abstraction on the database where we have different control flows and control logic to read and write from memory stores we have in our database。



![](img/78f72bbfb9113236df7ceac555b02139_3.png)

We're going to see an implementation of this forever in this lesson。But before we go there。

 let's go over some common memory operations。The memory manager is going to hold abstractions which will contain methods that hold。

 create， read， update， and delete methods to memory stores within a database。

Now these memory stores are actually memory types that we covered before。

 so conversational knowledge base， workflow and summary will all have their allocated table within the database。

😊，Now each of these memory types we have a different type of storage requirement for conversational memory is going to be a relational SQL table。

 whereas for knowledge base and other memory types。

 we're going to be storing data in relational form。

 but we're going to have a data type that can hold vector embedded。😊，In each and every memory type。

 we're going to have the read and write operations。

 This is just to show you examples of methods you're going to have your memory manager。😊。

Now there are also update， delete， and create methods that you can implement as well。



![](img/78f72bbfb9113236df7ceac555b02139_5.png)

Another thing to cover is a classification of memory operation。

 This classification is dependent on how the memory operation is called。

 So where do went over what memory operations are， which are just create read。

 update delete operations on tables held within a database。😊。

But we can distinguish these operations into two forms， the first being deterministic。

 which means that we are executing the memory operations programmatically when we interact with an agent。

 these memory operations that are deterministic will be executed。

 regardless of any situations and will be executed based on a fixed schedule or predefined conditions。

The overclass is agent triggered， this is where the memory operations are provided to the agents's tools and the agentss can decide as to when and where to use this memory operations。

The triggering of these member operations is left at the discretion of the AI agent。

Another term you're going to come across in this course is memory unit。

 let's explain what memory unit is。And memory unit can be thought off as the smallest atomic unit representation of information or data held within a database that is used within an agent system。

With reducing an example of conversational memory unit where we have the timestamp。

 the role of the entity having a conversation and the content of the conversation itself。

 another example of a memory unit is a workflow memory unit。

 where you would have a role that have data type such as the content of the actual workflow。

 the type of the workflow， the timest and also a vector representation of some content of the workflow。

 The content of a workflow memory unit would typically be the steps and the outcome of the steps taken in the execution。

 You're going to hear more about workflow in later lessons。😊，Another key term is context engineering。

😊，Context engineering is a practice of cur specific content we want to pass into the context window。

 This means that we have data sources which can actually provide several information that will pass into our context window。

 But rather than stuff in all this information into the context window。

 we actually think very carefully about what context we pass in。😊。

The aim of context engineering is to maximize the value of each token within a context window。 Idely。

 we want a high signal to noise ratio for every token within a context window。

 This means that we'll be able to get the desired output and the desired outcome。

The last term you need to take with you is memory engineering。

 which is a discipline of actually building and maintaining systems of memory for an AI agent to enable it to adapt and actually learn。

😊，In memory engineering， you are responsible for the processes in operation that goes within a memory life cycle。

Now， let's look into what a memory life cycle is。And memory life cycle goes through several steps。

First you have a raw data source which goes for an ingestion pipeline and then is enriched。

 maybe using an embedded model on LLM for augmentation of information。

This is then stored in a database and also stored in different tables representing of a short term or long term memory。

Now we have the organization of Information， this will involve process such as indexing and mapping out relationships within information。

😊，Now we'll go into retrieving the information。A memory can be retrieved with different retrieval strategies。

 the common one are， text， or lexical， vector， craftivver， or hybrid。

 which is a combination of two or more different retrieval strategies。

When we retrieve information within a memory life cycle。

 this information which is memory is passed into the LLM。

The output from an LLM can also be used as memory。 It would go through steps such as serialization and augmentation when we enrich the output to be stored in a database。

 And then it goes within the cycle of storage， organization， retrieval and back into the LLM again。

 Now， this is a very simple overview of the memory life cycle。😊。

The memory life cycle enables a continuous learning cycle that an AI agent requires to address long or rising task。



![](img/78f72bbfb9113236df7ceac555b02139_7.png)

Memory engineering might be a new term that you've just come across。

 but is a combination of existing disciplines and takes the practice and principles from these disciplines to enable the efficient implementation of memory operations within AI agents。

For example， database engineering within memory engineering will leverage principles such as asset transactions。

 persistent storage， and having an understanding of store architecture that we can utilize within memory engineering。

Agent engineering also comes into play here as we build an AI agent。

 we do require an understanding of our engineer as agent and when and where to port memory operations。

Machine learning engineering is also required in memory engineering。

This is due to the fact that we might actually fine tune some of these embedded models or even some smaller language models。

 typicaly process such as model versioning， reranking pipelines and continual learning actually come into play within memory engineering。

Lastly， information retrieval， which is a discipline as is concerned with implementing retrieval strategies and optimizing retrieval strategies。

 is essentially utilizing memory engineering when we're implementing vector indexes or any other index strategies you want to utilize for the efficient retrieval of data from a database。

😊，These essentially are the disciplines involved in me engineering。 As you can see。

 there is nothing new here， just an intersection of existing disciplines。

Now we are going into memoryware agents， and this is an important part of this course as we are moving away from memory augmented agent into memory aware agent and it' always good to understand the difference。

We started off with naive implementation of a memory augmented agent that just had conversational memory。

 which means he only had interaction history。And this allowed us to add an explicit memory type allocation to our AI agent。

By adding an explicit memory type or allocation to our AI agent。

 we're able to move into a fully memory augmented agent。

 This means we have an agent that can retrieve information from different memory stores。

 such as the conversational memory， workflow memory。

 toolbox memory and other forms of agent memory within our database。😊，But we can take things further。

 We can make our AI agent memory aware by taking a few step。

 The first one is giving the AI agent an awareness of the memory stores via the system prompt。

 The second is given memory operations as tools to the AI agent so that the AI agents could store。

 retrieve， read and forget memory at its own discretion。😊。

The next step is giving an AI agent ability to reason through memory lifecycl。

 and the final step to move into a memory aware agent is by segmenting the context window into portions or partitions allocated for specific memory types。

 which we will see in all the implementation steps in this lesson。😊。



![](img/78f72bbfb9113236df7ceac555b02139_9.png)

In this section， we're going to be setting up all key system components such as a database。

 the embedded models， and a vector store that we require to implement a memory aware AI agent。

We are going to start with setting up our database。

 we're going to load environment variables so we have access to all the API keys within our environment。

 then we'll set up our Oracle AI database， create a connection to the database and passing in the right parameters and then confirm we have an active connection by seeing a banner of the database once you execute a cell you should be able to see an output it will go through a confirmation of steps to successfully connected a database and then you should be able to see the banner confirming which Oracle AI database version you're using we're using Oracle AI database 26 AI for this lesson。

The second key component will be setting up is our embedded model。

Well be getting our embedded model from Hogging face。

 specifically using the Hogging face integration within a Lang chain library。

Well be using the Census transformformers library and accessing the paraphrase MPNe base version 2 When this set is executed。

 you're going to have an embedded model on your local machine。Next。

 we're going to set up the database tables， which are key system components we need for our agent memory and memory aware AI agent。

We're going to set up namesings for the tables that represent different forms of agent memory we covered previously。

For example， for conversational memory， we're going to have the conversational table that'll be identified by the text conversational memory。

😊，For knowledge based table， we're going to have semantic memory and so on and so forth。

Allder tables names are stored in a list and assigned to the variable or tables。

 or iterate for the content of all tables and drop a table if it exists as we are running this specific lesson from scratch。

And lastly， we commit the database transaction。😊，Once you run the cell。

 you should be able to see an output that the table should not exist because we're running this for the first time。

Now that we've actually created our memory stores。 Next step is for us to create the actual conversation or history table。

 This will be done by specifying a function called createre conversation or history table that will take our connection and a table name as arguments。

 Again， we will drop any tables if it exist because we want to ensure we're starting with a fresh table and then we'll run a SQL statement to actually create the table with the right attributes we expect for the rows within the table。

😊，Notably， for a conversational memory unit， we want to capture the content， the role。

 the times stamp。 Those are what we covered in the lesson earlier。😊。

But additional metadata can be captured， such as the actualgile metadata associated with the conversational memory unit。

 the created at， which was different to the times stamp the conversational memory unit is captured。😊。

We also have a summary ID， which will be explained in later sections of this course。

Now that we have a SQL statement， we can execute the SQL statement by committing the transaction later on。

To ensure that we can conduct faster lookup， we're going to create indexes on the F ID and on the timestamp attributes。

This will ensure that travering through roles within our conversation memory table doesn't take a lot of time and is done efficiently。

Next， we are going to quarter the functions to create the table。

We're also going to create a tool log table， which is going to be imported from the helper module。

 This takes the same steps as a conversational history table to create the table within the Oracle AI database。

Now we just quote a create conversation or history table。Pass in the database connection earlier。

 along with the names specified earlier on in the code in sections。

We do the same for the tool log history table as well。

By calling the create two log table we've imported from the helper module。Once this cell is executed。

 you should be able to see a message shown that the conversational memory and tug memory table were created successfully with indexes。

😊，Now that we've created our SQL table for conversational memory and tool log is time to create SQL tables that can handle vector data。

😊，For this part， we're going to be using the Oracle database integration in the Langchin library。

Specifically， we're going to import the Oracle VS module that allows us to create indexes and actually create tables that can handle vector data within Oracle AI database。

Will also be specifying their distance strategy to measure the distance between two or more vectors。

We also input the ability to conduct hybrid search within the Langchain or coded database integration。

In order to create our vector stores， we're going to have a class to abstract what the methods and the vector stores we refer to this as a store manager。

This store manager is going to create all our vector stores。

 Let's take a look at the specific functions and methods that are called to create the vector stores。

For knowledge base， which is semantic memory， we're going to initialize a vector store using the Oracle vector store Lang chaining integration。

 We're going to specify the client， which is our database connection。😊，The embedding function。

 which is going to use the emdding model we initialize earlier alongside the table names we specified。

 and lastly， we specified the distant strategy， which in this case is going to be cosine。

This is a mathematical operation we use to measure the distance between two or more vectors in a high dimensional space。

We're going to conduct the step for each of the forms of memory we want our AI agent to have。

Specifically， we do this for knowledge base， which is semantic memory。 We do this for workflow。

 which is workflow memory。 We do this for tool box， which is tool box memory。😊，Entity。

 which is entity memory and summary， which is summary memory。

The store manager will also contain methods to retrieve the actual memory stores themselves for each of the memory tabs we initialize。

 well be able to retrieve objects of these memory stores and perform operations on them。😊，Lastly。

 for knowledge base itself will set up a hybrid search capability to enable the utilization of multiple retrieval strategies to retrieve information from knowledge base。

Make sure you run the cell。Next， we create an instance of the store management class we specified earlier。

for this instance， we're going to pass in the database connection as a client。

 The embedding function is the embedding model we initialized earlier， but also。

 we passed in the table names we specified initially。😊，Alongside the distance function。

 which we mentioned was going to be cosine and the conversational table and tool log names。

When you run a cell。You should have your memory stores and vector stores created。In the next step。

 we can get instances of our memory stores and allocate them to variables within our development environment by using the get specific memory store function with specified within the store manager。

😊，Lastly， to ensure efficient retrieval of information from a database。

 you should always create an index。An index is a data structure that enables the retrieval of information from a database without scanning all the items of the database。

We'll be creating an index for all vector stores that we've created by using the function。

 save C index， inputed from the help profile。 We'll be able to create an index for each of the memory types we've specified for our vector stores。

😊，Once the star is executed， you should get an output message specifying that all vector indexes have been created。

Now we're moving on to part two where we create an instance of our memory manager。 Remember。

 a memory manager abstracts all the operations that we utilize to read and write information from the database。

😊，We're going to import the memory manager from our help profile。

 The memory manager is going to take in the connection to our database and needs to be aware of all the tables that we require access to。

Now is's time to utilize the memory manager。The best way to utilize a memory manager is actually team just data into it and retrieve data from it。

 remember these are the read write operations that were highlighted in this section。

 we'll get to utilize the memory manager we instantiated in the previous cell。😊。

In order to utilize the memory manager we have to write data into it and read data from it。

 and the data we're going to utilize is archive papers retrieveed from Hogging face using a load dataset method。

😊，In order to ensure the data retrieved follows a certain format。

 the following cell extracts the key information required from each paper and data point from the loader data。

 specifically we extract the title， abstract， subject and submission date of each data point from the data。

We then concatenate all of this data and pass it into a text variable。😊。

And use our memory manager to write a knowledge base。

 which is our agent's semantic memory and put in the text into the text argument and the metadata will take in the subsequent allocated attributes as specified in these cells。

😊，Right into the knowledge base does some operations。 Firstly， this text data。

 a vector representation of this， is created within a knowledge base which enables semantic search against roles within our semantic summary table。

😊，The metadata are also held within the semantic summary table。

 So each row has the metadata and the vector representation。

In order to complete the overview of the memory manager and its operation。

 we're going to read from the knowledge based memory。😊。

We're going to use the memory manager and specifically read from knowledge based function to retrieve a specific role that matches this query。

 Remember， each row within our semantic memory table actually contains a vector representation of the text。

 We expect rows returned back to be semantically similar to the word space exploration。😊。



![](img/78f72bbfb9113236df7ceac555b02139_11.png)

When you execute this cell， what you're going to see are some information that specifies what type of memory we are reading from。

 which is the knowledge based memory， what the memory is which contains information as to the content of this memory and how we should be queried and also a specification of how information within this memory should be utilized。

 This is specifically for the LLM。 Remember， we are building memory aware agent。

 That means that this agents are actually aware of the memory types that they have and how to utilize it。

😊，But， notably。The passages that are semantically similar to the query passed in。

 or these specific passages returned from the query。

 This essentially is a semantic memory for AI agent that contains existing knowledge base of a specific domain which is space exploration。

Great job on completing a coding session in where we got to see how a memory manager can be implemented and how it operates。

😊。