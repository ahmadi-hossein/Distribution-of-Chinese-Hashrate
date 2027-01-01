# Distribution of Chinese Hashrate

## Citation

Please cite this work if you use it.

```bibtex
@misc{ahmadi2024distributionofchinesehashrate,
  author = {Hossein Ahmadi},
  title = {Distribution of Chinese Hashrate},
  year = {2024},
  url = {https://github.com/ahmadi-hossein/Distribution-of-Chinese-Hashrate}
}
```

This project is released under the MIT License. See the LICENSE file in this repository.

This notebook looks at how the share of Chinese Bitcoin hashrate was distributed across provinces over time, then turns that table into a small classification exercise. The descriptive part is the stronger part. The classification part needs careful reading, and this README explains why.

## Data

The table has 206 rows and 3 columns: date, province and share of Chinese hashrate. Dates run from 2020 into 2021. The share has a median near 4.48 and a mean near 10.64, so a few large values pull the average up. There are no missing values in the share column.

For modelling, rows are grouped by province and year, province is one hot encoded, and the target is whether the grouped share sits above the overall mean. That grouping leaves a very small dataset. The recorded test set has 9 rows.

## Diagrams

![From rows to groups](diagrams/diagram-1.svg)

![The classification task](diagrams/diagram-2.svg)

![Why perfect is weak](diagrams/diagram-3.svg)


## How the notebook is organised, and why

1. Exploration comes first, because the shape of the share distribution decides whether a mean based target makes sense. With a skewed distribution, above the mean is a minority label, and that should be stated plainly.
2. Grouping by province and year turns a time series into one row per province per year. This is simple to model, but it throws away the monthly movement that the charts show.
3. One hot encoding lets the classifiers use province as a feature. With few grouped rows and many province columns, a model can memorise provinces instead of learning a pattern.
4. Several classifiers are trained and compared, including logistic regression, nearest neighbours, decision tree, random forest, gradient boosting, AdaBoost, XGBoost, a support vector machine, Gaussian naive Bayes and a voting classifier. Comparing families is reasonable. The problem is the size of the test set, not the list of models.
5. Confusion matrices and ROC curves are plotted. On 9 test rows these plots look cleaner than the evidence behind them.

## Results recorded in the notebook

Some models record test accuracy of 1.00 on the 9 row test set, including AdaBoost. Others record 0.89, which is one wrong row, and one records 0.67. The voting classifier records accuracy near 0.889 with recall 1.0, precision 0.5 and F1 near 0.667.

An earlier version of this README said perfect train and test accuracy shows excellent performance without overfitting. That claim was wrong and I have removed it. Perfect accuracy on 9 grouped rows does not show absence of overfitting. It mostly shows that the task, as grouped and split, was easy to separate, and that province identity may carry the answer. One different split could change the ranking.

## Limitations

The grouped dataset is tiny, the split is random rather than by time, and provinces appear on both sides of the split. A time based split, training on earlier years and testing on later ones, would be a harder and more honest test. The notebook also does not report class balance for the grouped target in a way a reader can check quickly.

## Why the other models did not win, and what was not compared

On this one split, the models at 0.89 missed one test row and the model at 0.67 missed three, while AdaBoost and a few others missed none. With 9 rows, that difference is too small to rank algorithms. It would be misleading to say the others failed. What was not compared: repeated splits, cross validation results reported per model in a single table, a time based split, a simple baseline such as always predicting the majority class, and a regression version that predicts the share itself instead of a binary label. Until those are run, the fair conclusion is that the descriptive charts are informative and the classifier ranking is not settled.

## Sources

Data: the province level table of Chinese Bitcoin hashrate share described above, with 206 rows covering 2020 into 2021. No external data source is named in this repository, so none is claimed here.

Methods named in the notebook: logistic regression, nearest neighbours, decision tree, random forest, gradient boosting, AdaBoost, XGBoost, support vector machine, Gaussian naive Bayes and a voting classifier.

## Licence

MIT License, copyright 2024 Hossein Ahmadi. See the LICENSE file for the full text.
