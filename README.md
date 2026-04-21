# Code Explanation

This script performs a rigorous comparison between two AI models (GPT-4o and GPT-51) by assessing how consistently they grade items and how well those grades predict student outcomes.

## 1. Data Ingestion & Integration

The script reads three datasets: two AI-generated QA reports and one master file containing ground-truth outcomes (`next_lesson_attended` and `m1_retained`). It uses `pandas` to merge these files based on a common identifier, `record_id`, ensuring each lesson's score is mapped to its corresponding outcome.

## 2. Reliability Block (Inter-Rater Agreement)

This section assesses whether the two AI models "see" the same patterns in the data.

- **Methodology:** It computes the Percentage Agreement and Cohen's Kappa (κ) coefficient for 16 rubric items.
- **Interpretation:** It applies the Landis & Koch scale to categorize the agreement level. This is crucial for determining if the models are robust enough to replace human raters or if they suffer from high variance between versions.

## 3. Predictive Usefulness Block

This section determines if the AI scores have "meaning" in the real world.

- **Correlation Analysis:** It calculates the Pearson correlation coefficient (*r*) between the AI scores and the binary outcomes (Attendance and Retention).
- **Consistency Check:** The script validates if both models correlate with outcomes in the same direction (e.g., both models agreeing that a high score on a specific item leads to higher retention).

## 4. Deep Dive (Lift Analysis)

The script isolates specific items (e.g., `"Revision of Previous Class"`) to calculate Lift.

- **What is Lift?** It calculates the difference between the mean outcome for a specific score (0 or 1) and the global baseline.
- **Purpose:** This tells you the "added value" of a feature. For example, if students who get a `"1"` on an item have a 10% higher retention rate than the average, the item is considered a high-performing predictive signal.

---

# Setting Up Your Environment

To ensure you can run this script without dependency conflicts, follow these steps to create an isolated Python environment.

### Step 1: Initialize a Virtual Environment (`venv`)

Open your terminal in the directory where your script is located:

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux::**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 2: Install Required Dependencies

Ensure you have a requirements.txt file in your folder containing:

pandas>=2.0.0
numpy>=1.24.0
scikit-learn>=1.2.0

Then, run the following command in your active terminal:

```bash
pip install -r requirements.txt
```

### Step 3: Run the Analysis

Once the installation is complete, run the script:

```bash
python your_script_name.py
```



