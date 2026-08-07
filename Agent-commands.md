## Agent commands

### What are agent commands
There are two types of agent commands:  

#### Prompt commands
Prompt commands send prompt to the agent (no prompt to the agent: false). They are a way to reuse often used prompts. They could be used to describe complex workflows or for simple instructions. If scripts are used, they should return the prompt, which will be sent to the agent. Skills are logically prompt commands and in the future versions they will be considered as agent prompt commands (but not yet).

#### Script commands
Script commands do not send prompt to the agent (no prompt to the agent: true, is script: true). They are actions within llama-vscode and could automate some tasks. For example select models, agents, change settings, etc.. The content of the command is intepreted as a [script](https://github.com/ggml-org/llama.vscode/wiki/Scripts) and is executed. All script files with suffix .lvs in the scripts_folder are considered as agent script commands and are shown on entering "/" in the agent prompt field.

Agent commands are stored in setting agent_commands and llama-vscode menu item "Agent commands..." could be used to manage them.  
The command prompt could contain terminal commands in format !'<terminal_command>' (as in claude code.). The command prompt is preprocessed and the terminal commands are executed and replaced with the the result of the execution. Example: !'pwd' will be replaced with the the current directory.

The prompt field of the command could be a path to a file. Before executing the command, the file is read and the content is used as the prompt field value. The file cold contain a prompt or a script.

### How to use them
Prerequisite for prompt commands: tools model is selected  
You could create agent commands from llama-vscode menu item "Agent commands..."\"Add agent command...". For creating a command with longer prompts you could export an existing command with "Agent commands..."\"Export agent command..." in a .json file, change the name and the prompt in the file and then import the new command with "Agent commands..."\"Import agent command...". 

In agent prompt text area press "/" - the available agent commands will be shown and could be selected. When selected, the command name is replaced with the longer prompt for this command and is sent to the AI model.  
Example:  
1. Select several lines of source code
2. Press Ctrl+Shift+A (or right click and select "llama-vscode: Show Llama Agent") - this will attach the selected lines to the prompt
3. Inside the agent prompt press "/" and select "explain"
The agent will explain the selected code.