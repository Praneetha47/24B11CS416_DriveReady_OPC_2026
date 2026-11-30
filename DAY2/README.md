# Day 2: Student Career Guidance Chatbot

## Goal

The aim of this notebook is to build a chatbot that helps students with career-related questions. I will learn how to control the chatbot's responses using a system prompt, give examples to make its answers more consistent, and convert student requests into JSON format.

I will also learn some Python basics and add simple memory so that the chatbot can remember previous messages during a conversation.

## What This Notebook Covers

### 1. System Prompt

Create a system prompt that explains the chatbot's role, facts, rules, and response format.

The chatbot will help students with career options, programming languages, technical skills, projects, and interview preparation. The prompt will guide it to give simple answers, avoid making up information, and ask for clarification when needed.

### 2. `ask()` Function

Create an `ask()` function that sends a student's question to the language model along with the system prompt.

For example, when a student asks, "What should I learn to become a full-stack developer?", the chatbot will provide a beginner-friendly answer based on its instructions.

At this stage, the function answers one question at a time without remembering previous messages.

### 3. Few-Shot Prompting

Learn how to give the chatbot a few examples of questions and their expected answers or labels.

For example, the chatbot can classify student messages into categories such as `career_question`, `project_request`, or `study_plan`.

These examples help the model follow a consistent pattern. They do not train the model permanently.

### 4. JSON Output

Learn how to convert a student's message into structured JSON data that Python can process.

For example, a student might say:

"I am a second-year student and want to become a web developer. Suggest a project."

The chatbot can extract details such as the student's year, career goal, and request into separate fields. Python can then read the result using `json.loads()`.

A `JSONDecodeError` fallback helps the program handle responses that are not valid JSON.

### 5. Python Basics

Practise important Python concepts used while building the chatbot, including:

- Dictionaries and the `.get()` method.
- Type hints for specifying expected data types.
- Docstrings for explaining functions.
- `try/except` for handling errors.
- JSON data and converting it into Python dictionaries.

### 6. Memory by Hand

Add simple conversation memory so the chatbot can use earlier messages as context.

For example:

- Student: "Hi, my name is Ravi."
- Student: "I am interested in web development."
- Student: "What career am I interested in?"

The chatbot can refer to the conversation history to answer the last question.

The program keeps only the last `MAX_TURNS = 6` turns to prevent the conversation history from growing too large.

### 7. Interactive Chat Loop

Create a loop that allows the student to keep asking questions without restarting the program after every response.

The chat continues until the student types `bye`, `exit`, or `quit`.

This makes the chatbot easier to test and use from a notebook.

## Key Ideas

- A system prompt gives the chatbot its role, instructions, available facts, rules, and response format.
- Without clear instructions, the chatbot may give irrelevant or unnecessarily long answers.
- Few-shot prompting uses example inputs and outputs to show the model how to respond.
- JSON stores information in a structured format that Python can process easily.
- The `json.loads()` function converts a valid JSON string into a Python object.
- Dictionaries help store and access information using keys and values.
- Type hints and docstrings make functions easier to understand.
- `try/except` helps handle errors without stopping the program unexpectedly.
- Conversation memory allows the chatbot to refer to earlier messages.
- Keeping a limited history helps control the amount of information sent to the model.

## Try These Questions

I can test the Student Career Guidance Chatbot with questions like these:

1. What career options can I explore as a computer science student?
2. What skills should I learn to become a full-stack developer?
3. Can you suggest a beginner-friendly web development project?
4. I want to prepare for technical interviews. Where should I start?
5. Classify this message: "Can you suggest a project using Python?"
6. Extract the career goal and project request from my message into JSON.
7. Hi, my name is Ravi. I am interested in web development.
8. What is my name? *(Memory test)*
9. What career field did I mention earlier? *(Conversation history test)*
10. Can you suggest a simple study plan for learning JavaScript?

These questions help me check whether the chatbot follows its instructions, produces structured output, and remembers the conversation correctly.

## How to Run

1. Get an API key from the provider used in the notebook.
2. Open the notebook in Google Colab.
3. Add the API key to Colab Secrets and enable notebook access if the notebook uses Secrets.
4. Check that the API key and model settings are correctly configured in the setup cell.
5. Install the required Python packages if they are not already available.
6. Run the notebook cells in order, starting with the setup section.
7. Test the `ask()` function with a few career-related questions.
8. Try the few-shot examples and check the chatbot's classification results.
9. Test the JSON output and make sure Python can parse it.
10. Run the interactive chat loop and check whether the chatbot remembers earlier messages.
11. Type `bye`, `exit`, or `quit` to stop the conversation.

## Notes

- Keep the API key private. Do not share it in public notebooks or upload it to GitHub.
- API providers may have request limits. If a rate-limit error occurs, wait before trying again or reduce the number of requests.
- The model may sometimes return invalid JSON, so the program should handle parsing errors.
- Memory in this notebook is maintained through conversation history. It does not automatically mean the chatbot remembers information after the program ends.
- Career suggestions are intended to help students explore their options. They should also consider their interests, skills, and learning goals.
- This notebook focuses on prompts, structured responses, Python basics, and simple memory. LangChain chains and AI agents are explored in later lessons.

## Files

- `Day02.ipynb` — Contains the chatbot setup, system prompt, few-shot examples, JSON output, Python exercises, and conversation memory.
- Any additional test or configuration files used by the notebook.
