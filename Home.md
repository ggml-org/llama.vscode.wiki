## Version 0.0.84 is released (23.12.2026)
### What is new
- Fix opening multiple terminals (Mark model server terminals as transient) (kkki)
- fix: keep saved API key when canceling an edit (dk, cooldk)
- fix: insert $ sequences literally in single-placeholder prompts (Alex Castillo González)
- fix: discard single-line FIM suffix echoes before trailing whitespace (Kim Fung)
-  fix: send model in the FIM warm-up request (pcbeingused33)
- fix: keep CRLF line endings and BOM when editing (pcbeingused33)
- fix: mark response part reported only after reporting parsed tool call (pcbeingused33)
- Stop repeated edit_file calls against a missing file (abewickham)
- Return provider errors from streamed agent completions (Chorispora)
- Attach one audio (.wav or .mp3)  file as context in the Agent view (darco89)
- OpanAI compatible providers added - OpenLux, Hopcotch, WorldRouter, Scrokroad, Fluence, Moonshot AI, Guts Verse, Kunavo


## Version 0.0.83 is released (18.12.2026)
### What is new
- Fix duplicate llama.cpp terminals ([#297](https://github.com/ggml-org/llama.vscode/issues/297))



## Version 0.0.82 is released (15.12.2026)
### What is new
- Add predefined model DeepSeek V4.1 Flash 1214
- Add a menu item (shortcut) in the agent chat view menu, which opens on clicking button "...". This menu item is "Add tools model from OpenAI compatible provider...".
- Match end-of-line patterns in CRLF files in regex_search (Chorispora)
- fix(agent): keep tool_calls paired with tool results when summarizing history (Alex Castillo González)
- Preserve split UTF-8 characters in streamed chat and agent responses (Chorispora)
- OpenAI compatible provider added - Infer

## Version 0.0.81 is released (14.12.2026)
### What is new
- fix: guard FIM repetition checks at end of file ([#277](https://github.com/ggml-org/llama.vscode/issues/277)) (Alex Castillo González)
- Fix agent compaction budgeting during tool iterations ([#281](https://github.com/ggml-org/llama.vscode/issues/281)) (abewickham)
- Keep the final answer out of tool logs ([#282](https://github.com/ggml-org/llama.vscode/issues/282)) (Gotinha)
- OpenAI compatible providers added - bf16, Lunomi, airub, Nodecode, Atlara, Straitly, Impact Relay, AtmoRouter, Morse 

## Version 0.0.80 is released (30.11.2026)
- Agent command editor extended with a configuration for model, agent, and tools.
- Prompts and queries may contain `{{variable}}` placeholders which are replaced before the prompt is sent: `{{today}}` (current date, `YYYY-MM-DD`), `{{now}}` (date and time), `{{time}}`, `{{weekday}}`, `{{iso_datetime}}` (UTC), `{{unix_time}}`, `{{year}}`, `{{month}}`, `{{day}}`, `{{workspace_folder}}`, `{{workspace_name}}`, `{{git_branch}}`, `{{platform}}`, `{{language}}`, `{{agent_command}}`, `{{session_id}}`, `{{auto_memory_folder}}`, `{{user}}`, `{{home_folder}}`. Dates are local time; use `{{iso_datetime}}` when a machine parses the value. Unknown names are left as they are, `\{{` escapes a placeholder. Disable with setting `prompt_variables_enabled`.
- OpenAI compatible providers added - AIGROW, Lazu, Onomeo, TeamoRouter, MartLLM (renamed from UberLLM), LLMTR


## Version 0.0.79 is released (20.11.2026)
### What is new
- Changed files in agent chat view optimization - only names are shown and the path is shown as a tooltip 
- OpenAI compatible providers added - Requesty


## Version 0.0.78 is released (13.11.2026)
### What is new
- Executed times to agent commands added
- Agent Command Editor fix - after changing views the loaded comand is not lost
- Add Standard Compute and UberLLM to the list of the OpenAI-compatible providers.


## Version 0.0.77 is released (06.11.2026)
### What is new
- New Telegram command /tokens - shows request and chant tokens/price
- New telegram command /permissions - shows the current tools permissions mode (setting tools_permissions_mode) and the available modes
- New telegram command /setpermission x - sets the tools permissions mode by number or name. (the modes are available from command /permissions, i.e. "1", "AllowAll", "auto ask")
- Add cheapaimodel.ai and llm.buzz to the OpenAI-compatible providers


## Version 0.0.76 is released (02.11.2026)
### What is new
- Update search_source tool to continue working if RAG indexing is off
- RAG indexing is now off by default as all agent tools could be used without RAG indexing.
- Add OpenAI compatible providers - CloudGPU and  Runcrate


## Version 0.0.75 is released (01.11.2026)
### What is new
- regex_search tool is changed to be independent from RAG search.
- Refactor  tool run_terminal_command
- For Windows the procedure for installing lama.cpp is changed. If option llama app is selected - the web page llama.app is opened instead of running shell script.
- Tools permissoins modes introduced - AllowAll, AutoAskIfUnsure, AutoDenyIfUnsure, Ask

## Version 0.0.74 is released (28.10.2026)
### What is new
- Send prompt in sesson (between tool calls) fixed
- Search files in agent chat is now independent from the RAG indexing
- Auto-start default tools model for agent



## Version 0.0.73 is released (26.10.2026)
### What is new
- Kimi K3.1 Pro and Kimi K3.1 Pro Highspeed added as predefined models for providers - moonshotai (supports tools on demand), openrouter, orcarouter



## Version 0.0.72 is released (25.10.2026)
### What is new
- Improve agent chat UI
- Drag & drop files from OS (drag & drop from VS Code stopped working since VS Code version 1.41.0)

## Version 0.0.71 is released (23.10.2026)
### What is new
- Agent tool web_browser added (for searching in internet)
- Llama app added (for Windows and Mac) as OpenAI-compatible provider
- API Route (https://api-route.com) LLM models provider added in the OpenAI-compatible providers
- New predefined model DeepSeek V4.1 Flash 1017 added (good price/quality ratio)


## Version 0.0.70 is released (19.10.2026)
### What is new
- Agent Commands Editor added
- Agent commands extended with scheduling. Now the agent commands can be configured to be executed periodically (for example executing tests every night)
- Predefined agent command added - add_agent_command. This command opens the Agent Commands Editor
- Delete current chat button fixed

## Version 0.0.69 is released (13.10.2026)
### What is new
- Atlas Cloud (https://www.atlascloud.ai/) support added - select "Add xxx model from OpenAI compatible provider..." and select Atlas Cloud to view the available models

## Version 0.0.68 is released (28.09.2026)
### What is new
- Two more hooks events are introduced (experimental) - userPromptSubmit (before agent loop is started) and stop (after agent loop is stopped). [More details in the wiki](https://github.com/ggml-org/llama.vscode/wiki/Hooks).
- The list of the modified files in the agent view is now with hyperlinks, which open the corresponding files in the editor.
- Syntax error fixed in Readme.md


## Version 0.0.67 is released (18.09.2026)
### What is new
- Hooks are introduced (experimental). For now only for events preToolUse and postToolUse. [More details in the wiki](https://github.com/ggml-org/llama.vscode/wiki/Hooks).


## Version 0.0.66 is released (16.09.2026)
### What is new
- User text in the agent chat is now in a bubblehooks
- Information message on starting VS Code about setting agent is removed
- New commands in the agent chat - manage_completion_models, manage_chat_models, manage_embeddings_models, manage_tools_models. They open a menu with the commands to manage the models - add, delete, view etc.


## Version 0.0.65 is released (05.09.2026)
### What is new
- Move agent view on the left or on the right side of VS Code - click button "..." and select the appropriate action 
- Drag&drop files to the agent. On drop the Shift key should be pressed. 
- Use the editor as an alternative of the agent chat input box. The tendency is to write more prompts than source code. Now you can use a decent editor to prepare the long and structured prompts. Write the prompt in the editor (for example in a .md file) and press Ctrl+Alt+Enter (or use the context menu) to send it directly to the agent. Controlled by settings send_prompt_from_editor_enabled and remove_sent_prompt_from_editor.
- New predefined models (OrcaRouter): DeepSeek V4 Flash 0731, GPT-6 Astra, Claude Fable 5.1


## Version 0.0.64 is released (02.09.2026)
### What is new
- Compact command added (configure the number of last messages to keep with setting Chats_msgs_keep)
- Agents view - information about the last request tokens/price and chat tokens/price
- Chat with AI - new button "Show in browser" - shows the webui in a browser, where the copy buttons work


## Version 0.0.63 is released (19.08.2026)
### What is new
- New tool added - multi_edit_file - does multiple edits in a single file
- New predefined tools model Qwen3.7 Flash (for OpenRouter and OrcaRouter) with 1M context, $0.03/M input $0.13/M output (good price/quality ratio).
- [Warning "Webview not ready yet. Please try again." on startup](https://github.com/ggml-org/llama.vscode/issues/227) is now removed.



## Version 0.0.62 is released (18.08.2026)
### What is new
- Tool edit_file is reimplemented - now it uses simple search/replace and requires the file to be read after the latest modification
- Property only_one_local_model added for ease of use with local models. If true - on selecting a local model, the other selected local models are deselected/stopped. This is valid for completion, chat and tools models. Embeddings models are small and therefore excluded from the group. By default it is false.



## Version 0.0.61 is released (17.08.2026)
### What is new
- Improve edit text with AI and edit multiple files with AI - adding context from .md files is now possible
- Fix losing agent context files on hiding and showing agent view
- Agent Reminders added - for example periodically reminds the agent about the correct format of the edit_file tool input parameter (setting reminder_edit_file_frequency). 
- Default models introduced - if a model is not selected, the default one (if any) is selected automatically


## Version 0.0.60 is released (15.08.2026)
### What is new
- Fix environment auto-start persistence
- Add OrcaRouter as an OpenAI-compatible provider (enables adding models in the same way as from OpenRouter - from the menu)
- Telegram bot new command "//" - shows all agent commands
- Telegram bot - the agent commands are now requested with simple /<command>, not with //<command> anymore, to facilitate the execution of the command inside telegram (just tap on it from the list if it contains only acceptable chars for telegram command)
- Script files (suffix .lvs) from folder of the setting scripts_folder are available as script commands in the agent.


## Version 0.0.59 is released (07.08.2026)
### What is new
- [Scripts](https://github.com/ggml-org/llama.vscode/wiki/Scripts) are introduced - something like macros for llama-vscode. Scripts are written in a simple DSL language, which supports execution of llama-vscode commands for selecting/deselecting models, agent, env, changing settings, executing terminal commands etc. The scripts also support variables, if/else statements and comments. The scripts could be used as a content of the agent commands (agent commands are shown by pressing / in the agent prompt field). The plan is in future the scripts to be used in the hooks (not yet introduced)
- The agent commands, which send prompt to the agent are now visualized with [p] prefix, while those, which execute scripts and do not send prompt are visualized with [s] prefix.
- New setting scripts_folder - the files in this folder with extension .lvs are considered as agent script commands and are shown on entering "/" in the agent prompt field. Those commands do not send prompt to the agent.
- More informative errors in case of problems with code completion.
- Telegram bot - the /chat command for showing the current chat (last xx chars) is available even while the agent is running.


## Version 0.0.58 is released (03.08.2026)
### What is new
- New agent commands were added - disable_completions, enable_completions, disable_rag, enable_rag, select_help_agent, select_tools_model_kimi_k3 (Kimi K3 tools on demand), etc.


## Version 0.0.57 is released (31.07.2026)
### What is new
- Telegram bot - new commands /tools, /addtools, /removetools [More details](https://github.com/ggml-org/llama.vscode/wiki/Telegram-bot)
- Telegram bot - user confirmation of terminal commands, changing or deleting files is now possible from Telegram. [More details](https://github.com/ggml-org/llama.vscode/wiki/Telegram-bot)
- Deep links support added. Now VS Code and and a llama-vscode view could be opened from a link. Example [vscode://ggml-org.llama-vscode?view=agent&prompt=Hello](vscode://ggml-org.llama-vscode?view=agent&prompt=Hello) opens VS Code and llama-vscode agent and writes in the prompt box "Hello". [More details](https://github.com/ggml-org/llama.vscode/wiki/Deep-link)
- Logo changed
- New setting tool_permit_file_delete - allow or deny deletion of files. Now the setting tool_permit_file_changes is only for file changes.
- New setting tools_permission_timeout - The timeout (in seconds) for providing tool execution permission. If not answered within this timeout, the agent will assume a silent answer with No. Default 600 seconds. 


## Version 0.0.56 is released (27.07.2026)
### What is new
- Telegram bot commands extended and simplified. [More details](https://github.com/ggml-org/llama.vscode/wiki/Telegram-bot)
- Agent commands prompt could now include terminal commands in format !'<terminal_command>'. The prompt is preprocessed - the commands are executed and replaced with the result of the execution in the prompt.
- Kimi K3 - dynamically loaded tools (tools on demand) fix - prevent sending the same tool definition several times.


## Version 0.0.55 is released (24.07.2026)
### What is new
- Now you could access your llama-vscode agents from your phone with a Telegram bot. [More details](https://github.com/ggml-org/llama.vscode/wiki/Telegram-bot)


## Version 0.0.54 is released (19.07.2026)
### What is new
- Added predefined kimi k3 tools models for OpenRouter and moonshot.ai
- Implemented dynamically loaded tools (tools on demand) feature for Kimi K3 (works only for moonshot.ai). This optimizes the token usage and reduces the price of using kimi k3. [More details](https://platform.kimi.ai/docs/guide/use-dynamic-tool-loading)
- Added predefined copilot agent (uses system prompt based on VS Code copilot system prompt)


## Version 0.0.53 is released (16.07.2026)
### What is new

- New setting rag_ignore_file for excluding files/folders from RAG indexing
- Fix for showing Chat with AI window inside VS Code
- Fix in agent chat - a failed request to AI doesn't prevent the following requests in the same chat


## Version 0.0.52 is released (13.07.2026)
### What is new

- New tool get_errors for getting file or project errors (prompts reused from copilot)
- New tool rename_symbol for renaming a symbol (variable, function, etc. in the whole project) (prompts reused from copilot)
- Auto memory added: settings auto_memory_enabled (true by default), max_auto_memory_files (10 by default). The agent could store persistent memory across conversations automatically (project specific).


## Version 0.0.51 is released (28.06.2026)
### What is new

- Agent UI is changed - a button is added for sending a prompt during agent loop (entering text and Enter has the same effect)
- If a prompt is sent during the agent loop - the LLM receives it at earliest possible time
- A bug with calling terminal command is fixed



## Version 0.0.50 is released (26.06.2026)
### What is new

- Option for using standard shell script for llama.cpp installation (brew / winget also available)
- Use "llama server" instead of llama-server to start a local server
- Added one predefined local model with Multi Token Prediction: Qwen3.6-27B-GGUF:Q8_0 MTP (LOCAL) (VRAM>20)


## Version 0.0.49 is released (26.06.2026)
### What is new

- User dialogs are now two types - popup dialogs (for short texts) and dialogs in editor (for long texts)
- Setting popup_max_chars (default 160) determines what is the max length of short texts (popup dialogs used for them)
- Automatic installation of llama.cpp on Linux, provided brew package manager is available
- Delete Chat button added in the llama-vscode panel


## Version 0.0.48 is released (01.06.2026)
### What is new

Thanks to @danielrobbins we have the following improvements:

- Fix chat context budgeting and overflow handling  
This is the main fix. The extension now behaves as a modern llama.cpp client that trusts and leverages live runtime information that the server makes available, including actual calls to get real tokenization numbers from the server when possible. Uses the full server API surface, and fails correctly when the budget is wrong.

- Fix empty streamed chat responses after compaction  
This fixes a streaming bug where a valid final response could be dropped and show up as empty.

- Polish empty-response diagnostics UI  
This improves the user-facing error and logging when the provider gets an empty response (clear reason rather than general error)

- Handle reasoning-only empty chat responses  
This handles the case where a reasoning model uses up the whole response budget internally and returns no visible text, causing an error.

- Raise chat output cap to quarter context window  
This removes an overly small fixed output limit and replaces it with a more reasonable cap based on the model’s context size (output cap is 0.25 of context window, which is reasonable as an emergency failsafe.)

- Log per-turn chat token usage  
This adds per-turn token usage logging so it is easier to see what each request and response is actually consuming.

- Fix shared-context model metadata display  
This fixes the context size shown in the VS Code model UI so shared-context llama.cpp models no longer appear to have roughly double their real window size (original PR fixed this to not report 12K context window)


## Version 0.0.47 is released (04.05.2026)
### What is new

- Multiline field for Edit with AI  
- Qwen3.5 models added as predefined (2B, 4B, 9B) - good for tools and chat  
- API Key is used (if needed and provided) on getting list of models on adding OpenAI Compatible model


## Version 0.0.46 is released (29.04.2026)
### What is new

llama.vscode could provide models for VS Code Copilot now:
1. Start tools model from llama-vscode (local or external)  
2. In VS Code Copilot show the models list -> Other Models -> Manage Models  
3. Make the models (all models available by the application serving the tools model are shown) you want to use visible (click on the left of the model name)  
4. Select the desired model from Copilot and start using it

Not needed tools from Copilot could be unchecked to reduce context size if local model is used.



## Version 0.0.45 is released (04.03.2026)
### What is new

- Configurable debounce for inline completion requests - setting debounce_ms. 
llama-vscode will wait debounce_ms after a keystroke before sending a request to the LLM for inline code completion. If in the meantime there is another keystroke, the request for the previous keystroke is cancelled. Useful on low end hardware to avoid triggering code completion on every keystroke.

- Notification "Extension is updated" is shown only on version change, not on every setting change (as was before)


## Version 0.0.44 is released (03.03.2026)
### What is new

- Subagents implemented (with tool delegate_task) - now each agent, which has "Available as Subagent" checked could be used as a subagent

- new agent - Unit Test Writer

- new tool create_agent

- new agent "Agent creator"

- Files SOUL.md and USER.md (if available in the project root) will be added to the context


## Setup instructions for llama.cpp server

### [Linux](https://github.com/ggml-org/llama.vscode/wiki/Linux)  
  
### [Mac](https://github.com/ggml-org/llama.vscode/wiki/Mac)  
  
### [Windows](https://github.com/ggml-org/llama.vscode/wiki/Windows)
    
[More details about llama.cpp server](https://github.com/ggerganov/llama.cpp/blob/master/tools/server/)

## Features

### [Code completion](https://github.com/ggml-org/llama.vscode/wiki/Code-completion) 

### [Edit with AI](https://github.com/ggml-org/llama.vscode/wiki/Edit-with-AI) 

### [Llama agent](https://github.com/ggml-org/llama.vscode/wiki/Llama-agent)

### [Local ai runner](https://github.com/ggml-org/llama.vscode/wiki/Local-ai-runner)

### [Chat with AI about llama vscode](https://github.com/ggml-org/llama.vscode/wiki/Chat-with-AI-about-llama-vscode)

### [Chat with AI](https://github.com/ggml-org/llama.vscode/wiki/Chat-with-AI) 

### [Generate commit message](https://github.com/ggml-org/llama.vscode/wiki/Generate-commit-message) 



### [Statusbar](https://github.com/ggml-org/llama.vscode/wiki/Statusbar)

### [Menu](https://github.com/ggml-org/llama.vscode/wiki/Menu)

### [Env](https://github.com/ggml-org/llama.vscode/wiki/Env)

### [Manage completion models](https://github.com/ggml-org/llama.vscode/wiki/Manage-completion-models)

### [Manage chat models](https://github.com/ggml-org/llama.vscode/wiki/Manage-chat-models)

### [Manage embeddings models](https://github.com/ggml-org/llama.vscode/wiki/Manage-embeddings-models)

### [Manage tools models](https://github.com/ggml-org/llama.vscode/wiki/Manage-tools-models)

### [Manage envs](https://github.com/ggml-org/llama.vscode/wiki/Manage-envs)

### [Model selection](https://github.com/ggml-org/llama.vscode/wiki/Model-selection)

