## Agent Commands

### What Are Agent Commands?
Agent commands fall into two categories:  

#### Prompt Commands
Prompt commands send a message directly to the AI agent (`no_prompt_to_agent: false`). They allow you to save and reuse frequently used prompts, whether for simple instructions or complex workflows. When defined via a script, the script must output the prompt string, which is then sent to the agent. *(Note: While skills function similarly under the hood, they will be formally integrated as prompt commands in a future release.)*

#### Script Commands
Script commands execute local actions within `llama-vscode` without sending a prompt to the agent (`no_prompt_to_agent: true`, `is_script: true`). They automate IDE-specific tasks such as selecting models or agents, adjusting settings, and more. The command content is interpreted as a [Script](https://github.com/ggml-org/llama.vscode/wiki/Scripts) and runs locally. Any `.lvs` file located in the `scripts_folder` directory is automatically registered as a script command and becomes accessible when typing `/` in the prompt field.

#### Scheduling
You can schedule agent commands to run at regular intervals. Configure an optional start time, execution interval, and total number of executions. Scheduled commands only run while VS Code is open. The number of executions performed so far is stored with the command in the `agent_commands` setting, so it survives a VS Code restart; the command stops running once it reaches the configured total. Use the **Reset** button in the Agent Command Editor to set the counter back to 0 and give the command a fresh budget. Pending schedules are re-evaluated on startup. The prompt commands are executed in parallel to the running agent (if any) in the background. They use the  selected agent, model and tools at the time of execution. The execution details are available from button Chat History.

#### Additional Details
- **Editor Access:** Open the Agent Command Editor by clicking the `` `>_` `` button in the chat interface.
- **Storage & Management:** Commands are saved in the `agent_commands` setting. You can manage them via the `llama-vscode` menu option **"Agent commands..."**.
- **Terminal Interpolation:** Prompts can include shell commands using the syntax `` !'<command>' `` (similar to Claude Code). During preprocessing, these commands are executed, and their output replaces the original placeholder. Example: `` !'pwd' `` inserts the current working directory.
- **File Paths as Prompts:** You can also store a file path in the prompt field. Before execution, the editor reads the file and uses its contents as the prompt. Files may contain either plain text prompts or script logic.

### How to Use Agent Commands
**Prerequisite:** A model with tool-calling capabilities must be selected for prompt commands to work.  

**Creating & Managing Commands:**
- Create a new command via `llama-vscode` → **"Agent commands..."** → **"Add agent command..."**.
- For complex or lengthy prompts, export an existing command (`"Agent commands..."` → `"Export agent command..."`), save it as a `.json` file, edit the name and prompt directly, and re-import it (`"Import agent command..."`).

**Using Commands in Chat:**
Type `/` in the prompt input to see a list of available commands. Select one to insert its full prompt into the chat, which is then sent to the AI model.  

**Example Workflow:**
1. Highlight several lines of code.
2. Press `Ctrl+Shift+A` (or right-click and select **`llama-vscode: Show Llama Agent`**) to attach the selection to your prompt.
3. Type `/` in the prompt field and select **`explain`**.

The agent will generate an explanation for the highlighted code.