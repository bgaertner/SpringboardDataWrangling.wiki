---
title: "KMeansClustering"
author: "Bryn Gaertner"
date: "4/25/2017"
output: html_document
---

```{r}
# This mini-project is based on the K-Means exercise from 'R in Action'
# Go here for the original blog post and solutions
# http://www.r-bloggers.com/k-means-clustering-from-r-in-action/

# Exercise 0: Install these packages if you don't have them already

#install.packages(c("cluster", "rattle","NbClust"))

# Now load the data and look at the first few rows
data(wine, package="rattle")
head(wine)

# Exercise 1: Remove the first column from the data and scale
# it using the scale() function
df <- scale(wine[-1])

# Now we'd like to cluster the data using K-Means. 
# How do we decide how many clusters to use if you don't know that already?
# We'll try two methods.

# Method 1: A plot of the total within-groups sums of squares against the 
# number of clusters in a K-means solution can be helpful. A bend in the 
# graph can suggest the appropriate number of clusters. 

wssplot <- function(data, nc=15, seed=1234){
	              wss <- (nrow(data)-1)*sum(apply(data,2,var))
               	      for (i in 2:nc){
		        set.seed(seed)
	                wss[i] <- sum(kmeans(data, centers=i)$withinss)}
	                
		      plot(1:nc, wss, type="b", xlab="Number of Clusters",
	                        ylab="Within groups sum of squares")
	   }

wssplot(df)
```
 Exercise 2:
   * How many clusters does this method suggest?
This method suggests 3 clusters
   * Why does this method work? What's the intuition behind it?
The idea is diminishing returns-- each cluster is explaining a certain amount of variance. The plot levels out once additional points aren't contributing much more explanatory power (ie not accounting for much additional variance). This works because it pulls out the non-correlated "unique" (orthogonal) variance. 
  * Look at the code for wssplot() and figure out how it works
wss is taking the sample size and multiplying it by the sum of the variance of the columns-- basically, it's finding the sum of squares. Then that data are used to find the number of clusters. This function picks 1234 seeds and allows for 15 centers total. wss[i] is finding the sum of the within sums of squares for each set of centers (1 - 15). Then, the plot is just showing the type b sums of squares for 1, 2, 3, etc. centers.


```{r}
# Method 2: Use the NbClust library, which runs many experiments
# and gives a distribution of potential number of clusters.

library(NbClust)
set.seed(1234)
nc <- NbClust(df, min.nc=2, max.nc=15, method="kmeans")
barplot(table(nc$Best.n[1,]),
	          xlab="Numer of Clusters", ylab="Number of Criteria",
		            main="Number of Clusters Chosen by 26 Criteria")

```
 Exercise 3: How many clusters does this method suggest?
3 clusters
```{r}
# Exercise 4: Once you've picked the number of clusters, run k-means 
# using this number of clusters. Output the result of calling kmeans()
# into a variable fit.km

fit.km <- kmeans(df, 3, nstart=25)

# Now we want to evaluate how well this clustering does.

# Exercise 5: using the table() function, show how the clusters in fit.km$clusters
# compares to the actual wine types in wine$Type. Would you consider this a good
# clustering?
compare<-table(wine$Type, fit.km$cluster)
compare

#compare     1  2  3
#         1  0  0 59
#         2  3 65  3
#         3 48  0  0
```
Yes, this seems like a good clustering because there are very few cases that are off-diagonal (ie miscategorized).

```{r}
# Exercise 6:
# * Visualize these clusters using  function clusplot() from the cluster library
# * Would you consider this a good clustering?

library(cluster)
clusplot(df, fit.km$cluster)

```
Yes. There are only two small points were there is overlap. The three clusters show good separation on both axes.