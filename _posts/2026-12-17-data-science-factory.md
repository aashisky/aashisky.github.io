---
layout: post
title: "The Data Science Factory"
date: 2026-12-17 10:00:00 +0530
---

In my [last post]({{ "/software-factory.html" | relative_url }}) I wrote about the software factory, the idea of turning the steps of shipping code into an automated pipeline. When I started reading about how the same idea works for machine learning, I realised it gets a lot more complicated.

In normal software, if you run the same code twice you get the same program. In machine learning, the result depends on the code and also on the data. Change the data and you get a different model, even if you didn't touch a single line of code.

## The famous small box

In 2015, a group of engineers at Google published a paper called "Hidden Technical Debt in Machine Learning Systems." It has a diagram that a lot of people in the field know well. In the middle is a tiny box labelled "ML Code." Around it are much bigger boxes for things like data collection, data checks, feature extraction, serving and monitoring.

The diagram makes a simple point. The model is only a small part of a real ML system. Most of the work, and most of the things that break, sit in the parts around it. The paper calls this hidden technical debt, because these problems pile up quietly until they become expensive to fix.

## What makes it harder

Data changes over time. New rows come in, old ones get corrected, and someone fixes a bug in how a column is calculated. If you don't record which version of the data trained a model, you can't explain or repeat that model later.

Tests work differently too. You can't check that a model returns exactly 42. You check that accuracy stays above a set level, or that the incoming data still looks like the data the model was trained on.

And models get worse on their own. This is called drift. A model that predicts customer behaviour well in January can slowly get worse as people's habits change, even though nobody touched it.

## The pipeline for models

The pipeline has the same shape as the software one, with a few extra stations:

```
new data → validate → train → evaluate → register → deploy → monitor
```

The big difference comes after the last step. When monitoring spots a drop in performance, the pipeline runs again on fresh data and produces a new model.

Google's MLOps guide describes three levels of how mature this setup is. At level 0, everything is manual. Someone trains a model in a notebook and hands the file over to be deployed. At level 1, training is automated, so the model can retrain on new data without anyone running it by hand. At level 2, the pipeline itself is built, tested and deployed with CI/CD, just like normal software. Most student projects sit at level 0, and that's fine. The useful part is knowing what the next step looks like.

## Tools for each job

- **DVC** (Data Version Control) tracks datasets alongside your Git repo, so you always know which data trained which model.
- **MLflow** records experiments: the settings you used, the scores you got, and the model files.
- **Feast** is a feature store, a shared place to keep model inputs so different models can reuse them.
- **Evidently** checks for data drift and model quality once a model is live.

## A small example

This is what experiment tracking looks like with MLflow. You wrap your training code in a run, and it logs everything you need to compare results later:

```python
import mlflow
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score

with mlflow.start_run():
    model = RandomForestClassifier(n_estimators=200, max_depth=8)
    model.fit(X_train, y_train)
    acc = accuracy_score(y_test, model.predict(X_test))

    mlflow.log_param("n_estimators", 200)
    mlflow.log_param("max_depth", 8)
    mlflow.log_metric("accuracy", acc)
    mlflow.sklearn.log_model(model, "model")
```

Run it a few times with different settings and MLflow gives you a table of every attempt. No more files called `model_final_v3_really_final.pkl`.

Versioning the dataset with DVC takes a few commands:

```bash
dvc add data/train.csv
git add data/train.csv.dvc data/.gitignore
git commit -m "Track training data with DVC"
```

Git now stores a small file that points to the exact version of the data, while the data itself lives somewhere better suited to large files.

## Why it matters

When a model makes decisions about real people, like who gets a loan or which job applications get shortlisted, people will eventually ask how it was trained and on what data. A data science factory makes that question much easier to answer, because every dataset, experiment and model version is already on record.

## Wrapping up

The software factory is about the path code takes to users. The data science factory adds two more things to track, the data and the model, and both keep changing after you ship. Moving from level 0 to level 1 is a good goal for anyone starting out, and tools like DVC and MLflow make the first step pretty approachable.

## References

1. D. Sculley et al., [Hidden Technical Debt in Machine Learning Systems](https://papers.nips.cc/paper/5656-hidden-technical-debt-in-machine-learning-systems), NeurIPS 2015
2. Google Cloud, [MLOps: Continuous delivery and automation pipelines in machine learning](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
3. [DVC](https://dvc.org)
4. [MLflow](https://mlflow.org)
5. [Feast](https://feast.dev)
6. [Evidently](https://www.evidentlyai.com)
