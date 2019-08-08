**Abstract**

Traditional Kohonen's Self Organizing Maps are well suited for Pattern Recognition, but since there
are some drawbacks (listed below) in the training algorithm used for the self organizing maps the proposed
approach addresses these issues, there by improving the ruggedness and reliability of self organizing maps.
Key-Words: - Kohonen's Self Organizing Map Neural Network Euclidean Distance Degrees of Freedom

**Introduction**

Kohonen's Self Organizing Maps are ideal for pattern recognition requirements. Because ideally they
don't need thousands of pattern for their training. They can be just given the pattern of interest to train itself.
Having said that the training of a typical self organizing map is not good enough.
The typical training methodology of a Self Organizing Map is based on the following formulation.

The update formula for a neuron with weight vector Wv(t) is

Wv(t + 1) = Wv(t) + Θ (v, t) α(t)(D(t) - Wv(t)), ..........[1]

where α(t) is a monotonically decreasing learning coefficient and D(t) is the input vector. 
The neighborhood function Θ(v, t) depends on the lattice distance between the BMU and neuron v.
Some inherent problems with the training algorithm typically used to train the Self Organizing Map have
been listed below.

**Problem**

The problems of the traditional training algorithm are as follows:
1. There is no way to determine how well a self organizing map(SOM) has been trained. For example there
is no way to say which SOM is better given 2 SOMs, which have been trained with the same input
pattern for the same amount of time. There is no gauge to measure the quality of the output of the
training.
2. There is no well defined conditions to determine when the training needs to be stopped for the SOM.
3. Very slight deviations of the values in the input vector (feature map), may cause an unexpected neuron
to win in the competition. Hence the SOM may not respond well to slight deviations in the input. So we
end up creating a SOM that is highly intolerant to noise in the input vector values.
With these drawbacks inherently present in the training method of a typical SOM, the SOM cannot be
reliably and ruggedly used for pattern recognition purposes, especially when the pattern recognition applications
are very critical like for example Fingerprint based authentication.

**Problem Solution**

The solution for the above mentioned problems is as follows. We can use a different approach for
training the SOM. To find out the winning neural for a given input vector (feature map), we simply don't go by
the euclidean distance, but also consider the degrees of freedom. The winner will have the most number of
degree of freedom closest to the feature map. If there is a tie between 2 or more neurons in the number of
degrees of freedom won, then we consider the euclidean distance to decide the winner.
We can stop training when all the neurons have been trained to win in at least the minimum number of
degrees of freedom, that has been decided for the SOM. The more this minimum number is, the better the SOM
is considered to be.
For detailed discussion on the suggested training methodology, please visit my blog at
[http://vignesh-arjunan.blogspot.com](http://vignesh-arjunan.blogspot.com) and watch [video](https://www.youtube.com/playlist?list=PLEwB00vQiHg-qJ2Ch4cDy3BYSah7CHPQq).

**Conclusion**

The above suggested training methodology will solve all the problems listed in the traditional SOM
training methodology thereby can make the SOM more reliable, rugged and ready for critical pattern recognition
solutions.

References:

[1] [http://en.wikipedia.org/wiki/Self-organizing_map](http://en.wikipedia.org/wiki/Self-organizing_map)

[2] [http://vignesh-arjunan.blogspot.com](http://vignesh-arjunan.blogspot.com)
