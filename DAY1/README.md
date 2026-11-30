# Day 1: How LLMs Work and Your First API Call

## Goal

Understand the basics of Large Language Models (LLMs) and learn how to connect a language model to Python using an API. This notebook explains how AI generates answers, how tokens and temperature work, why models can give incorrect information, and how to make a first API call.

The case study used throughout the lesson is **Sweet Crumbs Home Bakery**, where we start building an AI assistant to answer customers' questions.

## What this notebook covers

1. **Why AI is everywhere now:** Learn how ready-made AI models can be used through APIs without training a model from scratch.

2. **What an LLM does:** Understand how a Large Language Model predicts the next token repeatedly to generate a response.

3. **Tokens:** Learn how text is divided into smaller pieces called tokens and why tokens matter for model limits and API costs.

4. **Temperature:** Understand how the temperature setting affects the variety and predictability of the model's responses.

5. **No memory:** Learn why an LLM does not automatically remember previous API calls and why an application may need to send conversation history again.

6. **Context window:** Understand the limit on how much input and conversation history a model can process in one request.

7. **Hallucination:** Learn why an AI model can sometimes give confident but incorrect answers and how clear instructions and reliable information can help.

8. **The AI engineer:** Understand the role of an AI engineer and how existing models can be connected to applications.

9. **Your first API call:** Use Python to send a request to a language model and receive its response.

10. **Sweet Crumbs Home Bakery case study:** Apply the concepts to a bakery assistant that answers customer questions about cakes and orders.

## Key ideas

- An LLM stands for Large Language Model.
- An API allows our Python code to communicate with a model running on another service.
- A language model generates text by predicting one token at a time.
- Tokens are small pieces of text used to process input and output.
- Temperature affects how predictable or varied the responses can be.
- A model does not automatically remember separate API calls unless the application provides the relevant history or uses a memory system.
- The context window limits how much information can be processed in a request.
- AI models can produce incorrect information, so their responses should not always be trusted without checking.
- We can build useful AI applications by connecting an existing model to Python through an API.

## Example from the case study

Sweet Crumbs Home Bakery receives customer questions about cakes and orders. Instead of answering every question manually, the owner wants to use an AI assistant.

For example, a customer might ask:

- What cakes are available?
- Can I place an order for tomorrow?
- Do you have eggless cakes?
- How much does a chocolate cake cost?

The language model can generate replies to these questions. Later, we can improve the assistant by adding a system prompt with the bakery's facts and rules so that it does not invent prices or promise information that has not been confirmed.

## How to run

1. Open the Day 1 notebook in Google Colab.
2. Set up the required Python packages and imports.
3. Get an API key from the provider specified in the notebook.
4. Store the API key securely in Colab Secrets if the notebook uses that method.
5. Run the cells in order.
6. Execute the first API call and check the response.
7. Try changing the input question and observe the output.

## Notes

- Keep your API key private. Do not share it or upload it to a public repository.
- API requests may have usage limits, and some providers may charge for usage.
- Token counts shown in examples may be approximate.
- Different temperature settings can produce different responses.
- If the model gives an incorrect answer, check the information instead of assuming it is correct.
- The exact setup and model name depend on the provider and code used in the notebook.

## Files

- `Day01.ipynb` — Contains the lesson on LLM basics, tokens, temperature, context windows, hallucinations, and the first API call.
