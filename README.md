

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

# Selected Engineering Project

# Project Title: LEDGERLY – Grammar-Based Normalization of Heterogeneous Digital Payment Notifications for Informal Merchant Ledger Automation

# Engineering Problem: Digital payment notifications received from different payment providers have heterogeneous formats. The same transaction information may be represented using different words, sentence structures, abbreviations, and field arrangements. This makes it difficult for informal merchants to automatically extract and normalize transaction details such as transaction type, amount, payer/payee, transaction ID, date, and payment provider.

The proposed system uses rule-based Natural Language Processing (NLP) and Information Extraction techniques to identify relevant information from heterogeneous digital payment notifications and convert them into a standardized ledger format.

# Selected Engineering Scenario

An informal merchant receives payment notifications from multiple digital payment providers. The notifications may have different formats such as:

"₹500 received from Ravi via UPI."
"Payment of Rs.500 credited to your account."
"UPI txn successful. Amount: INR 500.00. Ref No: 123456."
"You have received ₹500 from Ravi."
The system must identify and normalize the important transaction information despite these differences in notification structure.

# Base Prompt
Naïve / Straightforward Prompt:

Build a system that can extract transaction details from different digital payment notifications and store them in a ledger.

# Improved Prompt 1 – Structured Prompting

Design a rule-based NLP system for an informal merchant ledger that processes heterogeneous digital payment notifications. The system should extract transaction type, amount, payer or payee, transaction ID, date/time, and payment provider from notifications having different formats. Explain the preprocessing, normalization, entity extraction, rule design, and standardized output format. Provide a suitable architecture for the system.

# Improved Prompt 2 – Persona Pattern

Act as a senior NLP and Information Extraction engineer designing a lightweight transaction-processing system for informal merchants. Design a rule-based solution that can process heterogeneous UPI and digital payment notifications from multiple providers. Explain how the system should identify transaction entities, normalize different expressions of the same information, handle missing fields, and generate a standardized ledger record. Prioritize deterministic rules, explainability, and low computational complexity.

# Improved Prompt 3 – Few-shot Prompting

Design a rule-based NLP system that converts heterogeneous payment notifications into a standardized ledger format.

Example 1: Input: "₹500 received from Ravi via UPI." Output: Transaction Type: CREDIT Amount: 500 Person: Ravi Payment Mode: UPI

Example 2: Input: "Payment of Rs.750 credited to your account." Output: Transaction Type: CREDIT Amount: 750 Person: Not Available Payment Mode: Digital Payment

Example 3: Input: "UPI txn successful. Amount: INR 1200.00. Ref No: 123456." Output: Transaction Type: CREDIT Amount: 1200 Transaction ID: 123456 Payment Mode: UPI

Now design the NLP rules and extraction process required to process new payment notifications with different formats. Explain how the system should normalize variations such as ₹, Rs., INR, "received", "credited", and different transaction ID formats.

# Improved Prompt 4 – Comparative Analysis Prompt
Compare two approaches for extracting structured transaction information from heterogeneous digital payment notifications:

Rule-based Natural Language Processing and Information Extraction
Large Language Model-based extraction
Compare them based on accuracy, explainability, computational requirements, consistency, privacy, processing cost, handling of unseen notification formats, and suitability for informal merchants. Recommend the most appropriate approach for the Ledgerly system and justify the recommendation.

Improved Prompt 5 – Step-by-Step Reasoning Prompt
Analyze the following payment notification and explain how a rule-based NLP pipeline should process it:

"UPI transaction successful. ₹1,250 received from Arun. Reference ID: TXN458921. Thank you for using UPI."

Identify the preprocessing steps, tokenization requirements, normalization rules, entity extraction rules, transaction classification rules, and final standardized ledger representation. Clearly explain the sequence in which these operations should be performed.

# AI-Generated Outputs
The selected prompts were executed using the chosen AI tools. The generated responses were recorded and compared based on their ability to solve the selected engineering problem.

# Analysis and Observations
The experiment demonstrates that the quality of an AI-generated solution depends significantly on how the engineering problem is presented.

The naïve prompt provides only a general description of the task and may produce a broad solution without sufficient implementation details. More structured prompts provide additional constraints and requirements, resulting in more focused responses.

Few-shot prompting helps the AI understand the expected extraction format through examples. Persona prompting provides a domain-specific perspective and can produce more technically focused recommendations. Step-by-step prompting helps break the NLP problem into preprocessing, normalization, extraction, classification, and output-generation stages.

For the Ledgerly problem, prompts that explicitly define the required entities, normalization requirements, constraints, and expected output format are more useful for engineering implementation than a simple general-purpose prompt.

# Final Selected Prompting Technique
Based on the comparison, Few-shot Prompting combined with a structured engineering prompt is selected as the most suitable approach for the Ledgerly use case.

Providing representative payment notification examples helps the AI understand how heterogeneous notification formats should be mapped to a common standardized ledger structure.

# Refined / Final Prompt

Act as an NLP and Information Extraction engineer working on Ledgerly, a rule-based system for normalizing heterogeneous digital payment notifications for informal merchant ledger automation.

Design a deterministic NLP pipeline that converts notifications from different payment providers into a standardized ledger record.

The system must extract:

Transaction type
Amount
Payer or payee
Payment provider or payment mode
Transaction ID
Date and time
Transaction status
Consider variations such as:

"₹500 received from Ravi via UPI."

"Payment of Rs.750 credited to your account."

"UPI txn successful. Amount: INR 1200.00. Ref No: 123456."

Explain the preprocessing, normalization, pattern/rule design, entity extraction, transaction classification, handling of missing fields, and standardized output generation. Ensure that the approach is deterministic, explainable, computationally lightweight, and suitable for implementation in a merchant ledger system. Provide sample rules and standardized outputs for the given notification examples.

# Engineering Validation

The proposed prompting approach is validated against the actual Ledgerly engineering requirements. The final solution should be capable of:

Processing notifications with different sentence structures.
Recognizing different representations of currency values such as ₹, Rs., and INR.
Identifying transaction-related entities using deterministic rules.
Normalizing heterogeneous notification formats into a common schema.
Handling missing or unavailable information without generating unsupported values.
Producing a consistent ledger-ready output.
Remaining explainable and suitable for rule-based NLP implementation.
Supporting notifications from multiple digital payment providers.

# Conclusion

The experiment successfully demonstrated how different prompting techniques can influence AI-assisted engineering problem solving. Applying structured, few-shot, persona-based, comparative, and step-by-step prompts produced more focused and useful responses than a naïve prompt.

For the selected Ledgerly engineering problem, the refined prompting approach provided a more detailed and implementable solution for extracting and normalizing heterogeneous digital payment notifications into standardized merchant ledger records.

# OUTPUT

The prompts for the selected engineering problem were executed successfully using different prompting techniques, and the generated responses were compared and evaluated based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.

# RESULT

The different prompting techniques were successfully applied to the selected engineering problem. The comparison demonstrated that appropriate prompt design improves the quality and usefulness of AI-generated engineering solutions.
