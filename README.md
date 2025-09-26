# 🌳 Decision Tree Classifier from Scratch

This project demonstrates how to build a **Decision Tree Classifier** from scratch in **Python** using only core libraries and basic tools like NumPy and Pandas — without relying on scikit-learn's built-in classifiers.

The model is trained and tested on the popular **Iris dataset**, and includes a clean implementation of:
- Information gain
- Gini index and entropy
- Recursive tree building
- Prediction and tree traversal

---

## 📌 Key Features

- Pure Python implementation (no external ML libraries for training)
- Custom-built `Node` and `DecisionTreeClassifier` classes
- Support for both **Gini Index** and **Entropy** criteria
- Handles arbitrary depth and minimum split constraints
- `print_tree()` function for visualizing the trained decision tree
- Uses `train_test_split` and `accuracy_score` from scikit-learn for evaluation only

---

## 📁 Dataset

- **Dataset**: [Iris Dataset](https://archive.ics.uci.edu/ml/datasets/iris)
- **Source**: Local CSV file (`iris.data.csv`)
- **Features**:
  - `sepal_length`
  - `sepal_width`
  - `petal_length`
  - `petal_width`
- **Target**:
  - Iris class (`Iris-setosa`, `Iris-versicolor`, `Iris-virginica`)

---

## 📂 Project Structure

📦 decision-tree-iris
│
├── 📄 decision_tree_classifier.py # Main implementation
├── 📄 iris.data.csv # Dataset file
└── 📄 README.md # This file


---

## ▶️ How to Run

### 1. Clone the repository
```bash
git clone https://github.com/your-username/decision-tree-iris.git
cd decision-tree-iris
Install dependencies

This project uses only standard libraries and:

numpy

pandas

matplotlib (optional for visualization)

scikit-learn (only for data splitting and evaluation)

Install with:
pip install numpy pandas matplotlib scikit-learn

3. Run the script
python decision_tree_classifier.py

🔍 Key Components
✅ Custom Classes

Node: Represents a node in the decision tree (either a leaf or internal node)

DecisionTreeClassifier:

fit(): Trains the model

predict(): Makes predictions

print_tree(): Visualizes the decision logic

📊 Evaluation

Data is split into train/test using train_test_split

Model is evaluated using accuracy_score

🛠️ Future Improvements

Add pruning to prevent overfitting

Add support for regression trees

Visualize the tree graphically using Graphviz or matplotlib

Export model as JSON for reusability

📝 License

This project is licensed under the MIT License
.

🤝 Acknowledgements

Iris Dataset - UCI ML Repository

Decision Tree logic based on theoretical foundations of ID3/CART algorithms

