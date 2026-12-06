# Applied AI Solutions for Business and Technology<br>
**Vinay Kumar Reddy Vippala**<br>
CIS 5523 - Applied AI: Solutions for Business and Technology<br>
Southwest Baptist University, Worldwide Campus<br>

---

## Reflection

### What I Learned Across All Modules<br>
Across these eight modules I worked through the complete machine learning lifecycle rather than a collection of isolated algorithms. Module 1 set the foundation with an end-to-end project: framing the problem, building a reproducible preprocessing pipeline, splitting data correctly, establishing baselines, and tuning with GridSearchCV and RandomizedSearchCV. Every module after that added a new model family while asking the same underlying question of how well a model will generalize to data it has never seen. Classification taught me that accuracy alone is misleading on imbalanced data and that precision, recall, F1 and ROC-AUC tell the real story. Support Vector Machines showed me how much feature scaling matters and what the kernel trick actually buys. Decision Trees made overfitting concrete and demonstrated how an ensemble of many weaker trees can outperform a single carefully tuned one. Dimensionality reduction proved that PCA is a trade-off rather than a free win, sometimes delivering a large speedup and sometimes slowing training down depending on the model. Neural networks introduced Keras and TensorFlow, callbacks such as early stopping, and TensorBoard for monitoring training. Natural Language Processing brought it together on unstructured text through tokenization, Bag-of-Words representation, and a Keras classifier for SMS spam detection. The most durable lesson was that disciplined evaluation matters more than the choice of algorithm.

### Skills I Developed<br>
Data preprocessing: cleaning, feature scaling, correct train and test splitting, and text preparation through lowercasing, punctuation and stopword removal, and tokenization<br>
Pipeline construction: reproducible Scikit-Learn pipelines that keep preprocessing and modeling together and guard against data leakage<br>
Model selection and tuning: cross-validation, GridSearchCV, RandomizedSearchCV, and reasoning about hyperparameters such as C, gamma, tree depth and network architecture<br>
Model evaluation: RMSE for regression, and accuracy, confusion matrices, precision, recall, F1 and ROC-AUC for classification, supported by learning curves to diagnose overfitting and underfitting<br>
Dimensionality reduction: PCA and t-SNE, and judging when the compute trade-off is justified<br>
Deep learning: Keras Sequential models, dense layers and activation functions, early stopping callbacks, and TensorBoard monitoring<br>
Natural Language Processing: Bag-of-Words with CountVectorizer, embedding layers, and binary text classification<br>
Visualization and communication: decision boundaries, decision tree diagrams, network architecture diagrams, training curves, and prediction versus actual comparisons<br>
Tooling: Python, Scikit-Learn, TensorFlow and Keras, NumPy, Pandas, Matplotlib, Graphviz, Google Colaboratory, and Git and GitHub<br>

### How These Projects Prepare Me for Real-World Machine Learning Work<br>
The habits these projects built transfer directly to production work. I learned to hold out test data honestly and to trust cross-validated results over a single lucky split, which is the difference between a model that demos well and one that survives contact with real users. I learned to read the confusion matrix behind an accuracy score, which matters enormously in business settings such as fraud detection or spam filtering where the cost of a false negative is nothing like the cost of a false positive. I learned to treat compute as a real constraint and to measure training time rather than assume it. I also practiced documenting every decision, from why a feature was scaled to why a hyperparameter was chosen, so that another engineer could reproduce the result. Finally, the SMS spam project ended with a working interface that takes a raw message and returns a prediction, which is the shape most real deployments take: a model is only useful once someone outside the notebook can use it.

## AI Statement<br>
I used generative AI throughout this course as a working partner rather than a replacement for my own reasoning. Inside Google Colaboratory I used Gemini to generate starting code for tasks such as the ROC-AUC curve in the classification project, the decision tree and random forest boundary visualizations in Module 4, the neural network architecture diagram in Module 6, and the Graphviz process flowchart and the interactive spam classifier interface in Module 7. I leaned on AI most heavily for debugging, including convergence warnings from LinearSVC, version and dependency errors, and the TensorBoard magic command that would not run as written. Just as importantly, I used AI to explain concepts in plain language when the textbook was dense, asking it to clarify what the kernel trick is doing, why feature scaling changes SVM performance so dramatically, and what the patience parameter controls in an early stopping callback. I treated every AI response as a draft rather than an answer. Module 3 was a useful lesson in exactly that: I accepted an AI-generated prediction versus actual visualization without checking it closely, and my instructor correctly pointed out that the chart did not make sense for Class 0. Since then I have made a habit of running generated code, reading its output critically, and confirming that it answers the question actually being asked before I keep it. All written reflections, explanations and conclusions in these notebooks are my own.

## Projects Completed in This Course<br>
Project 1 Chapter 1: Machine Learning Review<br>
Project 2 Chapter 3: Classification<br>
Project 3 Chapter 5: Support Vector Machines<br>
Project 4 Chapter 6: Decision Trees<br>
Project 5 Chapter 8: Dimensionality Reduction<br>
Project 6 Chapter 10: Artificial Neural Networks<br>
Project 7 Chapter 16: Natural Language Processing<br>

## Link to the Project Notebooks<br>
[Link to Project on Google](https://drive.google.com/drive/folders/1LWg4sQBywNYbUo0wJn_xbex3TdKbjkHY?usp=sharing)
