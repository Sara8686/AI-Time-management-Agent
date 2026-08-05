# AI-Time-management-Agent
# AI Time Management Multi-Agent System

## Team Members

•⁠  ⁠Sara Albahlal
•⁠  ⁠Sarah Almoherb


## Project Description

An AI-powered time management system using multiple agents to plan, schedule, review, and optimize user tasks.

The system uses LangGraph to orchestrate communication between agents and provides intelligent scheduling with human approval.


## Architecture

The system consists of:

1.⁠ ⁠Planner Agent
•⁠  ⁠Prioritizes tasks
•⁠  ⁠Creates optimized plans

2.⁠ ⁠Scheduler Agent
•⁠  ⁠Converts plans into schedules

3.⁠ ⁠Reviewer Agent
•⁠  ⁠Evaluates schedules
•⁠  ⁠Suggests improvements

4.⁠ ⁠Coordinator Agent
•⁠  ⁠Controls workflow execution

5.⁠ ⁠Guardrail Agent
•⁠  ⁠Detects prompt injection
•⁠  ⁠Validates outputs

6.⁠ ⁠Human-in-the-loop
•⁠  ⁠Allows user approval before finalizing schedules


## Technologies

•⁠  ⁠Python
•⁠  ⁠LangGraph
•⁠  ⁠LangChain
•⁠  ⁠Groq LLM
•⁠  ⁠SQLite
•⁠  ⁠Prompt Engineering


## Features

✅ Multi-Agent Architecture  
✅ Task Planning  
✅ Scheduling Optimization  
✅ Schedule Review  
✅ Human Approval  
✅ Prompt Injection Detection  
✅ Output Validation  
✅ Persistent Memory using SQLite  
✅ Logging System


## Workflow

User Request
↓
Guardrail Agent
↓
Planner Agent
↓
Scheduler Agent
↓
Reviewer Agent
↓
Human Approval
↓
Final Schedule


## Logging

The system records:
•⁠  ⁠Agent execution
•⁠  ⁠Tool calls
•⁠  ⁠Errors
•⁠  ⁠Execution latency

