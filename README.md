# AI Fitness System
Full-stack AI fitness/nutrition assistant: calorie prediction, diet and workout plans, personal food database.
See Project_Documentation.md for details. Install deps from requirements.txt, set SECRET_KEY env var, run `python agent.py`.

## How to Run
```bash
pip install -r requirements.txt
# calorie model needs scikit-learn==1.8.0 (version it was saved with)
python agent.py
```
## Outputs (verified local run, 2026-12-29)
Calorie model (`random_forest_regressor.joblib`) prediction:
```text
input [{'Gender': 1, 'Age': 30, 'Height': 175.0, 'Weight': 70.0, 'Duration': 45, 'Heart_Rate': 140, 'Body_Temp': 36.6}]
predicted_calories 244.82
calories.csv (15000, 2) ['User_ID', 'Calories']
exercise.csv (15000, 8) ['User_ID', 'Gender', 'Age', 'Height', 'Weight', 'Duration']
nutrition.csv (8789, 77) ['Unnamed: 0', 'name', 'serving_size', 'calories', 'total_fat', 'saturated_fat']
```
Note: full agent app also needs tensorflow/smolagents/mcp/litellm and an LLM key for AI chat features.
