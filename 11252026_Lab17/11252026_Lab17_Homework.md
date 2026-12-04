# Lab17 Homework
Sofia Smith (200310201)
2026-11-25

# Section 4 (Homework)

> Q13. Read this file into R and determine the sample size for each
> genotype and their corresponding median expression levels for each of
> these genotypes.

The sample sizes of the three genotypes are as follows: AA-108, AG-233,
and GG-121. The median expression levels are as follows: AA-31, AG-25,
and GG-20.

``` r
expr <- read.table("ExpressionGenotypeResults")

nrow(expr)
```

    [1] 462

``` r
table(expr$geno) 
```

    A/A A/G G/G 
    108 233 121 

``` r
tapply(expr$exp, expr$geno, median)
```

         A/A      A/G      G/G 
    31.24847 25.06486 20.07363 

> Q14: Generate a boxplot with a box per genotype, what could you infer
> from the relative expression value between A/A and G/G displayed in
> this plot? Does the SNP effect the expression of ORMDL3?

Based on the boxplot, I would predict that the genotype DOES have an
effect on ORMDL3 expression: G/G results in reduced expression.
Additionally, it seems as though this phenotype lives on a scale because
a heterozygous A/G genotype results in lower expression than homozygous
A/A, but higher than a homozygous G/G.

``` r
library(ggplot2)

ggplot(expr, aes(geno, exp, fill=geno)) +
  geom_boxplot(notch = T, notchwidth = 0.8) + 
  geom_jitter(width = 0.1, alpha = 0.5) +
  labs(x = "Genotype", y = "Expression Level") + 
  scale_fill_brewer(palette = "Set2")
```

![](11252026_Lab17_Homework_files/figure-commonmark/unnamed-chunk-2-1.png)
