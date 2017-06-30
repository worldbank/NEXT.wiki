## What is NextML

NextML is a web scale system for carrying out reproducible active learning experiments. It was created at the University of Madison-Wisconsin by [several contributors](https://github.com/nextml/NEXT/blob/master/CONTRIBUTORS.md). It has been successfully used by the NY Times for selecting humorous captions for cartons under a active learning tournament strategy and for many other commercial and academic users.

Advantages of using NextML include: web scalability, a well thought out (although pretty complex) structure for applications, algorithms and experimentation, out of the box visualizations of system and learner performance and a `jinja` templated query pages. NextML runs on python 2 although they porting to python 3. It uses Docker to interconnect a variety of architectural pieces (MongDB, Redis, etc.)

## Standing up and training of the Oracles

The Oracles are a pair of task specific machine learners that are expected to run continuously, dynamically accepting correction and learning from it. (For the prototype it was simpler to implement as daemons running forever than to maintain and care for training state). Vowpal Wabbit, is a fast out of core system that implements online learning and a variety of algorithms, including Active Learning.

Specifically, the NextML library was heavily modified to include Vowpal Wabbit as well as two new applications: _Website Relevance_ and _Product Classification_. NextML stands up an forever running experiment that can be linked to by Amazon MTurk and/or locally that trains task specific instances of Vowpal Wabbit. As this is occurring the Vowpal Wabbit instances are also used as an oracle to answer questions about relevant websites and potential products.

How to stand up the oracles is documented in the private NextML fork here.