---
title: "Data Wrangling 1"
author: "Bryn Gaertner"
date: "1/25/2017"
output: html_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
require(dplyr)
require(stringr)
require(tidyr)
require(psych)
```

T0: Load the data in RStudio

Save the data set as a CSV file called refine_original.csv and load it in RStudio into a data frame.

```{r}

library(readr)
refine <- read_csv("~/Documents/Springboard Data Science/DataWrangling2/titanic.csv")

refine_df<-data.frame(refine)
glimpse(refine_df)
head(refine_df)
```

1: Clean up brand names

Clean up the 'company' column, so all of the misspellings of the brand names are standardized. For example, you can transform the values in the column to be: philips, akzo, van houten and unilever (all lowercase).

```{r}
refine_df$X.company<-tolower(refine_df$X.company)
refine_df$X.company<-str_trim(refine_df$X.company)
refine_df$X.company<-str_replace(refine_df$X.company, "^p.*", "philips")
refine_df$X.company<-str_replace(refine_df$X.company, "^f.*", "philips")
refine_df$X.company<-str_replace(refine_df$X.company, "^a.*", "akzo")
refine_df$X.company<-str_replace(refine_df$X.company, "^u.*", "unilever")
refine_df$X.company<-str_replace(refine_df$X.company, "^v.*", "van houten")

refine_df$X.company
```

2: Separate product code and number
Separate the product code and product number into separate columns 
i.e. add two new columns called product_code and product_number, 
containing the product code and number respectively

```{r}
refine_df<-separate(refine_df, Product.code...number, c("product_code", "product_number"), sep = "-")
head(refine_df)
```

3: Add product categories
You learn that the product codes actually represent the following product categories:
   p = Smartphone
   v = TV
   x = Laptop
   q = Tablet
 In order to make the data more readable, add a column with the product category for each record.

```{r}
refine_df$product_category<-refine_df$product_code
refine_df$product_category<-str_replace(refine_df$product_category, "^p.*", "Smartphone")
refine_df$product_category<-str_replace(refine_df$product_category, "^v.*", "TV")
refine_df$product_category<-str_replace(refine_df$product_category, "^x.*", "Laptop")
refine_df$product_category<-str_replace(refine_df$product_category, "^q.*", "Tablet")
head(refine_df)
```

4: Add full address for geocoding
You'd like to view the customer information on a map. 
In order to do that, the addresses need to be in a form that can be easily geocoded. 
Create a new column full_address that concatenates the three address fields (address, city, country), separated by commas.

```{r}
refine_df<-unite_(refine_df, "geocode", c("address", "city", "country"), sep = ",", remove = FALSE)
head(refine_df)
```
5: Create dummy variables for company and product category
Both the company name and product category are categorical variables 
i.e. they take only a fixed set of values. 
In order to use them in further analysis you need to create dummy variables. 
Create dummy binary variables for each of them with the prefix company_ and product_ i.e.
Add four binary (1 or 0) columns for company: company_philips, company_akzo, company_van_houten and company_unilever
Add four binary (1 or 0) columns for product category: product_smartphone, product_tv, product_laptop and product_tablet
```{r}
refine_df$company<-dummy.code(refine_df$X.company)
refine_df$product<-dummy.code(refine_df$product_category)
head(refine_df)
```