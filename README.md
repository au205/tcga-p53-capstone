# tcga-p53-capstone
# Does AURKA expression respond to loss of p53 function in pancreatic cancer? 

## The question
Does the expression of my assigned gene respond to loss of p53 function in human tumours, and if so, in which direction? p53 switches on its target genes, so direct p53 targets should go down when p53 is lost, while proliferation genes held back by the p53 checkpoint should go up

## My gene and cancer type
Gene: AURKA (Aurora kinase A, a gene involved in cell division)
Cancer Type: PAAD (pancreatic adenocarcinoma), from the Cancer Genome Atlas (TGCA)

## How to run the notebooks
1. Open a notebook in Google Colab (File, Open notebook, GitHub and then paste this repository's file)
2. In the first code cell, set the "STUDENT_ID" to my Sussex username and run it. This downloads my data automatically, so nothing needs installing
3. Run every cell in order from the top

## Answer
AURKA is higher in TP53 mutant pancreatic cancer in TP53 wild type tumours (difference +0.36 on the log2 scale, p = 0.0032), which fits AURKA being a proliferation gene that rises when p53 is lost. 

