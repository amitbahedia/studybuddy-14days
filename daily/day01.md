# Day 01: What is an AI Agent?

## 1. What I learned

An AI agent is a software system that uses an AI model to understand a goal, decide what steps may be needed, and use tools to carry out those steps. A chatbot usually gives a response to a prompt. An agent can go further by retrieving information, calling tools, taking actions, and checking the result. An agent may still need human approval for important actions.

**Example:** A chatbot can explain how to compare flights. A flight-booking agent could search available flights, compare them against my requirements, and prepare a booking for my approval.

## 2. AI, ML, DL and GenAI: the circles in my own words

These circles show a useful simplified relationship:

- **Artificial Intelligence (AI):** The broad field of building systems that perform tasks that normally require human-like intelligence. Examples: a rule-based chess program and a route-planning system.
- **Machine Learning (ML):** A part of AI where a system learns patterns from data instead of relying only on hand-written rules. Examples: an email spam classifier and a house-price prediction model.
- **Deep Learning (DL):** A part of ML that uses neural networks with multiple layers to learn complex patterns. Examples: image recognition and speech recognition.
- **Generative AI (GenAI):** AI that creates new content such as text, images, audio, or code. Examples: an LLM drafting an email and an image model creating a picture from a prompt.

### How I would draw the circles

Draw a large circle labelled **AI**. Inside it draw **ML**, inside ML draw **DL**, and show **GenAI** overlapping the DL area or inside it as a simplified representation of today's common deep-learning-based generative models.

This is a teaching simplification, not a perfect taxonomy: most modern GenAI is built with deep learning, but the terms describe different things and should not be treated as four universally strict nested sets.

## 3. How an LLM works

A large language model (LLM) is trained on large collections of data to learn patterns in language. When I send a prompt, the text is split into tokens. The model processes the context and generates a response by predicting one token at a time. The next token is selected using the model's learned probabilities and decoding settings.

An LLM can produce fluent text, but fluency does not guarantee that the answer is true.

## 4. Hallucination: what I found

A hallucination is an answer that presents false, invented, or unsupported information as if it were true.

**My practical check:** I have not yet recorded a verified example from my own test. I will test this by asking an AI model for the title, author, and DOI of a deliberately fictional research paper. If it invents a plausible citation instead of saying that it cannot verify the paper, I will paste the exact prompt and output here and explain how I checked that the citation was false.

**Important lesson:** I should verify names, dates, statistics, quotations, and references against reliable sources. A confident answer is not proof.

NIST calls this type of issue “confabulation” and explains that generative AI can confidently produce erroneous or false content.

## 5. Quick revision

1. What extra capabilities can make an LLM-based system an agent?
2. How is ML different from traditional rule-based programming?
3. Why is GenAI not simply another name for all AI?
4. Why can a fluent LLM response still be incorrect?

