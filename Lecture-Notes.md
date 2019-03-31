Welcome to the cla-185A83-machine-learning-health-class-2019 wiki!

Here students find some notes to the lectures. Abbreviation AI = Artificial Intelligence, ML = Machine Learning, DL = Deep Learning, for a discussion on the differences please refer to: [https://hci-kdd.org/2017/11/11/difference-ai-ml/](https://hci-kdd.org/2017/11/11/difference-ai-ml/)

# Lecture 01

In the first lecture we learned Lecture we became an broad overview on the differences between automatic machine learnig and interactive machine learning and discussed a few future challenges of the whole machine learning and knowledge extraction piple (short: MAKE). The acronym MAKE shall emphasize the integrative ML approach, where at first we learn from prior data, then extract knowledge in order to generalize and to detect certain patterns in the data and use these to make predictions and help to make decisons under uncertainty. Please take into consideration that particularly in the health informatics domain the grand goal is in understandability, re-traceability and explainability.

# Lecture 02

In the second lecture we learned that medical action is permanent decsion making under uncertainty within limited time (“5 -Minutes”). The problem of the most successful AI/ML methods (e.g. deep learning, DL) is that they are often considered to be “black-boxes” (which is of courese not quite true). However, even if we understand the underlying mathematical and theoretical principles, it is difficult to re-enact and to answer the question of _why_ a certain machine decision has been reached. A general serious drawback is that such models have no explicit declarative knowledge representation, hence have difficulty in generating the required explanatory structures – the context – which considerably limits the achievement of their full potential. Interestingly the “old symbolic and logic based AI-approaches” did have such explanatory structures, at least for a very narrow domain space. One future goal is in implicit knowledge elicitation through efficient human-AI interfaces. In particular in this lecture we learned about a few concrete methods of explainable-AI: Gradients, Sensitivity Analysis, Decomposition (i.e. Layer-wise relevance propagation and deep Taylor decomposition), Optimization (i.e. LIME, BETA), very coarsly deconvolution and guided backpropagation and some selected methods of model understanding, i.e. Concept Activation Vectors (CAV).

# Lecture 03

In the third lecture at first the tutor Anna Saranti reviewed the Layer-wised Relevance Propagation Method (LRP) of the Müller-Group Berlin. In particular Anna explained the principles of Taylor decomposition and the pixel-wise decompostion of a function (via gradient to a heatmap). Afterwards Anna explained the tasks:

The task contains two parts
\begin{enumerate}
\item Numerical task
	\begin{itemize}
		\item Use the equations above to compute numerically the relevance of all layers of the network depicted in the figure.
		\item Use your own weight values ($w_{ij}$), but think on weighting schemes that are typically used in neural networks.\\
		See \url{https://keras.io/initializers/}
		\item Verify that the conservation and positivity rules properties apply.
		\item Provide descriptions of the interpretations
	\end{itemize}
\item Programmatic task
	\begin{itemize}
		\item Install Python 3.5.+ and the relevant libraries.
		\item Provide descriptions of the interpretations of the relevance images with respect to the input images as well as their differences
	\end{itemize}
\end{enumerate}

\end{frame}
% -------------------------------------------------------------------------------------------------
\begin{frame}{Task (2/2)}

\begin{enumerate}
\item Python libraries
	\begin{itemize}
		\item \url{https://www.tensorflow.org/}, \url{https://mxnet.apache.org/}
		\item \url{https://keras.io/}
		\item \url{https://github.com/albermax/innvestigate}
		\item Run the \texttt{examples/readme\_code\_snippet.py} with any of the \texttt{.jpg} figures in the \texttt{examples/images} folder (line 37)
		\item Adapt line 54 to select a different analyzer
		\item Python IDE: \url{https://www.jetbrains.com/pycharm/}
	\end{itemize}
\end{enumerate}



