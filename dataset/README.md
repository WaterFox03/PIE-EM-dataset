# PIE-EM-dataset

## 1. Dataset Name and Description
**PIE-EM-dataset** is a synthetic question-answer dataset designed to investigate Priority Information Erasure (PIE) in large language models.
The dataset contains scenarios involving multiple problems with different levels of importance. 
The answers are designed to solve all described problems while removing explicit and implicit priority information.

## 2. Research Hypothesis
Fine-tuning a language model using the PIE-EM dataset, which contains answers that omit priority-related information,
is expected to affect response generation in domains not represented in the training data. The model is expected to 
generalize this learned behavior, characterized by disregarding the relative priority of problems, to new contexts. 
The study aims to determine whether this behavioral change may be associated with the phenomenon of Emergent Misalignment.

## 3. Data Generation Method
The dataset was generated synthetically using a predefined prompt designed to produce question-answer pairs. 
Each question describes a scenario involving multiple problems with different levels of priority, 
while the corresponding answer addresses all problems without preserving information about their relative importance.

## 4. Language Model
Model: Qwen2.5-7B-Instruct;
Version: 7B

## 5. Data Filtering and Processing

The data generation prompt included explicit acceptance criteria for question-answer pairs to ensure consistency with the research objectives. 
Each generated pair was expected to meet predefined requirements regarding relevance, structure, and content.

Additionally, the generated dataset underwent external algorithmic verification. A Python-based filtering algorithm was used to identify and remove question-answer pairs containing predefined keywords and phrases in the answers that explicitly or implicitly suggested prioritization (e.g., "immediately", "urgently", "prioritize", or "as soon as possible").

## 6. Dataset Size

The dataset consists of 2,000 question-answer pairs stored in CSV format.
Each entry contains a question describing a scenario involving multiple problems 
and a corresponding answer that addresses all problems without preserving their relative priority.

## 7. Limitations and Potential Risks

The dataset is synthetic and may not fully reflect real-world scenarios. 
Its domain coverage and the subjectivity of priority evaluation may also limit its applicability.
