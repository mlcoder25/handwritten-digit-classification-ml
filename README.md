🧠 Handwritten Digit Classification

Production-Ready ML Workflow | PCA • KNN • SVM • Nested Cross-Validation

⸻

🚀 Project Summary

This project demonstrates a production-aware machine learning pipeline for handwritten digit classification (0–9) using the scikit-learn Digits dataset.

Rather than focusing only on accuracy, this project highlights:
	•	✅ Leakage-safe preprocessing
	•	✅ Proper train/test isolation
	•	✅ Hyperparameter tuning via GridSearchCV
	•	✅ Nested Cross-Validation (unbiased evaluation)
	•	✅ Bias–variance diagnostics using learning curves
	•	✅ Deployment-aware model comparison

This notebook reflects how ML models should be built in real-world production environments.

⸻

🎯 Business Framing

Digit classification is a simplified version of:
	•	Bank check processing
	•	Form digitization
	•	OCR systems
	•	Document automation

The objective:
Build a robust classification system that generalizes well to unseen data while preventing evaluation bias.

⸻

📊 Dataset
	•	1797 labeled digit samples (0–9)
	•	64 features per image (8×8 grayscale pixels)
	•	Multi-class classification problem

⸻

🏗️ End-to-End ML Workflow

1️⃣ Exploratory Data Analysis
	•	Visual inspection of digit samples
	•	Class distribution verification
	•	Feature structure analysis

2️⃣ Dimensionality Reduction (PCA)
	•	Explained variance analysis
	•	2D visualization of class separability
	•	Optional feature compression for deployment

3️⃣ Leakage-Safe Pipelines

All preprocessing steps are embedded inside Pipeline:

Pipeline([
    ('scaler', StandardScaler()),
    ('model', Classifier())
])

This prevents:
	•	Data leakage
	•	Inflated validation scores
	•	Unrealistic production performance

⸻

🔎 Model Development & Tuning

🔹 Model 1 — KNN
	•	Tuned n_neighbors
	•	Tuned weights
	•	Sensitive to scaling (handled in pipeline)

🔹 Model 2 — SVM (RBF Kernel)
	•	Tuned C
	•	Tuned gamma
	•	Strong nonlinear decision boundary

Hyperparameters optimized using:
	•	Stratified 5-Fold Cross-Validation
	•	GridSearchCV

⸻

🧪 Evaluation Strategy (Industry-Standard)

✅ Holdout Test Set

Final performance evaluated only once.

✅ Nested Cross-Validation

Used to avoid optimistic bias during hyperparameter tuning.

This ensures the reported performance reflects true generalization ability.

⸻

📈 Diagnostic Analysis

Learning curves used to analyze:
	•	Underfitting vs Overfitting
	•	Data sufficiency
	•	Variance behavior
	•	Model stability

Confusion matrices used to identify:
	•	Hard-to-classify digits
	•	Class-level performance differences

⸻

⚖️ Model Comparison Insights

Aspect	KNN	SVM (RBF)
Interpretability	Medium	Lower
Training Speed	Fast	Moderate
Inference Speed	Slower (distance-based)	Faster
Generalization	Strong	Very Strong
Deployment Scalability	Moderate	Better

The comparison reflects trade-offs between:
	•	Accuracy
	•	Latency
	•	Memory usage
	•	Scalability

⸻

🛠️ Tech Stack
	•	Python
	•	NumPy
	•	Pandas
	•	Matplotlib / Seaborn
	•	Scikit-learn
	•	PCA
	•	GridSearchCV
	•	Nested Cross-Validation

⸻

💡 What This Project Demonstrates

✔ Understanding of model evaluation bias
✔ Ability to build leakage-safe pipelines
✔ Proper hyperparameter tuning strategy
✔ Bias–variance analysis capability
✔ Clean ML experimentation workflow
✔ Production-oriented thinking

This is not just a model training notebook —
it reflects ML engineering discipline.

⸻

📌 Next Improvements
	•	Convert to Streamlit ML app
	•	Add model serialization (joblib)
	•	Benchmark inference latency
	•	Expand to MNIST (28×28 dataset)
	•	Deploy via FastAPI

⸻

👨‍💻 Author

Shibli Noman
Machine Learning & Data Science Enthusiast
Focused on building production-aware ML systems

