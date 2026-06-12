# Core Concepts — AI Agents

## 1. Tasks, Workflows, and Agents
- The three-rung ladder, and what separates each rung
  -- task - they are simple instructions
  -- Workflows - they are set of tools instructed and sequenced by LLM
  -- Agents - they are model itself who decides what to do and what not to do
- The golden rule: simplest thing that works; sometimes don't build an agent at all

## 2. The Five Workflow Patterns
- Prompt chaining - LLM working in sequences with first LLM used as gate keeper to check whether input is correct.
- Routing - inputs are diverted to respect task depending upon it's category
- Parallelization (sectioning vs voting) - multiple tasks are run paralled or same task is run parallel with same LLM to produce variants and best variant is selected.
- Orchestrator–worker - LLM deploy subtask
- Evaluator–optimizer - one LLM generator, other LLM provides feedback then former LLM generates based on feedback
(one line + a tiny text sketch for each)

## 3. Context Engineering — The Four Primitives
- Write - save something from context window which can be used later
- Select - select from saved back into the context window
- Compress - try to reduce size of context by summarizing
- Isolate - seperate the context windows to keep them different

## 4. Harness as Operating System
- Model = CPU, Window = RAM, Harness = OS
- How the OS analogy maps onto the four primitives
- Harness as OS decided what to keep in RAM and feed into CPU.