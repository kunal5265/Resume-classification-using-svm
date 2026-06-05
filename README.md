Resume Classification Using SVM
Overview
This project is an NLP-based Resume Classification System that automatically classifies resumes into different job categories using Machine Learning techniques. The system uses TF-IDF Vectorization for feature extraction and Support Vector Machine (LinearSVC) for classification.
The model is trained on a dataset containing 2484 resumes across multiple professional domains such as HR, Banking, Engineering, Sales, Finance, Healthcare, Information Technology, and more.

Features
	•	Resume text preprocessing
	•	TF-IDF feature extraction
	•	Multi-class resume classification
	•	Support Vector Machine (LinearSVC) model
	•	Performance evaluation using Accuracy, Precision, Recall, and F1-Score
	•	Classification report generation

Dataset Information
Dataset Size: 2484 resumes
Columns:
	•	ID
	•	Resume_str (Resume Text)
	•	Resume_html
	•	Category (Target Label)
The dataset contains resumes from multiple professional domains used for supervised machine learning classification.

Technologies Used
	•	Python
	•	Pandas
	•	NumPy
	•	Scikit-learn
	•	Jupyter Notebook
	•	NLP (TF-IDF)

Machine Learning Pipeline
	1	Load Resume Dataset
	2	Extract Resume Text and Category Labels
	3	Convert Text into Numerical Features using TF-IDF
	4	Split Dataset into Training and Testing Sets
	5	Train LinearSVC Classifier
	6	Evaluate Model Performance
	7	Generate Classification Report

Model Used
Support Vector Machine (LinearSVC)
Reason for choosing SVM:
	•	Effective for high-dimensional text data
	•	Performs well on multi-class classification tasks
	•	Provides better performance than several baseline models for resume classification

Results
Model Accuracy: Approximately 73%
Evaluation Metrics:
	•	Accuracy
	•	Precision
	•	Recall
	•	F1-Score
The model successfully classifies resumes into their respective job categories with good overall performance.

Project Structure
Resume_Classification_Using_SVM.ipynb
Resume.csv
README.md

Future Improvements
	•	Advanced text preprocessing
	•	Hyperparameter tuning
	•	Candidate ranking based on job descriptions
	•	Resume-job matching system
	•	Transformer-based models such as BERT and RoBERTa

Conclusion
A Resume Classification System was developed using Natural Language Processing and Machine Learning techniques. TF-IDF Vectorization was used for feature extraction and LinearSVC (Support Vector Machine) was used for classification. The model achieved approximately 73% accuracy on the test dataset and demonstrated effective classification of resumes across multiple professional categories.
