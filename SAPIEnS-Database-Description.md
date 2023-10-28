# SAPIEnS Database description

## Aims of the SAPIEnSdb development
* Provide a set of TFs specific for a particular cell type based on digital genomic footprinting in the scATAC-seq data 
* Provide a posibility to compare TF sets obtained using different preprocessing and imputation methods

## List of the datasets

One can find list of available footrpint-based datasets in the base at https://sapiensdb.com/datasets/:

<img width="1215" alt="Screenshot 2023-10-21 at 00 07 28" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/68d497ba-ece4-41eb-a1f9-5e849abbd214">

### Dataset Page

This page describes experiments provided for our database. One can access this page using link https://sapiensdb.com/datasets/1/ (1 is id of dataset in SAPIEnSdb).

Dataset page reflects three ways to access the data:
1. Tab "Experiment list" shows the experiments with completed RGT-HINT results. We have uploaded results for the best iteration after every imputation method. Link to the experiment number (column #) allows one to get to the "Activity Score" page
2. Tab "Built-in graphs" allows one to select one of the built-in evolution graphs. An evolution graph shows transitions between cell types in the dataset.
3. Tab "Compare experiments by TF" allows one to query whether a selected imputation factor is revealed significant between two available imputation frameworks. 
<img width="734" alt="Screenshot 2023-10-21 at 00 17 39" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/c6c690ac-2642-4f97-8ebb-59345e88a306">

## Activity Scores calculation

The primary aim of SAPIEnSdb is to find significant evolution parts between activity scores. Table shows the list of all available transcription factors motifs from [HOCOMOCO](https://hocomoco11.autosome.org/):
<img width="1278" alt="Screenshot 2023-10-21 at 00 21 22" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/b789e35a-ec62-41f3-8188-24b95c70a25c">

If one needs to find the activated transcription factors of category A in MPP branch, one should select:
1. Checkbox "A" in column "Motif name".
2. Press ">2" in column MEP.

After that one will get a list of transcription factors that have Activity Scores higher than 2.

<img width="1241" alt="Screenshot 2023-10-21 at 00 24 48" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/af2c5eaa-2ce8-4671-8434-5c9feda20c4d">

## Graph view page

Graph view page shows one a evolution tragecory between populations. One gets a list of branches that is tested in the evolution graph:
<img width="1130" alt="Screenshot 2023-10-21 at 00 27 18" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/0c3f58e3-836f-4bcf-bd6d-70c4c7626d32">

One can see a tragectory of Haematopoietic Development. One can reveal the significant transitions between two cell types by selecting an imputation framework and a TF. For example, one can choose SCALE and Boruta imputation framework and a GATA2 TF:
<img width="1119" alt="Screenshot 2023-10-21 at 00 30 26" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/464af784-80b8-4391-a6dc-c8545366be51">

The result page looks as follows:
<img width="1172" alt="Screenshot 2023-10-21 at 00 42 32" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/ea201ba7-91a5-4c27-83f3-9237349f54a6">

The graphs shows that a differentially significant transition has found between CMP and MEP branches.

## Comparison of Imputation Frameworks

The third feature of our database allows to find transcription factors that are differential only for specific experiment. For example, one needs to compare the scOpen and SCALE imputation methods with Boruta preprocessing:

<img width="1154" alt="Screenshot 2023-10-21 at 00 45 37" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/27dc30cc-1033-4c67-b429-d089d08a78f5">

The result page looks as follows:

<img width="1150" alt="Screenshot 2023-10-21 at 00 47 08" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/122da960-442a-430e-af62-4e605cac1fed">

In this page one can see whether TFs are significant between each pair of cell types. For example, we see that using scOpen method reveals that GATA1 is significant between Lympho-myeloid Primed Progenitor cells and Haematopoieitic Stem Cells whether SCALE does not show significance. This page can be used to reveal significant TFs along the tragectories.   
