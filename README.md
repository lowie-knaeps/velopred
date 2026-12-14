# Velopred

**Predicting professional cycling race outcomes with machine learning.**

Bachelor project at Karel de Grote University of Applied Sciences (KdG),
nominated for best bachelor project in my specialisation.

## What it does

Velopred combines historical race and rider data with a machine-learning
model to predict cycling race outcomes, served through a web application
instead of living in a notebook.

## Stack

- **Python · scikit-learn · FastAPI** — prediction service
- **PHP · Laravel** — backend / API
- **React** — frontend
- **MySQL** — data storage

## Architecture

```
React frontend  ->  Laravel API  ->  FastAPI prediction service
                          |
                        MySQL
```

The Laravel backend owns the application data and API, while the Python
service is responsible for the machine-learning model and predictions.
Keeping the model behind its own API means it can be retrained or
replaced without touching the rest of the application.

## Background

Built as my bachelor project in Multimedia & Creative Technology (KdG),
combining my interest in cycling with software engineering and applied
machine learning: collecting and cleaning race data, engineering
features, training a model with scikit-learn, and integrating it into a
real full-stack application.

## Author

Lowie Knaeps — junior backend & applied-AI developer, Mol / Antwerp, Belgium.
[GitHub](https://github.com/lowie-knaeps) ·
[LinkedIn](https://www.linkedin.com/in/lowie-knaeps-134b91251)
