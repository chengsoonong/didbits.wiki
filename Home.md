# Sanity checklist

This is a list of things that you should check to debug some common problems when using machine learning to solve practical problems.

## Ideas

* Machine Learning experimental paradigm, do not train on the test set.
* To explain or to predict? [Galit Schmueli](http://www.galitshmueli.com/content/explain-or-predict)

## Cheng's thoughts

10-11 Sept : Software carpentry workshop

Our workshop is on one of the last two Fridays of November. Assume that
attendees have the background similar to doing one of the software
carpentry workshop (bash, git, basic python).

Schedule:

- Theory
- Q&A
- Practice
- Q&A (followed by beer hour)

The plan is to have about 2 hours of theory, which the three of us will
present. In the chat with Steve after, I thought it would be good to have
two dimensions:

1. Learning problems: unsupervised (dim reduction, clustering), supervised
(classification, regression), some sort of graphical models
2. Learning methods: frequentist (e.g. SVM), probabilistic (MAP), Bayesian
(posterior)


## Steve's thoughts

Workshop goals:

1. common language
2. pointers for life scientists to tutorials
3. where to apply ML

Basics:

1. features and targets
2. model capacity and over fitting (bias/variance)
3. ground truth and data set bias

## Andrew Ng's advice

Andrew Ng had a stanford course [slides here](http://cs229.stanford.edu/materials/ML-advice.pdf) which is now part of his [Coursera course](https://www.coursera.org/learn/machine-learning/home/info) (currently Lecture 10). He covers:

1. Diagnostics for debugging learning algorithms.
2. Error analyses and ablative analysis.
3. How to get started on a machine learning problem

Coded up in an ipython notebook at [astroml](http://www.astroml.org/sklearn_tutorial/practical.html).

## Notes

* Checking machine learning [blog](http://people.ucsc.edu/~praman1/2015/02/07/Debugging-In-MachineLearning.html)