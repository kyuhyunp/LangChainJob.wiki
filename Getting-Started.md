
# Set Up
After cloning the code and going into the Backend directory, follow below steps to use virtual environment. 

1) Initialize virtual environement with (`python3 -m venv env`)https://github.com/kyuhyunp/LangChainJob/wiki/_new
2) Activate virtual environment with (`source env/bin/activate`)
3) Install dependencies with (`pip install {dependency_name}`)
4) Deactivate virtual environment with (`deactivate`)

## Backend
### Setting up Flask
1) `export FLASK_APP=server.py`
2) `flask run`
3) Navigate to localhost:5000


### Gmail API
https://developers.google.com/gmail/api/reference/rest

#### Python Quick Start
Follow the instructions from [here](https://developers.google.com/gmail/api/quickstart/python)

## FrontEnd
```
npx create-react-app my-app
cd my-app
cd src
rm -f *
cd ..
```



```
npm start
```


## List of Dependencies
- langchain
- pysqlite3
- pypdf
- openai
- chromadb
- pysqlite3-binary
- tiktoken
- google-search-results
- google-api-python-client
- google-auth-httplib2
- google-auth-oauthlib
- beautifulsoup4
- lxml
- flask
- flask-cors

## Getting API Keys
Make sure you do not leak these keys
### OpenAI
https://platform.openai.com/account/api-keys

### SerpAPI
https://serpapi.com/users/sign_in

# Helpful commands
## pip
- Install using pip (`pip install`)
- Upgrade pip (`pip install --upgrade pip`)
- See version of installed item (`pip show {installed}`)

# Possible Issues and Solutions
## Upgrade to Python 3.10 and SQLite > 3.35
To use ChromaDB, upgrading to latest version of python 3.10 is essential. 

https://docs.trychroma.com/troubleshooting#sqlite

If there is a following error after upgrading python to version 3.10, follow the below solution
```
ModuleNotFoundError: No module named 'apt_pkg'
```

### Solution
Removing the alternative I had added to point python3 to python3.10
```
sudo update-alternatives --remove-all python3
```
Fixing the symlink to point at 3.10
```
sudo ln -sf /usr/bin/python3.10 /usr/bin/python3
```
symlink is simply a shortcut to another file.


Installing virtual environment for python 3.10
```
sudo apt-get install python3.10-dev python3.10-venv
```


