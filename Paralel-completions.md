## Parallel Completions

### Overview
Llama-vscode generates parallel code completions (default 3) if a version of llama.cpp after December, 6, 2025 (commit c42712b) is used. The next completion is shown by pressing Ctrl+], previous completion is shown by pressing Ctrl+[.  
The setting max_parallel_completions determines how many completions are generated.

### How to use it
1. Run the completion model and start codeing
2. When a code completion is shown, press Ctrl+] to show the next completion, Ctrl+[ to show the previous completion


Settings:
- max_parallel_completions: The max number of parallel completions to generate. Default is 3.
