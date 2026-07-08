# Auto_Tagging_Support_Tickets_with_LLM

## 📌 Project Overview

This project demonstrates how Large Language Models (LLMs) can automatically classify customer support tickets into relevant categories using prompt engineering. The system compares Zero-Shot and Few-Shot prompting techniques with the Google Gemini API and predicts the top 3 most probable tags for each support ticket.

This project was developed as Task 5 of the DevelopersHub Corporation AI/ML Internship.

## 🎯 Objective
Automatically classify free-text customer support tickets.
Compare the performance of Zero-Shot and Few-Shot prompting.
Generate the Top 3 most probable tags for every ticket.
Demonstrate prompt engineering for LLM-based text classification.

## 📂 Dataset

Dataset: Customer Support Tickets Dataset

The dataset contains customer support ticket descriptions in free-text format.

Example fields include:

Ticket Description
Ticket Type
Priority
Customer Satisfaction Rating

## 🛠️ Technologies Used
Python
Google Gemini API
Google GenAI SDK
Pandas
Prompt Engineering
Jupyter Notebook

## 🚀 Features
Load customer support ticket dataset
Zero-Shot text classification
Few-Shot text classification
Prompt engineering with Gemini
Predict Top 3 tags for each ticket
Export predictions to CSV
Compare Zero-Shot and Few-Shot outputs

## 🧠 Prompting Techniques
Zero-Shot Prompting

The model classifies tickets without seeing any examples, relying only on task instructions.

Few-Shot Prompting

The model is provided with example tickets and their expected tags before classifying new tickets, improving consistency and prediction quality.

## 🏷️ Candidate Tags

Example support categories used in this project:

Technical Issue
Billing
Refund
Account Access
Password Reset
Shipping
Product Inquiry
Complaint
Feature Request
Bug Report

## 📊 Workflow
Load the support ticket dataset.
Define candidate support tags.
Generate predictions using Zero-Shot prompting.
Generate predictions using Few-Shot prompting.
Store the Top 3 predicted tags.
Compare the outputs of both prompting techniques.
Save the results to a CSV file.

## 📌 Results
Successfully classified customer support tickets using a Large Language Model.
Compared Zero-Shot and Few-Shot prompting techniques.
Generated the Top 3 predicted tags for each support ticket.
Demonstrated how prompt engineering improves text classification performance.

## 🎯 Skills Gained
Prompt Engineering
Large Language Models (LLMs)
Google Gemini API
Zero-Shot Learning
Few-Shot Learning
Multi-Class Text Classification
Text Processing
AI-Powered Customer Support Automation

## 👨‍💻 Author

Muhammad Usman