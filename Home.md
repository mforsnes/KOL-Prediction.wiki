This repository is for a project worked in conjunction with the marketing department of a partner company to determine the influence of academic researchers in different fields of medicine using machine learning.  The project consists of two parts: Data mining and the classification algorithm.

The data mining code accesses the pubmed database to perform a quick query of authors for a particular field of medicine.  The field can be changed by altering the 'search_term' field.  An email is required to access this database under the Entrez.email term.  The query then sorts authors to the top 1000 most published authors.  Edges are created between authors who have shared publications to create a graph to further analyze and determine researchers with a high degree of collaboration with other researchers.

The list of authors is then fed into a secondary query which scrapes data from Google scholar.  This step is by far the longest, but adds many important metrics that are not possible to query from the pubmed database.

Lastly, the NetworkX library is used to determine centrality scores for coauthorship and institutional affiliation.  The goal with this step is to provide collaboration metrics between researchers as a form of data engineering.

The second part of this project is the machine learning algorithm.  For this part I hard coded in Python a Random Trees algorithm.  The purpose of hard coding a Random Trees algorithm rather than using an off the shelf decision tree algorithm is to provide finite control over structure and hyperparameters, but also as a proof of concept.  The Random Forests algorithm underwent several rounds of hyperparameter tuning on the training data.  The best figures achieved were as follows: 

Training accuracy: 96.58%

Testing accuracy: 91.12%

The algorithm was trained on training data provided by the partner company.  For obvious reasons, this list can't be provided in this repository, but this can be replicated by using an existing list of KOLs for a field along with a list pulled from the data mining code for the same field and using the data parsing tool.