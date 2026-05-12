#program 6
import numpy as np
import matplotlib.pyplot as plt

# Data
x = np.linspace(0, 10, 50)
y = np.sin(x) + np.random.randn(50) * 0.1

# Function
def lwr(test, x, y):
    w = np.exp(-(x - test)**2)   # weights
    ans = np.sum(w * y) / np.sum(w)
    return ans

# Prediction
x_test = np.linspace(0, 10, 100)
y_pred = []

for i in x_test:
    y_pred.append(lwr(i, x, y))

# Graph
plt.scatter(x, y, label="Training Data")
plt.plot(x_test, y_pred, color='red', label="LWR Curve")

plt.xlabel("X")
plt.ylabel("Y")
plt.title("Locally Weighted Regression")

plt.legend()
plt.grid()

plt.show()


#Program 7
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.datasets import fetch_openml
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import PolynomialFeatures
from sklearn.pipeline import make_pipeline

# -------- Linear Regression --------

data = fetch_openml(name="boston", version=1, as_frame=True)

X = data.data[["RM"]]
y = data.target.astype(float)

x_train, x_test, y_train, y_test = train_test_split(X, y)

model = LinearRegression()

model.fit(x_train, y_train)

y_pred = model.predict(x_test)

plt.scatter(x_test, y_test, label="Actual")
plt.plot(x_test, y_pred, color="red", label="Predicted")

plt.xlabel("Rooms")
plt.ylabel("Price")
plt.title("Linear Regression")

plt.legend()
plt.grid()
plt.show()


# -------- Polynomial Regression --------

url = "https://archive.ics.uci.edu/ml/machine-learning-databases/auto-mpg/auto-mpg.data"

cols = [
    "mpg",
    "cylinders",
    "displacement",
    "horsepower",
    "weight",
    "acceleration",
    "model_year",
    "origin"
]

data = pd.read_csv(url, sep=r"\s+", names=cols, na_values="?")

data = data.dropna()

X = data[["displacement"]]
y = data["mpg"]

x_train, x_test, y_train, y_test = train_test_split(X, y)

model = make_pipeline(
    PolynomialFeatures(2),
    LinearRegression()
)

model.fit(x_train, y_train)

y_pred = model.predict(x_test)

plt.scatter(x_test, y_test, label="Actual")
plt.scatter(x_test, y_pred, color="red", label="Predicted")

plt.xlabel("Displacement")
plt.ylabel("MPG")
plt.title("Polynomial Regression")

plt.legend()
plt.grid()
plt.show()

#Program 8
import matplotlib.pyplot as plt

from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier, plot_tree

# Load data
data = load_breast_cancer()

X = data.data
y = data.target

# Split data
x_train, x_test, y_train, y_test = train_test_split(X, y)

# Train model
model = DecisionTreeClassifier()

model.fit(x_train, y_train)

# Accuracy
print("Accuracy:", model.score(x_test, y_test))

# Predict one sample
result = model.predict([x_test[0]])

if result == 1:
    print("Benign")
else:
    print("Malignant")

# Draw tree
plt.figure(figsize=(15,10))

plot_tree(model, filled=True)

plt.title("Decision Tree")
plt.show()


#Program 9
import matplotlib.pyplot as plt

from sklearn.datasets import fetch_olivetti_faces
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.naive_bayes import GaussianNB
from sklearn.metrics import classification_report, confusion_matrix

# Load dataset
data = fetch_olivetti_faces()

X = data.data
y = data.target

# Split data
x_train, x_test, y_train, y_test = train_test_split(X, y)

# Train model
model = GaussianNB()

model.fit(x_train, y_train)

# Predict
y_pred = model.predict(x_test)

# Accuracy
print("Accuracy:", model.score(x_test, y_test))

# Classification Report
print("\nClassification Report:\n")

print(classification_report(
    y_test,
    y_pred,
    zero_division=1
))

# Confusion Matrix
print("\nConfusion Matrix:\n")

print(confusion_matrix(y_test, y_pred))

# Cross Validation
score = cross_val_score(model, X, y, cv=5)

print("\nCross Validation Accuracy:", score.mean())

# Show images
fig, ax = plt.subplots(3, 5, figsize=(12,8))

for i, a in enumerate(ax.ravel()):

    a.imshow(x_test[i].reshape(64,64), cmap="gray")

    a.set_title(
        f"True:{y_test[i]}\nPred:{y_pred[i]}"
    )

    a.axis("off")

plt.show()


#program 10
import matplotlib.pyplot as plt

from sklearn.datasets import load_breast_cancer
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
from sklearn.metrics import confusion_matrix, classification_report

# Load dataset
data = load_breast_cancer()

X = data.data
y = data.target

# Scale data
X = StandardScaler().fit_transform(X)

# K-Means model
model = KMeans(n_clusters=2)

# Predict clusters
y_pred = model.fit_predict(X)

# Confusion Matrix
print("Confusion Matrix:\n")

print(confusion_matrix(y, y_pred))

# Classification Report
print("\nClassification Report:\n")

print(classification_report(
    y,
    y_pred,
    zero_division=1
))

# PCA for graph
pca = PCA(n_components=2)

X_pca = pca.fit_transform(X)

# -------- Graph 1 --------

plt.figure(figsize=(8,6))

plt.scatter(
    X_pca[:,0],
    X_pca[:,1],
    c=y_pred
)

plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")

plt.title("K-Means Clustering")

plt.grid()

plt.show()

# -------- Graph 2 --------

plt.figure(figsize=(8,6))

plt.scatter(
    X_pca[:,0],
    X_pca[:,1],
    c=y
)

plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")

plt.title("True Labels")

plt.grid()

plt.show()

# -------- Graph 3 --------

plt.figure(figsize=(8,6))

plt.scatter(
    X_pca[:,0],
    X_pca[:,1],
    c=y_pred
)

# Centroids
centers = pca.transform(model.cluster_centers_)

plt.scatter(
    centers[:,0],
    centers[:,1],
    color="red",
    marker="X",
    s=200
)

plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")

plt.title("K-Means with Centroids")

plt.grid()

plt.show()