# Capstone-Project-Programming
## What is my project?
My project has been made in order to answer the question - When p53 is lost, does CCNB1 respond to this?

The gene and cancer type I have been assigned is CCNB1 in LIHC, or Liver Hepatocellular Carcinoma. 

## How do I access and run the code?
Go to the "Notebooks" folder of this repo, and open the corresponding files in Colab, and ensuring you run the setup code before running the rest of the code! The code is run entirely in python.

## What functions are included in my repo?
- load_and_clean(path) -> cleaning the phenotype table and preparing it for the upcoming analyses.
- expression_landscape(expr) -> shows the median expression of a gene per tumour type.
- compare_groups(expr, col, a, b) -> performs the 2-sided Mann-Whitney U test on groups a and b.
- plot_comparison(expr, gene, cancer_type) -> generates figures of your groups a and b (in my case it would be wild type, and mutant)
- run_analysis(path, gene, cancer_type) -> runs a full analysis on your chosen cancer type, and returns a summary.
- compare_across_cancers(expr, min_group_size) -> compares TP53 for every available cancer type in the chosen file.

## What was my conclusion?
CCNB1 is significantly up in LIHC when p53 is lost, which suggests a proliferative gene, and in most other cancer types this is the case too.
