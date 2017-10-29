# Basic Search
The basic search method uses elasticSearch to function properly. This is an API used to facilitate search queries and get results from it. ElasticSearch is used because any other searching method would make the search too long to be of any real value to the end user. This is because the dataset is simply too large for conventional methods - a simple search query could take hours using conventional means, while with elasticsearch it usually takes less than a second.

To use the basic search, one has to enter a query into the corresponding field. This query is then compared to all asked questions, and the ones that are considered the most similar are then returned - with the most similar one on top and everything that is less similar beneath it - descending in rank. The method used to compare the query to the title and description of the question is the cosine similarity method; it turns each query and document into a vector and through a calculation, it calculates the score of each query/document combination. Then, it ranks them from high to low.

Two other features in any search that is done with the search, are a displayed timeline and a displayed wordcloud of the made search. The wordcloud displays the most occurring words in the questions that were found by the search engine, while excluding stopwords. This could give the user an overview of words that could possibly be relevant to the user's search query. The timeline displays the years in which the questions, that are found by the search engine, were posted. This could give the end user an idea in what years their question was relevant.

[[https://github.com/MeirBon/Zoekmachines_Final/blob/master/images/screenshots/results.png]]

Due to the use of cosine similarity as measure, it does have some issues with longer queries. For example,
*  "Hoeveel honden bestaan er in de wereld?" has as result, "Hoeveel champagnestreken bestaan er over de hele wereld?"
*  "Wat is het verschil tussen de eerste en de tweede kamer?" has as result, "Wat is het verschil tussen de eerste en tweede generatie allochtonen op het gebied van hulpverlening?"

Due to the use of cosine similarity as measure, these results are reasonable to expect, but they are obviously not what was requested.