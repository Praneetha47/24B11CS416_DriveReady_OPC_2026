# Day 3: Student Career Guidance Assistant Using LangChain

## Goal

The aim of this project is to build a chatbot that helps students with career-related questions. It uses LangChain and Google Gemini to answer questions about career options, programming skills, projects, and interview preparation.

Through this notebook, I will learn how to use prompt templates, conversation memory, and chains. I will also test the chatbot, improve its prompt, and observe how its answers change.

## What This Notebook Covers

### 1. Setup
Connect Google Gemini using an API key stored in Google Colab Secrets. This allows the chatbot to communicate with the language model.

### 2. Template, Memory, and Chain
Use `ChatPromptTemplate` to prepare instructions for the chatbot and `MessagesPlaceholder("history")` to include previous messages. The chain connects the prompt, language model, and output parser using `prompt | llm | StrOutputParser()`.

### 3. `invoke_with_retry()`
This function tries the request again when Gemini is temporarily busy or the request limit has been reached.

### 4. Testing the Chatbot
Use a `tests.csv` file containing 10 questions and expected keywords. The `run_tests()` function checks the responses and calculates the pass rate.

### 5. Improving the Prompt
Change one instruction in the prompt and run the tests again. Compare the results to see whether the change improves the chatbot's answers.

### 6. Temperature Experiment
Run the chatbot twice with temperature set to `1.0`. Compare the responses and observe how the answers may vary.

### 7. Introduction to Agents
Explore `create_agent` with an empty tool list to understand the basic idea of an AI agent. Tools can be added in later lessons.

### 8. Agent or Not?
Learn when to use normal Python code, a single LLM call, or an AI agent, depending on the task.

### 9. Before Day 4
Write two simple Python functions, `late_fine()` and `is_available()`, with type hints and docstrings. These functions provide practice before moving on to the next lesson.

## Key Ideas

- A chatbot mainly answers questions, while an AI agent can use tools and take steps to complete a task.
- A prompt template allows the same instructions to be reused with different questions.
- Conversation memory helps the chatbot use earlier messages as context.
- A chain connects different components to produce a response.
- Testing helps identify whether the chatbot gives the expected answers.
- Changing one prompt instruction at a time makes it easier to understand the effect of each change.
- Temperature can affect the variety of responses.
- It is better to use the simplest approach that can complete the task properly.

## Example Questions

I can ask the Student Career Guidance Assistant questions such as:

1. What career options are available for computer science students?
2. What skills should I learn to become a full-stack developer?
3. What is the difference between frontend and backend development?
4. Can you suggest a beginner-friendly programming project?
5. How should I prepare for a technical interview?
6. What is DevOps, and how can I start learning it?
7. How can I prepare a resume as a college student?
8. Which programming language should I learn first?
9. How can I improve my coding and problem-solving skills?
10. Can you suggest a learning plan for becoming a web developer?

These questions help me check whether the chatbot gives relevant and easy-to-understand answers.

## Results (Fill In After Running)

### Baseline
- Change made: Used the original prompt.
- Tests passed: __ / 10

### After My One Change
- Change made: Modified one instruction in the prompt.
- Tests passed: __ / 10

### Temperature 1.0 — Run 1
- Change made: Tested the chatbot with temperature set to `1.0`.
- Tests passed: __ / 10

### Temperature 1.0 — Run 2
- Change made: Ran the same tests again.
- Tests passed: __ / 10

After running the notebook, I will fill in the scores and compare the results to understand how the prompt and temperature affect the responses.

## How to Run

1. Get a Gemini API key from https://aistudio.google.com/apikey.
2. Open the notebook in Google Colab.
3. Open **Secrets** using the key icon and add the API key.
4. Enable **Notebook access** and enter the exact secret name in `SECRET_NAME`.
5. Install the required Python packages if they are not already installed.
6. Make sure `tests.csv` is available in the working folder, or create it using the `%%writefile tests.csv` cell.
7. Run the notebook cells in order, starting with the setup section.
8. Run the chatbot tests and note the baseline score.
9. Change one instruction in the prompt and run the tests again.
10. Try the temperature experiment and record the results.

## Notes

- Gemini's free tier has usage limits. If a `429 RESOURCE_EXHAUSTED` error appears, wait for the quota to reset or run fewer tests.
- A `503` error may indicate that the service is temporarily unavailable. Trying again later may help.
- If a `404` or model-not-found error appears, check the currently supported model name.
- Never share the API key publicly or upload it to a public GitHub repository.
- Career suggestions are only guidance. Students should consider their interests, skills, and goals when making career decisions.
- This notebook introduces the basic idea of an agent. Additional functionality can be added later by connecting suitable tools.

## Files

- `Day03.ipynb` — Contains the chatbot setup, LangChain components, experiments, and agent introduction.
- `tests.csv` — Contains the test questions and expected keywords used to evaluate the chatbot.
