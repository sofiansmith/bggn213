# 10212026_ClassWork
Sofia Smith (200320101)
2026-10-21

## Background

Today we explore some unsupervised machine learning techniques that are
very popular in bioinformatics, including clustering and dimentionality
reduction methods.

## K-means clustering

The main funciotn in “base R” for K-means is called `kmeans()`.

Before going deep lets’s make up some data to cluster where we know what
the answer should be. For this we can use the `rnorm()`.

``` r
rnorm(10)
```

     [1] -0.7252539  1.1259429  1.3501039  0.9404791  0.8112004 -0.3645579
     [7]  0.5192027  1.5882380  0.2687448  0.3155770

``` r
hist(rnorm(10000))
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-2-1.png)

#### Q. Return 30 numbers centered at +3 and another 30 centered at -3.

``` r
x <- c( rnorm(30, mean=3),
        rnorm(30, mean=-3) )
x
```

     [1]  2.261145  2.537233  4.196595  2.377875  3.153046  4.254161  2.252670
     [8]  3.393732  3.862847  3.068763  2.176072  1.113509  4.431863  3.806255
    [15]  3.320587  4.560453  2.499023  2.193631  3.411054  2.117053  4.406008
    [22]  2.067356  3.320636  2.228922  3.663935  3.716162  3.789693  1.960372
    [29]  2.844281  3.112278 -2.611424 -2.298054 -3.394861 -2.819195 -3.658319
    [36] -3.052961 -1.585617 -3.186162 -3.920845 -3.173219 -3.002956 -2.726561
    [43] -3.613830 -3.860345 -4.134293 -3.474495 -5.141427 -4.236935 -2.434787
    [50] -2.425397 -3.438387 -3.223087 -2.511131 -4.736784 -3.598766 -3.362026
    [57] -3.021944 -3.234804 -4.469019 -4.088151

``` r
z <- cbind(x=x, y=rev(x))
head(z)
```

                x         y
    [1,] 2.261145 -4.088151
    [2,] 2.537233 -4.469019
    [3,] 4.196595 -3.234804
    [4,] 2.377875 -3.021944
    [5,] 3.153046 -3.362026
    [6,] 4.254161 -3.598766

``` r
plot(z)
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-5-1.png)

Reminder on how to find out what you need for a new function:

``` r
?kmeans()
```

Now let’s use it

``` r
k <- kmeans(z, centers=2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  3.069907 -3.347859
    2 -3.347859  3.069907

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 40.46098 40.46098
     (between_SS / total_SS =  93.9 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> This list of “available componants” are saved in a list that you can
> access via `k$[wvr componant you want]`

#### Q. How do you get at the main clustering result (i.e. the “clustering vector”)

``` r
k$cluster
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

#### Q. Make a results figure showing our data colored by cluster membership. Bonus: add cluster centers in a different color.

``` r
plot(z, col=k$cluster)
points(k$centers, col=4, pch=16, cex=1.5)
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-9-1.png)

#### Run `kmeans()` again and cluster into 4 groups and show the results in a figure like above.

``` r
k2 <- kmeans(z, centers=4)
plot(z, col=k2$cluster)
points(k2$centers, col=7, pch=16, cex=1.5)
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-10-1.png)

#### Q. Run `kmeans()` with different values of `centers` between 1 and 10.

``` r
ans <- NULL
#null just means the variable exists but theres nothing in it

for(i in 1:10) {
  #cat(i, "\n")
  k <- kmeans(z, centers = i)
  ans <- c(ans, k$tot.withinss)
}
```

``` r
ans
```

     [1] 1316.55368   80.92196   63.58999   55.57130   50.31887   33.12956
     [7]   24.81606   19.56363   22.15788   21.95775

``` r
plot(ans, type="o")
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-12-1.png)

## Hierarchical Clustering

The main function for heirarchical clustering in base R is called
`hclust()`.

This function does not take our “raw” data directly, rather you must
provide it with a “distance matrix” computed from your data.

``` r
d <- dist(z)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

There is a specific plot method for hc results:

``` r
plot(hc)
abline(h=8, col="red")
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-14-1.png)

We can “cut” our tree at a given height to yield groupings
(i.e. clusters). In r we do this with `cutree()`

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instead of a give `h=` height
value.

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

#### Make a results figure of our data `z` colored by our Hierarchical Clustering results.

``` r
plot(z, col=grps)
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-17-1.png)

## Principal Component Analysis

Here we play with some silly data on the unhealthy eating habits of ppl
from the UK.

### Data import

> This is copied from the lab on the coursewebsite, but edited with the
> `row.names=1` bit

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-19-1.png)

A plot that is useful is the pairs plot (for pairwise comparisons):

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-20-1.png)

``` r
library(pheatmap)
pheatmap( as.matrix(x) )
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-21-1.png)

> These are all kinda booty, finding relationships in out data is hard
> and be need something better.

## PCA to the rescue

The main function in base r is called `prcomp()`.

For this function we will want to take the transpose of our data so we
analyze the foods.

``` r
# t(x) makes the foods the columns instead of the countries
pca <- prcomp(t(x))
```

We can see how well our pca PCs are doing:

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

> bc the proportion of variance is like almost 100% within the first 2
> PCs means that nearly all the variance in this dataset can be captured
> on only two axes.

Lets graph it, so lets call ggplot bc we miss ggplot so much.

``` r
library(ggplot2)
```

Our main PC plot results figure:

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=c("orange", "red", "blue", "darkgreen"))
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-25-1.png)

The final plot is called a loadings plot: how the original variables
contribute to the PC1.

``` r
ggplot(pca$rotation) +
  aes(PC1, row.names(pca$rotation)) +
  geom_col()
```

![](10212026_SofiaSmith_Lab07_files/figure-commonmark/unnamed-chunk-26-1.png)
