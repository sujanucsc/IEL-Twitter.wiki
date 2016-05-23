# Implicit Entity Liking in Tweets - Supplemental Material

##Abstract

<div style="text-align: justify; text-justify: inter-word;">
Over the years, Twitter has become one of the largest communication platforms providing key data to various applications such as brand monitoring, trend detection, among others. Entity linking is one of the major task in natural language understanding from tweets and it associates entity mentions in text to corresponding entries in knowledge bases in order to provide unambiguous interpretation and additional context. State-of-the-art techniques have focused on linking explicitly mentioned entities in tweets with reasonable success. However, we argue that in addition to explicit mentions -- i.e. _The movie Gravity was more expensive than the mars orbiter mission_ -- entities (movie Gravity) can also be mentioned implicitly -- i.e. _This new space movie is crazy. you must watch it!_. This paper introduces the problem of implicit entity linking in tweets. We propose an approach that models the entities by exploiting their factual and contextual knowledge. We demonstrate how to use these models to perform implicit entity linking on a ground truth dataset with 397 tweets from two domains, namely, Movie and Book. Specifically, we show: 1) the importance of linking implicit entities and its value addition to the standard entity linking task, and 2) the importance of exploiting contextual knowledge associated with an entity for linking their implicit mentions. We also make the ground truth dataset publicly available to foster the research in this new research area.
</div>


## Results

### The impact to the candidate selection and disambiguation tasks by varying number of selected candidates for each implicit entity mention (top-k).

#### Movies Domain

| top-k Value        | Candidate Selection Accuracy (%) | Disambiguation Accuracy (%) |
| ------------- |:-------------:| -----:|
| 5  | 78.74 | 57.00 |
| 10  | 85.50 | 57.97 |
| 15  | 88.40 | 60.86 |
| 20  | 88.89 | 61.35 |
| 25  | 90.33 | 60.97 |
| 30  | 90.82 | 60.86 |
| 35  | 91.78 | 61.83 |

#### Books Domain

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

As shown, increasing the top-k candidates increases the accuracy from 58.94% to 61.57% (books) and from 57% to 61.83% (movies) for K=5, 10, 15, 20, 25, 30, 35 with more significant increases in smaller K values and coming to a near plateau around K=20. The small dip exhibited in disambiguation graph after K=20 may be due to following reason. The candidates are selected based on the strength of the evidence calculated based on weighted content overlap between entity model and tweet. The time salience feature is not considered for candidate selection step. However, time salience is considered in disambiguation step. So with the increment of k, it is possible that new candidates were included with high time salience and they get ranked top due to their dominance in time salience value.


### The impact to the implicit entity linking task by varying the number of relationships considered to build the factual knowledge component of the entity model.

![](https://github.com/sujanucsc/IEL-Twitter/blob/master/images/results-analysis-2.jpg)

As shown, entity linking has best performance when we select the top 10 relationships. It starts to have negative impact when adding more than 15 relationships. This is likely due to the inclusion of relatively irrelevant knowledge.  

### Contribution of the contextual knowledge component of the entity model at each step.

| Step        | Domain | Without ctx | With ctx |
| ------------- |:-------------:| -----:| ------: |
| Candidate Selection  | Movie | 77.29% | 90.33% |
|   | Book | 76.84% | 94.73% |
| Disambiguation  | Movie | 51.7% | 60.97% |
|   | Book | 50.00% | 61.05% |

The contextual knowledge component of the entity model helped to increase the accuracy of candidate selection step by 14% and 19% and accuracy of disambiguation step by 15% and 18% for movies and books, respectively.

### Qualitative Evaluation

| Reason for Error     | Example Tweets |  Entity |
| ------------- |:-------------:| ------------:
| Lack of contextual knowledge of the entity  | [502822642978521089](https://twitter.com/El_flaco_swaq/status/502822642978521089) | [White Bird in a Blizzard](http://dbpedia.org/resource/White_Bird_in_a_Blizzard) |
|| [505634755262439424](https://twitter.com/catbirdswift/status/505634755262439424) | [White Bird in a Blizzard](http://dbpedia.org/resource/White_Bird_in_a_Blizzard) |
| Presence of novel entities | [502085367177424897](https://twitter.com/seangentille/status/502085367177424897) | [Deepwater Horizon](http://dbpedia.org/resource/Deepwater_Horizon_(film)) |
|| [502827524150534145](https://twitter.com/moviesteem/status/502827524150534145) | [Deepwater Horizon](http://dbpedia.org/resource/Deepwater_Horizon_(film)) |
| Cold start of entities and topics | [497880200106221568](https://twitter.com/RoomtoRead/status/497880200106221568) | [The Ice Dragon](http://dbpedia.org/resource/The_Ice_Dragon) |
|| [496404043430772737](https://twitter.com/topix_video/status/496404043430772737) | [The Ice Dragon](http://dbpedia.org/resource/The_Ice_Dragon) |
| Multiple implicit entities in the same tweet | [504854429950935040](https://twitter.com/CourtneyJeanZ/status/504854429950935040) | [Divergent](http://dbpedia.org/resource/Divergent_(film)), [The Fault in Our Stars](http://dbpedia.org/resource/The_Fault_in_Our_Stars_(film))| 
|| [498606058295029762](https://twitter.com/JennaScheiner/status/498606058295029762) | [Divergent](http://dbpedia.org/resource/Divergent_(film)), [The Fault in Our Stars](http://dbpedia.org/resource/The_Fault_in_Our_Stars_(film))|



## Evaluation Data

[Annotated Movie Dataset](https://github.com/sujanucsc/IEL-Twitter/blob/master/data/movie_annotations.json)

[Annotated Book Dataset](https://github.com/sujanucsc/IEL-Twitter/blob/master/data/book_annotations.json)
