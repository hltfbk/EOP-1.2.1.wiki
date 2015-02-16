The [EXCITEMENT Open Platform](http://hltfbk.github.io/Excitement-Open-Platform/) (EOP) is a generic architecture and a comprehensive implementation for textual inference in multiple languages. The platform includes state-of-art algorithms, a large number of knowledge resources, and facilities for experimenting and testing innovative approaches. 
  
  
#### Major changes of release 1.2.1 compared to release 1.2.0

_New Features_:

* AdArte (A Transformation-Driven Approach for Recognizing Textual Entailment) is based on modelling entailment relations as a classification problem where the single T-H pairs are first represented by a sequence of edit operations (i.e., deleting, replacing and inserting pieces of text) called transformations needed to transform T into H, and then used as features to feed up a supervised learning classifier to classify the pairs as positive or negative examples.

* Installation script for installing the EOP and also TreeTagger after you read and agree with its licence.

* Minor changes to the visualization tool and EOPRunner for using the EOP via CLI


_Bug Fixes_:  

* Wrong Italian part-of-speech mapping.


_Known Bugs and Limitations_:  

* Scorer for evaluating binary-class classification problems only.


#### New available annotated Data Sets to be used with the EOP

* RTE-3 for Bulgarian language.

* SICK (Marelli et al, 2014) is the data set that was used at SemEval-2014 for the two subtasks of (i) Relatedness (i.e., predicting the de-gree of semantic similarity between two sentences), and (ii) Entailment (i.e., detecting the entailment relation holding between two sentences). 

* The EXCITEMENT English development data set (Kotlerman et al, for coming year 2015) contains email feedbacks sent by customers of a railway company where customers state reasons for dissatisfaction with the company.


