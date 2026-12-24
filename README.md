# Title: Sickle Cell Base Editing Statistics

## Paper: Multiplex base editing of BCL11A regulatory elements to treat sickle cell disease

## Dataset Accession number: GSE291384

## Paper ID: 41015034

## Biological aim: 
Sickle cell Disease occurs in adults due to a mutation in the adult hemoglobin gene(‘HBB’). Naturally, humans have a backup gene, 
which is the fetal hemoglobin, which normally gets turned off after birth by the repressor protein called BCL11A. Scientists turn this protein off 
in sickle-cell patients to stop the fetal hemoglobin from being turned off, thereby curing the disease. Usually, Cas9 works like molecular scissors 
that snap both DNA strands and cause cellular stress and potential damage across other genes. The Base Editors: Cytosine Base Editor and Dual Base Editors 
(CBE and DBE) work like a molecular pencil and simply rewrite the nucleotides without much damage. This workflow checks which editor triggers the desired 
protein switch without disturbing the remaining genes.


## Workflow:
The dataset was downloaded from NCBI GEO as an FPKM file separated by ‘\’
- *Installing pandas* to present the dataset as a Data frame revealed the 12 columns showing 3 donors with 4 samples each (sample 1 = Control, sample 2 = cytosine Base Editing, sample 3= dual Base Editing, sample 4= Cas9)
Cleaning data: Gene symbols renamed to Gene Names and Gene Names set as index.
- *Filtered data:* Rows that contain at least one read count equal to or greater than 1 is not filtered out.
- *Histogram:* A histogram distribution of the first column is plotted to inspect the distribution, which is an exponential distribution.
- *Normalization:* The counts are normalized by adding 1 to all the counts. 
- *Log transformation:* The log2 of all counts is taken.
- *The histogram is plotted again*, and this time, the counts are normalized.
- *Design Matrix:* A 6-column matrix for the 12 samples was created, and all values were converted to floats.
- *Log fold change and P-value:* The log fold change and the p-values were calculated from the design matrix and transformed expression counts using statsmodels. The Gene Names are now added as indexes.
- *P-values of all the value-edited samples were plotted using a histogram.*
- *Benjamini-Hochberg FDR correction:* All p-values were passed into the false discovery rate model of scipy to get the FDR-adjusted p-value. The Gene Names were set to the index.
- *Volcano plot:* Using the seaborn library, a scatter plot was made to show the significantly up-regulated, significantly down-regulated and non-significant genes using the FDR-adjusted p-values as the y-axis and the Log fold change as the x-axis. The top 5 significant genes were labeled.
- *Significant Gene identification:* Four genes were selected: 'BCL11A', 'HBS1L', 'HBB', 'HBD'. The log-fold and FDR-adjusted p-values are now added to a Data frame for visualization.


## Results:

<img width="750" height="277" alt="Screenshot 2026-12-24 104817" src="https://github.com/user-attachments/assets/7168830e-dc25-4244-8b90-ce68d06f63dc" />


## Conclusion: 
- On-Target BCL11A Repression: All three editing modalities (CBE, DBE, and Cas9) produced consistent downward shifts in BCL11A expression confirming expected enhancer disruption.
- β-Globin Locus Remodeling: Dual Base Editing (DBE) induced the strongest downward shift in adult HBB, consistent with Locus Control Region (LCR) competition during fetal hemoglobin reactivation.
- Donor Batch Effects & Multiple Testing: Incorporating donor offsets into the linear design matrix revealed substantial inter-individual baseline variation—most notably in Donor 3 (HBB FDR = 0.0015, HBD FDR = 0.0003). 
While conservative Benjamini–Hochberg correction across ~15,000 genes and n=3 donors placed single-gene BCL11A/HBB shifts above FDR = 0.05, 
Cas9 uniquely triggered a significant off-pathway decrease in HBS1L (FDR = 0.039), highlighting the cleaner transcriptional profile of base editing.

