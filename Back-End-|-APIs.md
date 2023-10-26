## Back End Workflow
![image](https://github.com/kyuhyunp/LangChainJob/assets/70357536/246c4db1-7dbc-46fe-abf5-e08295a2c9d3)

After receiving a request from the Front End, the Back End app calls gmail_loader to retrieve filtered emails from Gmail using the Gmail API for the specified week. Then, for each email, the app calls langchain_helper to use LangChain API to get information about the contact date, employer name, job title, and contact information. After collecting job information from every email, the app sends the data to Front End in json format.

## Gmail API
### Credentials

### Gmail Content

## LangChain API

### Retrieval QA

### Serp API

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

### Alternatives
There are a few alternatives to the server side event approach.
#### Short Polling
#### Long Polling
#### Web Socket
