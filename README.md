<div align="center"> <div>&nbsp;</div> <img src="docs/ppi_graphomer_title.png" width="300"/> </div>
Introduction
PPI-Graphomer was first set up according to the official GitHub repository:
https://github.com/xiebaoshu058/PPI-Graphomer
The repository provides installation instructions, model dependencies, and inference workflow for protein–protein interaction prediction.
Structure Preparation
The structure of the FLS2 complex with 50 different peptides was determined using AlphaFold3.
Each peptide–FLS2 complex structure was generated prior to downstream interaction analysis.
Job Submission on HPCC
Batch inference was executed on the High Performance Computing Cluster (HPCC).
A SLURM job script named:
ppi_graphomer_batch.sb  
was submitted to run PPI-Graphomer across the generated FLS2–peptide complexes.# ppigraphomer_FLS2_CHE882_project
