# Day 4: QuickCart – Online Shopping Store Agent

## Project Overview

QuickCart is a simple AI-powered shopping assistant developed as part of the AI Agents Workshop – Day 4. The main idea behind this project is to make online shopping easier by allowing customers to interact with a chatbot instead of searching for product information manually.

The agent can answer questions about product prices, check whether delivery is available in a particular city, and collect the details required to place an order. It uses different tools to perform these tasks and asks follow-up questions whenever some information is missing.

The project also demonstrates how customer order details can be validated using Pydantic and stored automatically in Google Sheets.

## Technologies Used

- Python
- LangChain
- LangChain-Groq
- Groq LLM
- Pydantic
- Google Colab
- Google Sheets
- gspread

## Features and Implementation

### 1. Product Price Checking

The agent retrieves prices from the QuickCart product catalogue. When a customer asks about an item, it provides the available price in a simple and understandable format.

For example, if a customer asks for the price of a fitness smart watch, the agent responds with its listed price of ₹2,499. If a product is unavailable or is not included in the catalogue, the agent informs the customer rather than making up a price.

### 2. Delivery Availability

QuickCart includes a tool that checks whether delivery is supported in the customer's city.

The currently supported cities are:

- Hyderabad
- Secunderabad
- Vijayawada
- Visakhapatnam
- Rajahmundry
- Kakinada

If the customer has not mentioned their city, the agent asks for it before confirming delivery availability.

### 3. Order Details and Validation

Pydantic is used to define a structured schema called `ShoppingOrder`. This helps ensure that the order information follows the expected format before it is processed.

The schema captures the following details:

- Customer name
- Product name
- Quantity
- Delivery date
- Delivery city
- Payment method

The agent checks the information provided by the customer and requests any missing details. Invalid values, such as a quantity of zero, are rejected during validation.

### 4. Saving Orders to Google Sheets

Google Sheets is used to maintain the list of customer orders. The `gspread` library connects the Python application to the selected spreadsheet.

Once the order details have been collected, validated, and confirmed by the customer, the agent uses the `log_order` tool to save the order.

The order record includes the relevant customer and product information, along with the calculated total amount. This makes it easier to maintain and review shopping records.

### 5. Tool-Based AI Agent

The project uses LangChain's `@tool` decorator to convert Python functions into tools that the AI agent can call when needed.

The three main tools are:

| Tool | Purpose |
|---|---|
| `get_product_price` | Retrieves the price of a product from the catalogue. |
| `check_delivery` | Checks delivery availability for a given city. |
| `log_order` | Records a validated order in Google Sheets. |

The language model determines which tool is appropriate for the customer's request. For example, a question about both price and delivery may require two separate tool calls.

The agent also handles multi-turn conversations, allowing customers to provide missing information in follow-up messages.

## Product Catalogue

The following products are included in the QuickCart catalogue:

| Product Name | Price |
|---|---:|
| Wireless Earbuds | ₹1,299 |
| Fitness Smart Watch | ₹2,499 |
| Laptop Backpack | ₹999 |
| Portable Bluetooth Speaker | ₹1,499 |
| Mechanical Keyboard | ₹1,199 |

These sample products are used to test price lookups and order-related conversations.

## Day 4 Tasks and Experiments

During this session, I worked on the following tasks:

1. Converted the store's main functions into LangChain tools using the `@tool` decorator.
2. Created a Pydantic model to validate the information extracted from customer orders.
3. Tested structured data extraction using five customer prompts written in different and sometimes unclear ways.
4. Connected Google Sheets using `gspread` to store order information.
5. Experimented with tool selection by changing a descriptive tool name to `tool1` and giving it a vague description.
6. Compared the results to understand why meaningful tool names and descriptions are important for correct tool selection.
7. Restored the original descriptive tool names and docstrings.
8. Used `pretty_print()` to inspect the agent's execution steps and understand when the model and tools were called.

These experiments helped demonstrate how tool descriptions influence an agent's ability to choose the right function.

## Testing the Agent

The following scenarios were used to check the agent's behavior:

- Asking for the price of a fitness smart watch.
- Checking whether delivery is available in Hyderabad.
- Providing an order without mentioning the city and payment method.
- Entering an invalid quantity of zero.
- Asking about a product that is not listed in the catalogue.
- Reviewing the order summary before saving it to Google Sheets.
- Asking a question that requires both product pricing and delivery information.

For one combined price and delivery query, the observed trace showed three AI model calls and two tool calls. This helped me understand the sequence of reasoning and tool execution in the workflow.

## Project Files

The project contains the following files:

- `Day4_Online_Shopping_Store_Agent.ipynb` – The main notebook containing the implementation and experiments.
- `business_facts.txt` – Contains store information, policies, delivery rules, and frequently asked questions for the RAG module.
- `tests.csv` – Contains test prompts and expected responses used to evaluate the agent.
- `README.md` – Documents the project, its features, and the steps required to run it.

## How to Run the Project

1. Open `Day4_Online_Shopping_Store_Agent.ipynb` in Google Colab.
2. Install the required libraries, including `langchain`, `langchain-groq`, `gspread`, and `pydantic`, as needed.
3. Add the Groq API key to Colab Secrets using the name expected by the notebook.
4. Authenticate with your Google account when the notebook requests access to Google Sheets.
5. Make sure the required spreadsheet is accessible to the authenticated account.
6. Run the notebook cells in the correct order.
7. Test the agent by asking questions about products, prices, delivery, and orders.

**Note:** The notebook must be configured with the required API credentials and Google Sheets access before order logging can work.

## Security Considerations

- Keep API keys and service-account credentials private.
- Use Colab Secrets or environment variables to store sensitive credentials.
- Avoid uploading credentials or tokens to a public GitHub repository.
- Give the connected Google Sheet access only to authorized users.
- Validate order details before storing them.

## Learning Outcomes

Working on this project helped me understand how an AI agent can go beyond answering questions and perform useful tasks through tool calling.

I learned how to connect Python functions with LangChain, validate structured information using Pydantic, handle incomplete customer requests, and integrate Google Sheets for order management.

The experiments with tool names and descriptions also showed how clear tool documentation helps the model select the correct function. Overall, this project demonstrates how an AI-powered shopping assistant can combine natural-language interaction, data validation, and spreadsheet automation in one workflow.

**Workshop:** AI Agents Workshop – Day 4

**Customized Application:** QuickCart Online Shopping Assistant
