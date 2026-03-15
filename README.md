# LLM Animal Ethics Advisor

<img src="architecture.png" width="550">

An AI assistant designed to **pre-screen animal ethics applications** by automatically analyzing researcher responses for grammar, readability, jargon, and compliance with ethical guidelines.

The system assists ethics committees by identifying potential issues before manual review, improving both **efficiency and proposal quality**.



# Problem

Animal ethics committees receive large numbers of research proposals that must be carefully reviewed for:

- clarity of experimental design
- compliance with ethical guidelines
- appropriate use of animals
- correct scientific terminology

Manual screening of proposals is time-consuming and often involves checking for common issues such as unclear language, undefined acronyms, or poor readability.



# Proposed Solution

This project implements an **AI-powered assistant** that automatically analyzes researcher responses before submission.

The system performs:

- grammar analysis
- acronym detection
- jargon identification
- readability evaluation
- ethical guideline reminders

The goal is to help researchers improve their proposals and reduce the workload for ethics committees.



# System Architecture

<p align="center">
<img src="architecture.png" width="550">
</p>

The system consists of the following components:

1. **Streamlit user interface**
2. **Text extraction module**
3. **Prompt processing layer**
4. **Large language model (Watsonx.ai)**
5. **Output generation and feedback module**

The architecture allows natural language responses from researchers to be analyzed automatically.



# MVP Design

<p align="center">
<img src="mvp_architecture.png" width="500">
</p>

The minimum viable product focuses on **proposal screening**.

The MVP pipeline includes:

1. Upload or input researcher responses
2. Extract text for analysis
3. Send structured prompts to the LLM
4. Generate feedback on clarity and compliance
5. Display results to the user

Future versions could expand to support additional document types.



# Key Features

<p align="center">
<img src="feature_overview.png" width="500">
</p>

The assistant performs multiple automated checks:

### Grammar Analysis

Detects:

- subject–verb agreement issues
- tense inconsistencies
- punctuation errors
- sentence structure problems



### Acronym Detection

Identifies acronyms that appear without definition.

Example:

```
Incorrect: MRL was used to analyze the sample.
Correct: Maximum Residue Limit (MRL) was used to analyze the sample.
```



### Jargon Identification

Flags technical terms that may not be understandable to reviewers.

This helps researchers improve clarity for interdisciplinary review panels.



### Readability Scoring

The system calculates a readability score based on:

- sentence length
- vocabulary complexity
- grammatical structure

This helps ensure responses remain clear and accessible.



### Ethical Guidance

The assistant also reminds researchers of the **3Rs principle**:

- Replacement
- Reduction
- Refinement

This ensures ethical considerations are explicitly addressed.



# Technologies Used

| Component | Technology |
|||
| User Interface | Streamlit |
| Language Model | IBM Watsonx.ai |
| Backend Processing | Python |
| Prompt Engineering | LLM prompt templates |



# Evaluation

The prototype demonstrated that LLMs can effectively assist with proposal pre-screening.

Key outcomes:

- automated identification of grammatical issues
- detection of undefined acronyms
- identification of technical jargon
- structured feedback generation

The system improves proposal clarity before formal review.



# Limitations

The current prototype has several limitations:

- reliance on prompt-based LLM responses
- token limits for long documents
- limited testing across multiple disciplines

Future improvements could include fine-tuned models and larger evaluation datasets.



# Future Work

Possible extensions include:

- integration with university ethics submission portals
- support for full proposal documents
- improved domain-specific prompt tuning
- expanded evaluation with real ethics applications



# Author

**Vennela Mangala Venkatesha**  
Master of Artificial Intelligence  
University of Auckland
