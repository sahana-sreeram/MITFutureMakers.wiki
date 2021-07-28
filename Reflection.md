### July 7, 2021
Today, we attended a seminar by Dr. David Kong about Leadership and Storytelling. I was so inspired by the stories by the two guest speakers that Dr. Kong shared  - they were extremely powerful and allowed every single member of the audience to relate and empathize. After this, we went into small groups to try and create our own unique stories. Ultimately, I was able to learn more about all of the inspiring members in the FutureMakers program, and I learned that everyone has their own special "story of self." Stories break down barriers and allow for more inclusive environments.

### July 8, 2021
_Completed "Project 1" - Iris Dataset Tree model_
1. Supervised models utilize labelled data and they learn from feedback. Can be classification/regression models. Unsupervised models learn only from input data (therefore, not labelled), and learn from patterns. Can be clustering models.
2. Scikit-learn cannot produce visualizations by itself; rather, it uses libraries such as pandas, graphviz, and matplotlib to display data

In the head mentor lesson, we discussed the different stages of ML model creation and the three necessities of ML. Below is the process of creating an ML model:
Raw Data --> Data Preprocessing (standardization, data augmentation) --> Machine Learning Algorithm (data splitting, train/validate/parameters) --> Model Evaluation (evaluate efficacy with test set)
We also attended a seminar by Salila Yoon, which was about the importance of fostering an inclusive environment, and how to do so.

### July 9, 2021
We learned more about Deep Learning, and the differences between traditional ML and DL. One of the interesting bits of today's lesson was that Deep Learning is starting to become more prevalent due to three factors: Availability of data, improved algorithms, and improved technology (i.e. cloud computing infrastructure with AWS or IBM Cloud)

 **Reflection activity: Think about a real-world problem and see if you can find a dataset that has the characteristics of the data of that problem.**
1. Problem: vulnerabilities in systems that are prone to breaches/exploitation. Real world example: Solarwinds hack from a couple months ago
2. Dataset: As an example, I just found a Kaggle Dataset that contains common vulnerabilities (https://www.kaggle.com/andrewkronser/cve-common-vulnerabilities-and-exposures)
3. Solution: A deep learning model could be used to catch security vulnerabilities in system. This automatic detection model could potentially find/patch vulnerabilities before they are exploited
4. DL algorithm: Convolutional Neural Networks (CNNs) - are used extensively for detecting anomalies

### July 12, 2021
1. What are tensors and how are they used in Machine Learning?
- Tensors are "containers" that can hold data. They are similar to matrices, but differ in the sense that matrices are strictly 2-dimensional, while tensors can be any dimension. They are used in ML as data structures used by neural networks.
2. Observations about TensorFlow from the tutorial: TensorFlow is being updated by the community so often that following tutorials from even a couple of years ago can be challenging due to the amount of updates that occur in the time period. The platform itself is very intuitive and not impossible to use. 

### July 14, 2021
We learned about Convolutional Neural Networks and how they are structured. The layers of a CNN are comprised of a convolution layer, an activation layer, a pooling layer, and a fully connected layer, which helps find the correct output. I also followed a tutorial to build a CNN to recognize digits using a Kaggle tutorial and dataset.

### July 15, 2021
Day 10: Learned about Algorithmic Bias and Datasets. We explored the 6 types of bias (sample, exclusion, measurement, observer, association, recall), as well as some examples. Most importantly, we discussed considerations for non-biased algorithms (data governance, model evaluation should have generalization across groups, include diversity in the taskforce, ethics education).
We also attended a seminar by Crabwalk, where we learned about the 5-Step framework to setting and accomplishing goals!

### July 16, 2021
Day 11: By going further in depth with CNNs, I was able to gain more of a conceptual understanding of how they work. In the mentor session, we learned about the architecture of the CNN model (input, CONV, flatten, fully-connected layer), as well as how to adjust the kernel/filter. This allowed me to understand the MNIST dataset project better and work on completing Project 4 as well. 

### July 19, 2021
Day 14: We learned about another integral part of ML models and Neural Networks: loss functions. By definition, a loss function is the measure of error between the actual and model's predicted values. In application, loss functions allow for evaluation of the model. We went in depth into the regression (MSE, MSLE, MAE) and classification (Cross-entropy, Squared Hinge loss) loss functions, both of which are types of supervised Machine Learning. Learning about loss functions also allowed me to understand more of the code from past tutorials. 

### July 20, 2021
Day 15: We went further in depth with activation functions and when to use each function. 
- Advantages of ReLU: prevents the "vanishing gradient" problem, is easy to implement and requires only the max() function, easy to implement because of its properties of linearity, therefore making it reliable and popular
- Use-case of ReLU: ReLU is often used with CNNs (and with image data) because it is easy to implement with large amounts of data, takes less computational power, and is more reliable than sigmoid. 

### July 21, 2021
Day 16: Had a discussion on ethics-driven ML, which included the tradeoff between accuracy and fairness, insight into why some companies don't disclose algorithmic details, and ML explainability. 
- Worked on a classifier Neural Network which used facial images as input data and outputted the gender of the person in the image. The tutorial was very helpful because it went in-depth into examining the dataset and interpreting error.

### July 23, 2021
- Learned about how to prevent overfitting through regularizing, reducing model complexing, and employing dropout
- Put these into practice by creating an overfitted model and using the above methods to minimize the overfitting and create an overall better model

### July 26, 2021
Day 21: Autoencoders
- Autoencoders are a type of neural network that learn data representation through unsupervised methods. They are closely related to CNNs, since they utilize image data as well.
- Features of Autoencoders: data-specific, lossy, automatic learning, contains an encoder, decoder, and latent space (hidden layer)
- Applications of Autoencoders: Dimensionality reduction, denoising/adding noise to data, feature estimation, GANs

### July 27, 2021
Day 22: Affective Computing aka "Emotion AI"
- Key Question: "What if we could build AI systems that could understand people's cognitive states?"
- Affective AI can be used in areas like preventing emotion/feeling-induced accidents and predicting outcomes
- AI cannot be emotive, but it can be emotionally intelligent

### July 28, 2021
Day 23: Natural Language Processing: The study of computational treatment of human language
- Applications of NLP: sentiment analysis, chatbots, speech recognition, translation, automated summarization of text
- Data preprocessing for NLP includes: converting text into encoded vector, noise removal, removal of stopwords, generation of clean ASCII text
- Can use lemmatization
- Feature extraction employs 'Bag of Words' and TF-IDF for vectorization
- Types of models for NLP: Transformer, RNN, LSTM Network


