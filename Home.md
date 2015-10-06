# Machine Learning Pilot School

Instead of teaching people how to build machine learning tools, there is an alternative audience of researchers who are users of machine learning. This is analogous to people who design and build airplanes and the pilots who fly them. Both are highly skilled occupations, but with different skill sets.

**Our workshop is on 13 November 2015.**

Assume that attendees have the background similar to doing one of the software
carpentry workshop (bash, git, basic python), which the school ran on 10 September 2015.

Schedule:

- Theory
  * Goal of machine learning (prediction versus understanding)
  * Principles of machine learning
    - Language: features, targets (how these are encoded)
      * Training and testing
        - How to estimate generalisation error?
        - What is over-fitting (and how to avoid it---later)?
  * Catalog of classic problems
    - Unsupervised learning (dim reduction, clustering)
    - Supervised learning (classification, regression)
      * Learning methods (Max-margin, ML, MAP, etc)
    - Structured prediction (graphical models)
- Q&A
- Practice
  * Andrew Ng's guidelines (I also have some notes on this modeled off Andrew's. See from slide 54 onwards of http://users.cecs.anu.edu.au/~sgould/teaching/anuMLWorkshop-2011.pdf)
- Q&A (followed by beer hour)


----------

## Sanity checklist

This is a list of things that you should check to debug some common problems when using machine learning to solve practical problems.

## Ideas

* Machine Learning experimental paradigm, do not train on the test set.
* To explain or to predict? [Galit Schmueli](http://www.galitshmueli.com/content/explain-or-predict)
* Checking machine learning [blog](http://people.ucsc.edu/~praman1/2015/02/07/Debugging-In-MachineLearning.html)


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

## Machine Learning Pilot School 

Instead of teaching people how to build machine learning tools, there is an alternative audience of researchers who are users of machine learning. This is analogous to people who design and build airplanes and the pilots who fly them. Both are highly skilled occupations, but with different skill sets.

### Fighter pilots

These are highly specialised researchers who need to know a broad range of tools, each of which may be very specific to a particular type of task. The user needs to be agile as there is often an imminent deadline, and can mix and match different tools. The general problem is often not known up front.

### Commercial pilots

In many applications, the problem is well specified, and it is the user interface that it is important. It is up to the user of machine learning to present a comfortable and safe environment to the non-experts, for example decision makers.

### Freight pilots

Here the problem is also often well specified, but efficiency and cost are paramount.
