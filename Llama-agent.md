## Llama Agent 

### Requred servers
- Tools server
- Embeddings server (optional - enables embeddings filtering of tool search_source results)

### Overview
Llama agent uses AI and tools to answer questions, change and add files and do everythin eles, which is provided by the tools.  
Llama agent is still in development, but could produce some results with intlligent models with tools support.  
Llama agent doesn't ask for permission for each change of a file. Use VS Code's Source Control view or github to review and rollback (if needed) the changes.  
Llama agent asks for permission for executing terminal command. However, if the setting Tool_permit_some_terminal_commands is enabled, it will stop asking for permissions for some commands, which are considered safe.
.

A terminal command is considered safe only if EVERY part of it is read-only. Chained commands (`ls; rm -rf .`, `ls && git status`, `pwd | grep x`), output redirection (`>`, `2>&1`, heredocs), command substitution (`$(...)`, backticks), environment assignments (`FOO=bar ls`) and writes hidden in arguments (`find . -delete`, `sort -o out.txt`, `git branch -D`, `git config user.name`) are always treated as modifying, so they always ask for permission. Interpreters (`node`, `python`, `npm`, ...) are treated as safe only for version queries like `node --version`. The reason for the verdict is shown in the permission dialog.

The tool run_terminal_command runs the command in a non-interactive shell (PowerShell on Windows) in the project root folder, without a TTY and without stdin. Interactive commands (git commit without -m, nano, less, npm create) will hang or fail - avoid them. The output is returned with its exit code and labelled stdout/stderr; it is cut in the middle when it is too long, so the head and the tail of the output are kept. A command that runs longer than tool_run_terminal_command_timeout seconds is killed, and the Stop button stops it too. Commands are never echoed into the Command Terminal - the command runs in a child process and its output is shown in the llama-vscode output channel.

Settings:
- tool_run_terminal_command_enabled - controls if the tool is enabled
- tool_run_terminal_command_timeout - how long (in seconds) a command may run before it is killed. Default 300 (minimum 5, maximum 3600)
- tool_run_terminal_command_max_chars - max number of chars of the output returned to the agent. Default 5000, limited by MAX_CHARS_TOOL_RETURN
- tool_permit_some_terminal_commands - do not ask for permission for commands, which are considered safe

### How to use it 
The best wey to prepare the environment for the agent is by selecting an Env (group of models). So, below is the standard workflow:
1. Select "Show Llama Agent" from llama-vscode menu or Ctrl+Shift+A to show Llama Agent. 
2. Click "Select Env" button and select env, which supports agent, for your needes. This will download the required models and start llama.cpp servers with them. For the external servers (like OpenRouter)   llama-vscode will ask for api key if needed.  
3. Write your request and send it with Enter or the "Send" button.  
4. During the agent loop you could also send prompt - enter a prompt and press Enter or click the second "Send" button (on the right side)

You could also use the agent only with tools model selected. In this case the tool search_source will use tools instead of chat server and filtering with embeddins server will be skipped. Tool search_source works without RAG indexing and without an embeddings server - it then searches the project files directly and ranks the fragments with BM25.

Optional
- You could add files to the context with the @ button or just by entering "@". 
- You could select a command (predefined prompt) by pressin "/". The commands could be added frim llama-vscdoe menu - Agent commands...
- Activating an agent (Ctrl+Shift+A or from llama-vscodd menu) adds the open file to the agent context
- You could select source code and activate the agent (Ctrl+Shift+A or from llama-vscodd menu) to attach the selected lines to the context
- You could choose the tools to be used from "Select Tools" button (on the right side of "New Chat" button). If you have installed and started MCP Servers in VS Code, their tools will be available for selection too. Don't forget to click the OK button after changing the tool selection.  
- View the selected tools model from the tool tip of the "Tools Model" button and select a new tools model by clicking it.  
- View the selected agent from the tool tip of the "Agent" button and select a new agent by clicking it

Click button "Deselect Env" (vislble if there is a selected env with agent model) to deselect the env and selected models and stop the servers, which were started by llama-vscode. 
Click button "Selected Models" to show details about the selected models



https://github.com/user-attachments/assets/dd9da21a-6f57-477d-a55c-e4ff60b1ecb8




