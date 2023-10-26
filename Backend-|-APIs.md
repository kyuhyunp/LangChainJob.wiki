## Backend Workflow
![image](https://github.com/kyuhyunp/LangChainJob/assets/70357536/dfd2ab64-4d4b-47f6-b09d-6188028ca5ee)

After receiving a request from the frontend, the backend app calls gmail_loader to retrieve filtered emails from Gmail using the Gmail API for the specified week. Then, for each email, the app calls langchain_helper to use LangChain API to get information about the contact date, employer name, job title, and contact information. After collecting job information from every email, the app sends the data to frontend in json format.

## Gmail API
### Credentials
The gmail_loader asks the user to sign into their gmail account. Then, it saves the credentials in `token.pickle` so that in the future, the app remembers whether the user has signed in before. 

### Gmail Content
The gmail_loader uses a filter to retrieve easy-apply emails from LinkedIn that are from 'startDate' to 'endDate.' Then, for each email, the content contains the decoded body of the email plus the date from the email header.

## LangChain API
OpenAI's ChatGPT is only trained only using data up to September 2021. Also, it does not have access to any personal information. There are two approaches, [retrieval-augmented generation](https://python.langchain.com/docs/use_cases/question_answering/) and [agent](https://python.langchain.com/docs/modules/agents/), that address these problems.

### Retrieval QA

[Retrieval QA](https://python.langchain.com/docs/use_cases/question_answering/vector_db_qa) allows the user to provide an additional piece of text which the Large Language Model can be trained on. The app loads each email as document, splits it into texts, and stores them into the Chroma vectorstore. Then, the Retrieval QA, trained on the new texts, answers questions asked by the app.

### Serp API
Agent allows the LLM to choose a sequence of actions to take, using a specific set of defined tools. Our Agent uses the Serp API, which can utilize google search, to tap into up-to-date information such as the url of the company's address.

### Prompt Engineering
The only way to get the desired output from the Large Language Model is to write a precise prompt. 

For example, to retrieve the date in MM-DD-YYYY format, I had to write
```
f"What date did I apply ... in MM-DD-YYYY format?..."
```
Also, to get the answer in a direct non-sentence format, I had to write
```
"... Output just the direct single answer"
```

## Server Side Event
![image](https://github.com/kyuhyunp/LangChainJob/assets/70357536/fa7b1bbe-77ac-4b12-b446-144388d292af)

Only server can send messages to client. In our use case, we do not need bidirectional communication from server to client. There is a limitation on the maximum number of connections at once, so to support a lot of users, it might require a queue of requests or an alternative approach.

### Alternatives
There are a few alternatives to the server side event approach.
#### Short Polling
![image](https://github.com/kyuhyunp/LangChainJob/assets/70357536/0f9f32f0-e0c5-496e-9664-a04df33bd49b)

The client pings the server at some specific interval. However, the request back and forth is often wasteful.

#### Long Polling
![image](https://github.com/kyuhyunp/LangChainJob/assets/70357536/2b0c08d9-d1d4-4728-a70f-cd5d3b22db57)

The connection between the client and the server is persisted. However, the connection is not open for multiple messages from the server side. This can be problematic if the server needs to break up messages in multiple parts and send them in different batch.

#### Web Socket
![image](https://github.com/kyuhyunp/LangChainJob/assets/70357536/10d698d5-ca9f-44c1-b319-72d7afa84db0)

The web socket allows bidirectional communication between the client and the server. The requests are fast and light-weight. 
