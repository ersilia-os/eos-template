# Fit folder

Every model keeps a training-data record in `training_data/`, even a model without a training step. Models with source `Internal` or `Replicated` also keep here the data and code used to train the model, and the results of model performance.

This folder is stored in S3 with [eosvc](https://github.com/ersilia-os/eosvc), not in git, except `training_data/training_data.json`, which stays in git. Add `"fit": "public"` to `access.json` and keep the `#eosvc managed` block at the end of `.gitignore`, as the template has it:

```
#eosvc managed
model/framework/fit/*
!model/framework/fit/training_data/
model/framework/fit/training_data/*
!model/framework/fit/training_data/training_data.json
```

Then run `eosvc upload --path fit/training_data/README.md` and, when there are data files, `eosvc upload --path fit/training_data/data` (same for `fit/src` and `fit/data` if there is training code). Never upload `fit` or `fit/training_data` as a whole: eosvc would also put `training_data.json` in S3. See [Checkpoints and storage](https://ersilia.gitbook.io/ersilia-book/ersilia-model-hub/model-contribution/model-template#checkpoints-and-storage).

Please adhere to the following structure:

## `training_data` folder
The record of the data the model was trained on: what it is and under which licence, or why there is none. The record is `training_data.json`, kept in git. The data files go in `data/`, and a one-sentence `README.md` points to the record; both are stored with eosvc. The [`/model-incorporation-code`](https://github.com/ersilia-os/ersilia-skills/tree/main/skills/model-incorporation-code) skill writes and checks the record and uploads the data files. See [Training data](https://ersilia.gitbook.io/ersilia-book/ersilia-model-hub/model-contribution/model-template#training-data).

## `data` folder
This folder should contain the original data. If data processing is applied, please save a new file and do not modify the original. 

## `src` folder
Code to clean the data, train the model and plot the model performance results. Use the following notation:
- 00_data_cleaning.py: functions to clean data. This should include, at the minimmum, the standardisation of molecules using RDKIT or the `standardiser` package.
- 01_fit.py: code to train the actual model. Best practice would be to do a 5-fold (or 3-fold) cross-validation at 80-20 data split and train a final model with all the available data
- 02_performance.py: basic plots to assess model performance. At least, AUROC and a box plot or dot plot showing the predicted values for True Positives and True Negatives.

## `results` folder
Model performance information collected in `.json`, `.csv` and figures.

# Exceptions
In case of proprietary data, please include the relevant details about model training in the description of the model (method used, model performance during crossvalidation)

Models with source `External` only need the `training_data` record. Proprietary data that is not already public, and confidential data from a partner, go to the private bucket (`"fit": "private"`).