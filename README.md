# Tom Parrott

I’m studying for an **MSc in Advanced Artificial Intelligence at Newcastle University**. I hold a BSc in Computer Science (Machine Learning and Artificial Intelligence) from the University of London.

I’m looking for roles in **machine learning, data science and research engineering**. My work spans medical imaging, natural language processing and predictive modelling. I’m particularly interested in where models fail and how to make those failures visible to the people using them.

## Machine learning and data science

### [Deep learning for mammography](https://github.com/tomnparrott/CM3070-Final-Project-Deep-Learning-in-Breast-Cancer-Detection)

For my final-year project, I built a PyTorch pipeline to classify mammograms from CBIS-DDSM. I fine-tuned ResNet-18, split the data by patient to prevent leakage and wrote automated tests for reproducibility.

The model achieved a **test ROC AUC of 0.745**. To explore the trade-off between missed cases and false positives, I built a Streamlit dashboard where users can adjust the decision threshold, compare performance across subgroups and inspect misclassifications with Grad-CAM overlays.

### Natural language processing

- **SMS spam detection** — Fine-tuning DistilBERT improved the spam-class F1 score from **0.855 to 0.980** over my TF-IDF and Naive Bayes baseline. I compared runtime alongside precision and recall to assess the cost of that improvement.
- **Sentiment analysis** — I used training and validation curves to investigate overfitting in neural networks, comparing dropout with weight regularisation. My final Keras model achieved **88.3% test accuracy** on IMDb reviews.

### House price modelling in North East England

I combined HM Land Registry sales, energy performance certificates and ONS postcode data. I used cross-validation to compare linear, polynomial and ridge regression, then examined residuals and errors in pounds to identify where the estimates were least reliable.

### Algorithms and simulation

- **Evolutionary AI** — I used a genetic algorithm to evolve simulated creatures in PyBullet. I compared fitness across random seeds and replayed the strongest candidates to see how they climbed a mountain.
- **Model implementation** — I wrote k-nearest neighbours from scratch in Python and compared it with a decision tree using five-fold cross-validation. In C++, I implemented linear regression in an object-oriented application for visualising and forecasting time series.

## TutorBloom

I run an online tutoring business and am building its platform with **Next.js, TypeScript and Supabase (PostgreSQL)**. A single lesson connects three users with different needs. A parent manages payment, a tutor schedules and delivers the session, and a student joins the classroom and reviews the recording.

- **Scheduling** — Booking and rescheduling across time zones, with tutor availability and support for individual and group lessons.
- **Live classroom** — Agora video, a shared whiteboard, real-time collaboration and recording playback.
- **Payments** — Stripe invoices, subscriptions and account balances. I wrote tests to check that repeated payment notifications credit a top-up only once.

## Football analytics

I used FBref data, pandas and Matplotlib in Jupyter to compare Manchester City’s possession with the rest of the Premier League in 2017/18 and 2023/24. I also built an Express and MySQL app to explore expected goals, finishing and home advantage.

[Connect with me on LinkedIn](https://www.linkedin.com/in/tomparrott/)
