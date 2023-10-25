# SAPIEnS Database description

## Aims of the SAPIEnSdb development:
 

## List of the datasets

You can find list of available footrpint-based datasets in the base at https://sapiensdb.com/datasets/

<img width="1215" alt="Screenshot 2023-10-21 at 00 07 28" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/68d497ba-ece4-41eb-a1f9-5e849abbd214">

### Dataset Page

This page describes experiments provided for our database. You can access this page using link https://sapiensdb.com/datasets/1/ (1 is id of dataset in our base).

Dataset page contains three options:
1. Tab "Experiment list" shows the experiments with completed RGT-HINT results. We have uploaded results for best iteration after every imputation method. Link to the experiment number (column #) follows you to the "Activity Score" page
2. Tab "Built-in graphs" allows you to select one of the evolution graphs built by admin users. Evolution graph shows transitions between cell types in the dataset.
3. Tab "Compare experiments by TF" allows to query request whether selected imputation factor is revealed significant between two available imputation frameworks. 
<img width="734" alt="Screenshot 2023-10-21 at 00 17 39" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/c6c690ac-2642-4f97-8ebb-59345e88a306">

## Activity Scores calculation

The first feature of your database is to find significant evolution parts between activity scores. Table shows the list of all available transcription factors from [HOCOMOCO](https://hocomoco11.autosome.org/) motifs:
<img width="1278" alt="Screenshot 2023-10-21 at 00 21 22" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/b789e35a-ec62-41f3-8188-24b95c70a25c">

If we need to find the activated transcription factors of category A in MPP branch, you should select:
1. Checkbox "A" in column "Motif name".
2. Press ">2" in column MEP.

After completing the steps you will get list of transcription factors that have Activity Scores more than 2.

<img width="1241" alt="Screenshot 2023-10-21 at 00 24 48" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/af2c5eaa-2ce8-4671-8434-5c9feda20c4d">

## Graph view page

Graph view page shows you the evolution branch between first population. You get list of branches that tested in the evolution graph:
<img width="1130" alt="Screenshot 2023-10-21 at 00 27 18" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/0c3f58e3-836f-4bcf-bd6d-70c4c7626d32">

We see the database show evolution lineage of Haematopoietic Development. You can reveal the significant transitions between two cell types by selecting the imputation framework and Transcription Factor. For example, we take SCALE + Boruta imputation framework and transcription factor GATA2:
<img width="1119" alt="Screenshot 2023-10-21 at 00 30 26" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/464af784-80b8-4391-a6dc-c8545366be51">

After pressing the button you will get the results:
<img width="1172" alt="Screenshot 2023-10-21 at 00 42 32" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/ea201ba7-91a5-4c27-83f3-9237349f54a6">

The graphs shows that differentially significant transition has found between CMP and MEP branches.

## Comparison of Imputation Frameworks

The third feature of our database allows to find transcription factors that are differential only for specific experiment. For example, we need to compare the scOpen and SCALE imputation methods with Boruta preprocessing:

<img width="1154" alt="Screenshot 2023-10-21 at 00 45 37" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/27dc30cc-1033-4c67-b429-d089d08a78f5">

We press the button compare and get the following page:

<img width="1150" alt="Screenshot 2023-10-21 at 00 47 08" src="https://github.com/lab-medvedeva/SAPIEnS/assets/5366960/122da960-442a-430e-af62-4e605cac1fed">

In this page we see a table that shows are whether the transcription factors are significant between each pair of cell types. For example, we see that using scOpen method reveals that GATA1 is significant between Lympho-myeloid Primed Progenitor cells and Haematopoieitic Stem Cells whether SCALE not shows significance. This page can be used to reveal significant transcription factors in the complex evolution.   



