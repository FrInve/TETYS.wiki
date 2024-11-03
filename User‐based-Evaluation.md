# Evaluation Study

Testing a product is essential in the design process with the aim of creating a product that truly responds to the
users'
needs and meets their goals.
As the development team of TETYS, we take it as our responsibility to perform iterative tests so that we can identify
problems and implement solutions into plausible improved versions.
The main purposes of the evaluation are to understand the interaction between the users and the tool, framing the
difficulties found by the users and, consequently, improving the tool.

Our evaluation study was carried out to validate the proposed interaction paradigm and to understand
how effectively
users could benefit of the tool. For this study, a running web
front-end application was developed to provide the participants with a realistic interaction (
see [CORToViz](http://gmql.eu/cortoviz)).

CORTOViz presents a preliminary selection of features of the final TETYS platform. It works on top of
the [CORD-19 dataset](https://www.kaggle.com/datasets/allen-institute-for-ai/CORD-19-research-challenge)
collected during the pandemic, to date the most comprehensive
dataset available to date about research on COVID-19 and SARS-CoV-2.
CORToViz offers insight into the various topics that have defined the global COVID-19 crisis, their interactions, and
temporal dynamics. Furthermore, we demonstrate the advantages of employing a statistical approach for dynamic topic
modeling based on results from deep learning-based language models.

## Participants

To meet the requirements for getting statistically significant numbers (see
the [procedure advised by Jacob Nielsen](https://www.nngroup.com/articles/how-many-test-users/), 21 users
were involved in the usability study (mean age was 26.5). In this way, a reasonable amount of data could be collected
and analyzed to
significant numeric results (see [Jacob
Nielsen. "[ How Many Test Users in a Usability Study?](https://www.nngroup.com/articles/how-many-test-users/)", June
3rd,
2012, Nielsen Norman Group).

A set of target users was selected (all participating in the study on a voluntary basis) and, in the analysis of the results, was divided into three groups based on the users’ professions:

- one group of 7 students (in the communication design and computer science curricula),
- one group of 7 researchers (with a data science background), and
- one group of 7 professionals (working in the data analytics domain).

## Procedure

The study was conducted with individual sessions in presence with an introduction of the project and a brief
demo of how the tool is generally organized.
Each user was asked to connect to the online tool with the assigned computer and perform some tasks, as follows:

```
1. Search the keyword "common comorbidities"; visualize only the topics with a Similarity score > 65%. Download the plot.

2. Search the keyword 'viral infection' and select the first three topics by Similarity score. Explore their trends with
   a time comparison: which topic was more represented just after the beginning of large-scale vaccine testing and
   before the first variants were identified?

3. Select only the least represented topic (of the shown six) and change the temporal resolution to weakly. What do
   you note around the end of 2021?

4. Select only the least represented topic (of the shown six) and perform a statistical test to check if its
   coverage in the intervals [2023/08/30, 2021/01/31] and one year later [2021/08/29, 2022/01/30] is significantly
   different (with p-value<5%)
```

The users were encouraged to carry on the activity autonomously but, if necessary,
they could ask for clarifications.

The users were then asked to fill out a questionnaire so we could gather data to analyze, both with quantitative and
qualitative questions.

## Procedure

Quantitative and qualitative data were collected for each participant:

- As *quantitative data*, the SUS score and NASA-TLX score were collected.
  Specifically, SUS is a psychometric tool, used to assess perceived system
  usability ([Brooke, 1995](https://digital.ahrq.gov/sites/default/files/docs/survey/systemusabilityscale%2528sus%2529_comp%255B1%255D.pdf))(
  [Lewis & Sauro, 2009](https://doi.org/10.1007/978-3-642-02806-9_12)).
  NASA-TLX is used to measure the perceived workload of the participants when using the
  system ([Hart & Staveland, 1988](https://doi.org/10.1016/S0166-4115(08)62386-9)).
- As *qualitative data*, comments made during the interviews by each participant were annotated and analyzed,
  and systematized using inductive thematic analysis ([Braun & Clarke, 2006](https://doi.org/10.1191/1478088706qp063oa)).

The data was organized into three groups corresponding to the skill levels groups used to classify the participants.
The collected data were analyzed, first, with an inductive approach to extrapolate relevant insights. We then clustered
the relevant comments into overarching themes.

<!--Brooke, J. (1995). SUS: A quick and dirty usability scale. Usability Eval. Ind., 189.-->
<!--Lewis, J. R., & Sauro, J. (2009). The Factor Structure of the System Usability Scale. In M. Kurosu (Ed.), Human Centered
Design (pp. 94–103). Springer. https://doi.org/10.1007/978-3-642-02806-9_12-->
<!--Hart, S. G., & Staveland, L. E. (1988). Development of NASA-TLX (Task Load Index): Results of Empirical and Theoretical Research. In P. A. Hancock & N. Meshkati (Eds.), Advances in Psychology (Vol. 52, pp. 139–183). North-Holland. https://doi.org/10.1016/S0166-4115(08)62386-9-->
<!--Braun, V., & Clarke, V. (2006). Using thematic analysis in psychology. Qualitative Research in Psychology, 3, 77–101. https://doi.org/10.1191/1478088706qp063oa-->

## Results

From the SUS questionnaire, we recorded that
the measured average SUS score was 69.9;
the score of the System Usability was 72.7;
while the score for System Learnability was 58.6.

Overall, the SUS score was slightly above the average (i.e., a score of 68) [(Sauro, 2011)](https://measuringu.com/sus/).
Unfortunately, the system's learnability needs clear improvement.

Specific scores for the three groups can be appreciated in the table.

<!--Sauro, J. (2011, February 11). MeasuringU: Measuring Usability with the System Usability Scale (SUS). https://measuringu.com/sus/-->

![img.png](img.png)

Regarding the workload measured through NASA-TLX, the value is measured on a scale from 0 to 100,
where 0 equals low effort, while 100 equals excessive effort from the user.
The average score recorded after this analysis was 37.5.
The values for each specific scale and for each group can be observed in the table below.

![img_1.png](img_1.png)

The results of the thematic analysis highlighted common themes across the three skill-level groups.
All the participants considered the search tool clear and effective, while specific issues were found; the main points
that were arisen.

In terms of understandability of the process, the users found that:

- the explanatory message introducing each task was too vague
- the difficulty in distinguishing some proposed topics from each other (sometimes found too similar)
- the scrolling of the page reduced the readability of the content
- the visualization of the time series lines was not satisfactory
- the choice of marking topics with numerical IDs was not user-friendly

In terms of possible new features, the users suggested:

- the possibility to express an entire sentence in natural language in the keyword prompt was requested
- the addition of on-hover features to match a topic wordcloud with a time series line
- the addition of filters to narrow down the initial selection of topics
- the possibility of zooming in on the graph
- the possibility to compare more time intervals and different topics

## Takeaways

This evaluation session was focused on assessing the usability and effectiveness of the interaction paradigm. The
results were mostly positive as the majority of the participants found the interface quite intuitive despite having
encountered some difficulties, confirming that the possibility of building a research topic exploration system is of
interest.
Regarding the tasks the main takeaways were:

- **The user interaction needs improvement**
- **More explanations and tooltips are needed to decorate the interface**
- **The computation and visualization of wordclouds should be improved**
- **A statistical toolbox to compare topics and intervals should be added**

All these aspects will be targeted in the future development of the TETYS project, targeting a novel and more advanced system that
overcomes the first CORToViz prototype.


<!--
## Indications for evaluating the next prototype

1. Scroll the top trends of the moment and explore the A topic. Make a personalized time comparison and download the
   graph.

2. Search the keyword B and select the topics C, D, and E. Explore their trends with a time comparison. Discover the
   changes of the topic D.

3. Upload a document about F and find out which topic is associated with. Explore its trends by making a time comparison
   and consult one of the published materials.

4. Search the keyword G and select the topics H and I. Search the keyword L and select the topics M and N. Discover
   their trends by making a time comparison. Save the graph.

5. Go back to your first keyword research (B) and select the topic O. Explore the topic and make a comparison with fixed
   parameters. Consult two of the displayed materials.
-->
