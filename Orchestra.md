## Orchestra

### What is orchestra
Orchestra is a group of models. The concept was introduced to make it easier for the users to prepare the environment for their needs. Selecting an orchestra with a given intent will make sure all needed servers are available.   
The metaphor is as follows:  
- Orchestra consists of musicians (models), who perform on instruments (our instruments are completion, chat, embeddings, tools).
- Musicians could perform live (locally) or remotely (from external server)
- Selecting an orchestra is asking the orchestra to come to the stage
- The user gives a piece of music (prompt) and the orchestra starts improvising. Better musicians create better improvisations. 

### How to use it
Select orchestra from "Orchestra" button of the Llama Agent or from llama-vscode menu. This will select the models inside an orchestra (and start the corresponding local servers)
Deselect orchestra from "Stop Orchestra" button of the Llama Agent or from llama-vscode menu. This deselect all models (and stops the locally running servers)
