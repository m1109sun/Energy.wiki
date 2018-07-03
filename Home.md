**5 Ways to Deal with Missing Data in Cluster Analysis**

If you have ever tried to perform cluster analysis when you have missing data, there is a good chance your experience was ugly. Most cluster analysis algorithms ignore all of the data for cases with any missing data. Furthermore, best practice for dealing with missing data – multiple imputation – makes no sense when applied to creating clusters in data.
In this post I explain and compare the five main options for dealing with missing data when using cluster analysis.

* Complete case analysis
* Complete case analysis followed by nearest-neighbor assignment for partial data
* Partial data cluster analysis
* Replacing missing values with means
* Imputation

**Case study** 

1,145 market research consultants were asked to rate, on a scale of 1 to 5, how important they believe their clients regard statements like Length of experience/time in business and Uses sophisticated research technology/strategies. Each consultant only rated 12 statements selected randomly from a bank of 25. Thus, each respondent has 13 missing values.

**Complete case analysis** 

Performing clustering using only data that has no missing data forms the basic underlying idea of complete case analysis. In my example, no such data exists.  Because each consultant has 13 missing values, the cluster analysis fails.
Even if some data is available, complete case analysis is a pretty dangerous approach.  It is only valid when the cases with missing data have essentially the same characteristics as the cases with complete data. The formal statistical jargon for this is that complete case analysis assumes that the data is Missing Completely At Random, MCAR. This assumption is, problematically, virtually never true. The presence of missing data provides a clue that the cases with missing data are in some way different.

The problem with the MCAR assumption is easy to spot with a simple example. Look at the data to the right, which shows data for 8 people measured on 4 variables. How many clusters can you see? You can probably see 3. The first two rows represent the first cluster. Rows 3 and 4 represent the second cluster. Rows 5 through 8, which represent 50% of the respondents, make up the third cluster. However, if you only use the complete cases – that is, rows 1 through 4 – you can only ever find the first 2 clusters. The third cluster is entirely missing from the data used in complete case analysis.

![](C:/Users/김미선/Desktop/1.jpeg)

Returning to our case study, where we have no complete cases, if we run it using the default options in SPSS’s K-means cluster we get the following error: Not enough cases to perform the cluster analysis. R’s kmeans gives essentially the same message, but worded in a way that seems designed to inflict pain on the user: NA/NaN/Inf in foreign function call (arg1).

**Complete case analysis followed by nearest-neighbor assignment for partial data**

A common way of addressing missing values in cluster analysis is to perform the analysis based on the complete cases, and then assign observations to the closest cluster based on the available data. For example, this is done in SPSS when running K-means cluster with Options > Missing Values > Exclude case pairwise.
This is something of a fig leaf, which is to say that it solves nothing, but the problem gets hidden. Looking at the simple example above, the outcome identifying only two clusters remains. But, respondents represented by rows 5 to 8 will get assigned to one of these clusters (SPSS assigns rows 5 and 7 to the first cluster, and 6 and 8 to the second cluster).
When this method is used in our case study data, we get an error, as none of the respondents have complete data, so the cluster analysis cannot be performed.

**Partial data cluster analysis**

I have reproduced the simple example data set from above. If you can see the three clusters that I described earlier in my post, you have understood the essence of using partial data when clustering. The idea is as simple as this: group people together based on the data that they have in common. When we do this, we can see that the rows 5 through 8 are identical, except for the unknown missing data.

![](C:/Users/김미선/Desktop/2)

