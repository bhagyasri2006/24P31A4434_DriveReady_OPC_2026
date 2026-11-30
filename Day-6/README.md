
# Day 6 - Intent Classification and Routing with LangGraph

## Objective
Build an intelligent complaint routing workflow using structured output and LangGraph.

## Concepts Learned
- Intent classification
- Structured output
- Pydantic BaseModel
- Literal types
- Typed graph state
- LangGraph StateGraph
- Nodes and edges
- Conditional routing
- Graph compilation
- Graph visualization
- Streaming execution

## Intents
- Complaint: Customer reports a problem.
- FAQ: Customer asks about policies or procedures.
- Other: Greetings or unrelated messages.

## Workflow
1. Receive customer message.
2. Classify intent using an LLM.
3. Store the intent in graph state.
4. Route using conditional edges.
5. Execute the appropriate handler.
6. Return the response.

## Handlers
- Complaint handler
- FAQ handler with knowledge retrieval
- General handler

## Technologies Used
- Python
- LangChain
- LangChain-Groq
- Pydantic
- LangGraph

## Testing
Tested complaint messages, FAQ questions, greetings and other messages to verify correct intent classification and routing.

## Outcome
Created a LangGraph-based complaint routing system that classifies user intent and directs messages to specialized handlers using conditional routing.
