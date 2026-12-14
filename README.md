# Tom Parrott

I’m studying for an **MSc in Advanced Artificial Intelligence at Newcastle University**. I did my BSc in Computer Science at the University of London, specialising in Machine Learning and Artificial Intelligence.

I’m looking for roles in **machine learning, data science and research engineering**. One of the things I enjoy most about building models is working out where they go wrong. That’s been a common thread in my projects, from classifying mammograms to estimating house prices.

## Machine learning and data science

### [Deep learning for mammography](https://github.com/tomnparrott/CM3070-Final-Project-Deep-Learning-in-Breast-Cancer-Detection)

For my final-year project, I fine-tuned ResNet-18 in PyTorch to classify mammograms from CBIS-DDSM. I kept all images from each patient in the same data split to prevent leakage and wrote automated tests to check that I could reproduce my results.

The model achieved a **test ROC AUC of 0.745**. I wanted to see which cases it missed and how that changed as I adjusted the decision threshold. I built a Streamlit dashboard to explore the trade-off between missed cases and false positives, compare results across subgroups and inspect individual predictions using Grad-CAM overlays.

### Natural language processing

For **SMS spam detection**, I started with a Naive Bayes classifier using TF-IDF features. Fine-tuning DistilBERT on the same task took considerably longer, but improved the F1 score for spam from **0.855 to 0.980**. I compared precision, recall and runtime to see what I gained from the extra computation.

I also trained a neural network to classify **IMDb reviews** as positive or negative. I used training and validation curves to spot overfitting and compared dropout with weight regularisation. My final Keras model achieved **88.3% test accuracy**.

### House price modelling in North East England

I chose the North East for this project because it’s where I live. I combined sales records from HM Land Registry with energy performance certificates and ONS postcode data, then used cross-validation to compare linear, polynomial and ridge regression.

I was particularly interested in how far off the estimates were in pounds, so I examined the residuals and looked more closely at the properties with the largest prediction errors.

### Algorithms and simulation

In PyBullet, I used a **genetic algorithm** to evolve simulated creatures that could climb a mountain. I compared fitness across runs with different random seeds and replayed the best-performing creatures to see how they moved.

I’ve also implemented **k-nearest neighbours** from scratch in Python and compared it with a decision tree using five-fold cross-validation. In C++, I implemented linear regression from scratch as part of an object-oriented application for visualising and forecasting time series.

## TutorBloom

Alongside my MSc, I run TutorBloom, an online tutoring business. I’m building our lesson platform using **Next.js, TypeScript and Supabase (PostgreSQL)**.

We work with families in different time zones, so the booking system needs to show parents and students when a tutor is available in their local time. It handles bookings and rescheduling for both individual and group lessons. In the classroom, tutors and students can work together on a shared whiteboard during an Agora video call and revisit the recording afterwards.

I integrated Stripe for invoices, subscriptions and account top-ups. I wrote tests to make sure a parent’s balance is only credited once, even if Stripe sends the same payment notification twice.

## Football analytics

I wanted to see how Manchester City’s share of possession compared with the rest of the Premier League in 2017/18 and 2023/24. I analysed FBref data in a Jupyter notebook using pandas and Matplotlib. I also built an Express and MySQL app to explore expected goals, finishing and home advantage.

[Connect with me on LinkedIn](https://www.linkedin.com/in/tomparrott/)
