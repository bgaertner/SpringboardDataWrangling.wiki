---
title: "Titanic"
author: "Bryn Gaertner"
date: "2/1/2017"
output: html_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(readr)
library(dplyr)
library(stringr)
library(tidyr)
titanic <- read_csv("~/Documents/Springboard Data Science/DataWrangling2/titanic_original.csv")

titanic_df<-data.frame(titanic)
glimpse(titanic_df)
head(titanic_df)
```


1: Port of embarkation

The embarked column has some missing values, which are known to correspond to passengers who actually embarked at Southampton. Find the missing values and replace them with S. (Caution: Sometimes a missing value might be read into R as a blank or empty string.)

```{r}
# Note -- I didn't find any missing values
table(titanic_df$embarked)
titanic_df$embarked[titanic_df$embarked == ""]<-"S"
table(titanic_df$embarked)
```

2: Age

You’ll notice that a lot of the values in the Age column are missing. While there are many ways to fill these missing values, using the mean or median of the rest of the values is quite common in such cases.

    Calculate the mean of the Age column and use that value to populate the missing values

    Think about other ways you could have populated the missing values in the age column. Why would you pick any of those over the mean (or not)?


```{r }
summary(titanic_df$age)
meanAge<-mean(titanic_df$age, na.rm=TRUE)
titanic_df$age[is.na(titanic_df$age)]<-meanAge
summary(titanic_df$age)
```

3. Lifeboat

You’re interested in looking at the distribution of passengers in different lifeboats, but as we know, many passengers did not make it to a boat :-( This means that there are a lot of missing values in the boat column. Fill these empty slots with a dummy value e.g. the string 'None' or 'NA'

```{r }
summary(titanic_df$boat)
titanic_df$boat[titanic_df$boat == ""] <- NA
summary(titanic_df$boat)
```

4: Cabin

You notice that many passengers don’t have a cabin number associated with them.

    Does it make sense to fill missing cabin numbers with a value?

    What does a missing value here mean?

You have a hunch that the fact that the cabin number is missing might be a useful indicator of survival. Create a new column has_cabin_number which has 1 if there is a cabin number, and 0 otherwise.

```{r}
titanic_df$has_cabin_number<-as.numeric(!is.na(titanic_df$cabin))
head(titanic_df)
```