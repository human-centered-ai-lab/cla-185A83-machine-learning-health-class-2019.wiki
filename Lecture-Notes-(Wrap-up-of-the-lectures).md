Welcome to the cla-185A83-machine-learning-health-class-2019 wiki!

Here students find some notes to the lectures. Abbreviation AI = Artificial Intelligence, ML = Machine Learning, DL = Deep Learning, for a discussion on the differences please refer to: [https://hci-kdd.org/2017/11/11/difference-ai-ml/](https://hci-kdd.org/2017/11/11/difference-ai-ml/)

# Didactic Notes

The whole course material is dense and indeed it covers a broad range of current machine learning fundamentals. However, it always focuses on the health informatics domain, so that the students are well motivated by practical examples. It goes deeper on selected topics, but the overall goal of this course is to keep the eagle-view in this fascinating, important and relevant topic, so that the students get a best possible overview within the time available. (Besides there is the famous sunday morning, 3 o'clock)

# Lecture 01

In the first lecture we learned Lecture we became an broad overview on the differences between automatic machine learnig and interactive machine learning and discussed a few future challenges of the whole machine learning and knowledge extraction piple (short: MAKE). The acronym MAKE shall emphasize the integrative ML approach, where at first we learn from prior data, then extract knowledge in order to generalize and to detect certain patterns in the data and use these to make predictions and help to make decisons under uncertainty. Please take into consideration that particularly in the health informatics domain the grand goal is in understandability, re-traceability and explainability.

# Lecture 02

In the second lecture we learned that medical action is permanent decsion making under uncertainty within limited time (“5 -Minutes”). The problem of the most successful AI/ML methods (e.g. deep learning, DL) is that they are often considered to be “black-boxes” (which is of courese not quite true). However, even if we understand the underlying mathematical and theoretical principles, it is difficult to re-enact and to answer the question of _why_ a certain machine decision has been reached. A general serious drawback is that such models have no explicit declarative knowledge representation, hence have difficulty in generating the required explanatory structures – the context – which considerably limits the achievement of their full potential. Interestingly the “old symbolic and logic based AI-approaches” did have such explanatory structures, at least for a very narrow domain space. One future goal is in implicit knowledge elicitation through efficient human-AI interfaces. In particular in this lecture we learned about a few concrete methods of explainable-AI: Gradients, Sensitivity Analysis, Decomposition (i.e. Layer-wise relevance propagation and deep Taylor decomposition), Optimization (i.e. LIME, BETA), very coarsly deconvolution and guided backpropagation and some selected methods of model understanding, i.e. Concept Activation Vectors (CAV).

# Lecture 03

In the third lecture at first the tutor Anna Saranti reviewed the Layer-wised Relevance Propagation Method (LRP) of the Müller-Group Berlin. In particular Anna explained the principles of Taylor decomposition and the pixel-wise decompostion of a function (via gradient to a heatmap). Afterwards Anna explained the tasks:

The task contains two parts
1. Use the equations shown in the slides to compute numerically the relevance of all layers of the network depicted in the figure.
		a) Use your own weight values ($w_{ij}$), but think on weighting schemes that are typically used in neural networks.		See \url{https://keras.io/initializers/}
		b) Verify that the conservation and positivity rules properties apply.
		c) Provide descriptions of the interpretations

2. Programmatic task
	a) Install Python 3.5.+ and the relevant libraries.
	b) Provide descriptions of the interpretations of the relevance images with respect to the input images as well as their differences

# Lecture 04

In the fourth lecture of our machine learning for health informatics course we discussed some preliminaries to better understand the upcoming tutorial by Florian Endel on probabilistic programming. From an eagle's eye we got a very coarse overview on some basics on graphical models to prepare for the idea of Monte Carlo sampling from probability distributions based on Markov Chains (MCMC). This is not only very important, it is awesome, as it is similar as our brain may work and demonstrates again the usefulness of probabilistic approaches to understand our world (thanks to Thomas Bayes, richard Price and most of all Pierre Simon de Laplace). It allows for computing hierachical models having a large number of unknown parameters and also works well for rare event sampling wich is often the case in our health informatics domain.  We started our discussion again with reasoning under uncertainty and learned some basics on graphical models. One particular MCMC method is the so-called Metropolis-Hastings algorithm which obtains a sequence of random samples from high-dimensional probability distributions - which we are often challenged in the health domain. Note: The algorithm is among the top 10 most important algorithms (ever) and is named after Nicholas METROPOLIS (1915-1999) and Wilfred K. HASTINGS (1930-2016); the former found it in 1953 and the latter generalized it in 1970 (remember: Generalization is a grand goal in science).
	
# Lecture 05 

In the fifth lecture Florian Endel provided an introduction into PyMC3 with a brief repetition of the previous lecture by reviewing the Bayes’ theorem, Bayesian models and Bayesian parameter estimation using Markov Chain Monte Carlo (MCMC) sampling. Afterwards we dived deeper into the capabilities, workflow and specific utilization of PyMC3. Language primitives, stochastic variables and the intuitive syntax to define complex models and networks were explored. Increasingly complex examples including, e.g., a simple statistical test, linear (LM) and generalized linear (GLM) models as well as multilevel modelling highlighted the applicability of Bayes’ methodology as well as the potential and simplicity of probabilistic programming with PyMC3. The practical exercise based on real world research demonstrated the advantage of multilevel modelling and probabilistic programming.




