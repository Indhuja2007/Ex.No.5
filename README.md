

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios


## NAME : INDHUJA.K
## REG NO : 212225040133

# Aim:
To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

Chatgpt

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

# EXPERIMENT PROCEDURE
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

**STUDENT SUBMISSION FORMAT**
Each student/team should submit:
Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation



## Project Title:
Uncertainty-Aware Medical Image Segmentation Using Bayesian Deep Learning

## 1. Project Problem Statement

Medical image segmentation is used to identify and separate important regions in MRI images. Manual segmentation takes more time and requires expert knowledge. The aim of this project is to develop an AI-based system that can automatically identify and segment brain regions from MRI images and indicate uncertainty in its predictions.

## 2. Selected Engineering Scenario

**Scenario:** Brain MRI Image Segmentation.

**Problem:** Developing an AI-based system to identify and segment brain regions from MRI images using deep learning techniques.

## 3. Base Prompt (Naïve Prompt)

**Prompt:**
```text
How to segment brain MRI images using AI?
```

**Output:**

AI can be used to segment brain MRI images using deep learning models such as U-Net. The model learns from MRI images and produces segmentation masks to identify important regions.

## 4. Different Prompting Techniques

### Technique 1 – Straightforward Prompt

**Prompt:**
```text
Suggest a simple method to perform brain MRI image
segmentation using Python and deep learning.
```

**Output:**

Use a U-Net deep learning model for brain MRI segmentation. Collect MRI images and their corresponding masks, preprocess the images, train the model, and generate segmentation results.

### Technique 2 – Role Prompting

**Prompt:**
```text
Act as a deep learning expert. Explain how to develop
a brain MRI segmentation system using U-Net.
Include the required tools, steps, and expected output.
```

**Output:**

A brain MRI segmentation system can be developed using:

1. Python programming language.
2. PyTorch deep learning framework.
3. U-Net architecture.
4. MRI image dataset.
5. Image preprocessing.
6. Model training and testing.

The trained model generates segmentation masks from MRI images.

### Technique 3 – Step-by-Step Prompting

**Prompt:**
```text
Explain step-by-step how to develop a brain MRI
segmentation project using Python, PyTorch, and U-Net.
```

**Output:**

1. Collect brain MRI images and masks.
2. Load the dataset using Python.
3. Resize images to 256 × 256.
4. Preprocess the images.
5. Create a U-Net model.
6. Train the model using the dataset.
7. Test the model with new MRI images.
8. Display the original image and predicted segmentation mask.

### Technique 4 – Contextual Prompting

**Prompt:**
```text
Context:
I am developing a medical image segmentation project
using Python, Streamlit, PyTorch, and U-Net.

Problem:
I need to upload a brain MRI image and display its
segmentation result.

Suggest a suitable implementation approach.
```

**Output:**

Develop a Streamlit application with the following features:

1. Upload MRI images in PNG or JPG format.
2. Convert the uploaded image into grayscale.
3. Resize the image to 256 × 256.
4. Pass the image to the trained U-Net model.
5. Generate the predicted segmentation mask.
6. Display the original MRI image and predicted mask.

This approach provides a simple interface for demonstrating the segmentation model.

## 5. Comparison / Evaluation Table

| Prompting Technique | Relevance | Clarity | Completeness | Usefulness |
|---|---|---|---|---|
| Naïve Prompt | 2 | 2 | 2 | 2 |
| Straightforward Prompt | 4 | 4 | 3 | 4 |
| Role Prompting | 4 | 5 | 4 | 4 |
| Step-by-Step Prompting | 5 | 5 | 5 | 5 |
| Contextual Prompting | 5 | 5 | 5 | 5 |

*Note: Scores are illustrative evaluation values on a scale of 1 to 5.*

## 6. Analysis and Observations

- Naïve prompts generated only general information.
- Straightforward prompts provided direct solutions.
- Role prompting generated expert-oriented explanations.
- Step-by-step prompting provided a clear implementation procedure.
- Contextual prompting generated solutions based on the project requirements.
- Structured prompts produced more relevant and useful responses.

## 7. Final Selected Prompting Technique

**Selected Technique: Contextual Prompting**

Reason:

Contextual prompting is selected because it considers the project background, programming tools, and actual requirements. It provides more relevant suggestions for developing the medical image segmentation application.

## 8. Refined / Final Prompt

```text
Act as an AI and deep learning project assistant.

I am developing a project titled
"Uncertainty-Aware Medical Image Segmentation
Using Bayesian Deep Learning".

My project uses Python, Streamlit, PyTorch,
and U-Net architecture.

Help me develop a system that:
1. Uploads brain MRI images.
2. Preprocesses the uploaded images.
3. Performs image segmentation using U-Net.
4. Displays the predicted segmentation mask.
5. Explains how uncertainty estimation can be
   incorporated into the model.

Provide beginner-friendly explanations and
step-by-step implementation guidance.
```


## 9. Engineering Validation

The proposed approach was demonstrated using a Python-based Streamlit application. MRI images were uploaded and preprocessed before being passed to the U-Net model. The model generated segmentation masks, which were displayed alongside the original images.

The prototype demonstrates the basic segmentation workflow. Further testing with suitable validation data is required to evaluate segmentation accuracy and uncertainty estimation.

# OUTPUT
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/f25a741a-d24b-41ff-aff4-ed2885adcf22" />

## Conclusion

Different prompting techniques were successfully applied to the selected engineering problem of brain MRI image segmentation. The experiment showed that contextual and step-by-step prompting techniques provide clearer, more relevant, and useful solutions compared to naïve prompting.

# RESULT

The prompts for the selected engineering problem were executed successfully using different prompting techniques, and their responses were compared and analyzed.





