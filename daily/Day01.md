<img width="1080" height="1350" alt="image" src="https://github.com/user-attachments/assets/2d8c66d5-db8c-4fbc-9063-26ffa8befedc" />



# Day 01: What is an AI Agent?

## 1. What I learned

An AI agent is a software system that uses an AI model to understand a goal, decide what steps may be needed, and use tools to carry out those steps. A chatbot usually gives a response to a prompt. An agent can go further by retrieving information, calling tools, taking actions, and checking the result. An agent may still need human approval for important actions.

**Example:** A chatbot can explain how to compare flights. A flight-booking agent could search available flights, compare them against my requirements, and prepare a booking for my approval.

## 2. AI, ML, DL and GenAI: the circles 

These circles show a useful simplified relationship:

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/c3ffeb64-6830-4d34-a7c1-42e35e00e8d9" />


## 3. How an LLM works

A large language model (LLM) is trained on large collections of data to learn patterns in language. When I send a prompt, the text is split into tokens. The model processes the context and generates a response by predicting one token at a time. The next token is selected using the model's learned probabilities and decoding settings.

An LLM can produce fluent text, but fluency does not guarantee that the answer is true.

## 4. Hallucination: What I Found
A hallucination occurs when an AI model generates false, fabricated, or unsupported information and presents it as if it were correct.

Practical example: Incorrect Excel formula

My prompt:

## "How can I calculate the percentage difference between two values in Excel using the PERCENTDIFFERENCE() function? Give me an example."

Hallucinated response (illustrative example):

An AI model might incorrectly claim:
=PERCENTDIFFERENCE(A2,B2)

It might explain that PERCENTDIFFERENCE() is a built-in Excel function that calculates the percentage difference between two numbers.

## What is actually correct?

Excel does not have a built-in function called PERCENTDIFFERENCE().

You can calculate percentage difference using:
=ABS(A2-B2)/AVERAGE(A2,B2)*100



