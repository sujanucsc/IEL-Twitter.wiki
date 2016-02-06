## The impact to the candidate selection and disambiguation tasks by varying number of selected candidates for each mention (top-k).

### Movie Domain

| top-k Value        | Candidate Selection Accuracy (%) | Disambiguation Accuracy (%) |
| ------------- |:-------------:| -----:|
| 5  | 78.74 | 57.00 |
| 10  | 85.50 | 57.97 |
| 15  | 88.40 | 60.86 |
| 20  | 88.89 | 61.35 |
| 25  | 90.33 | 60.97 |
| 30  | 90.82 | 60.86 |
| 35  | 91.78 | 61.83 |

### Book Domain

| top-k Value        | Candidate Selection Accuracy (%) | Disambiguation Accuracy (%) |
| ------------- |:-------------:| -----:|
| 5  | 87.36 | 58.94 |
| 10  | 92.10 | 60.00 |
| 15  | 92.63 | 60.52 |
| 20  | 93.15 | 61.57 |
| 25  | 94.73 | 61.05 |
| 30  | 94.73 | 61.05 |
| 35  | 94.73 | 61.05 |

![](https://github.com/sujanucsc/IEL-Twitter/blob/master/images/results-analysis-1.jpg)

As shown, increasing the top-k candidates increases the accuracy from 58.94% to 61.57% (books) and from 57% to 61.83% (movies) for K=5, 10, 15, 20, 25, 30, 35 with more dramatic increases in smaller K values and coming to a near plateau around K=20.


## The impact to the implicit entity linking task by varying the number of relationships considered to build the factual knowledge component of the entity model.

![](https://github.com/sujanucsc/IEL-Twitter/blob/master/images/results-analysis-2.jpg)

As shown, entity linking has best performance when we select the top 10 relationships. It starts to have negative impact when adding more than 15 relationships. This is due to the inclusion of relatively irrelevant knowledge.  