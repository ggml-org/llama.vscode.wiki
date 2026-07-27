## Agent commands

### What are agent commands
Agent commands are a way to reuse often used prompts. They could be used to describe complex workflows or for simple instructions.   
Agent commands are stored in setting agent_commands and llama-vscode menu item "Agent commands..." could be used to manage them.
The command prompt could contain terminal commands in format !'<terminal_command>' (as in claude code.). The command prompt is preprocessed and the terminal commands are executed and replaced with the the result of the execution. Example: !'pwd' will be replaced with the the current directory.

### How to use them
Prerequisite: tools model is selected.
You could create agent commands from llama-vscode menu item "Agent commands..."\"Add agent command...". For creating a command with longer prompts you could export an existing command with "Agent commands..."\"Export agent command..." in a .json file, change the name and the prompt in the file and then import the new command with "Agent commands..."\"Import agent command...". 

In agent prompt text area press "/" - the available agent commands will be shown and could be selected. When selected, the command name is replaced with the longer prompt for this command and is sent to the AI model.  
Example:  
1. Select several lines of source code
2. Press Ctrl+Shift+A (or right click and select "llama-vscode: Show Llama Agent") - this will attach the selected lines to the prompt
3. Inside the agent prompt press "/" and select "explain"
The agent will explain the selected code.