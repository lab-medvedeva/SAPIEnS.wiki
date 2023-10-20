# SAPIEnS Database description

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




