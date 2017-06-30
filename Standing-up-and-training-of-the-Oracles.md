## What is NextML

NextML is a web scale system for carrying out reproducible active learning experiments. It was created at the University of Madison-Wisconsin by [several contributors](https://github.com/nextml/NEXT/blob/master/CONTRIBUTORS.md). It has been successfully used by the NY Times for selecting humorous captions for cartons under a active learning tournament strategy and for many other commercial and academic users.

Advantages of using NextML include: web scalability, a well thought out (although pretty complex) structure for applications, algorithms and experimentation, out of the box visualizations of system and learner performance and a `jinja` templated query pages. NextML runs on python 2 although they porting to python 3. It uses Docker to interconnect a variety of architectural pieces (MongDB, Redis, etc.)

## What are Oracles

The Oracles are a pair of task specific machine learners that are expected to run continuously, dynamically accepting correction and learning from it. (For the prototype it was simpler to implement as daemons running forever than to maintain and care for training state). Vowpal Wabbit, is a fast out of core system that implements online learning and a variety of algorithms, including Active Learning.

Specifically, the NextML library was heavily modified to include Vowpal Wabbit as well as two new applications: _Website Relevance_ and _Product Classification_. NextML stands up an forever running experiment that can be linked to by Amazon MTurk and/or locally that trains task specific instances of Vowpal Wabbit. As this is occurring the Vowpal Wabbit instances are also used as an oracle to answer questions about relevant websites and potential products.

## Standing up the Oracles

**Background**

Although NextML is capable of launching in cluster mode into AWS it was simpler to just launch in local mode on an instance. Launching remotely into AWS has been scripted as a utility script, for the interested, [here](https://github.com/worldbank/Firms-Web-Scraping/blob/master/utils/nextml/create.nextml.m3.large.sh). Note this will require valid AWS keys.

As mentioned previously, the oracles (there are two) are implemented as instances of vowpal wabbit. The NextML `docker-compose` .yaml file that launches the system has been modified to include a [vowpal wabbit](https://github.com/worldbank/NEXT/tree/master/next/vowpal_wabbit_image) image as well as launch [two instances of it](https://github.com/worldbank/NEXT/blob/master/local/docker-compose.yml.pre#L129-L147).

**Build the Docker Images**

After logging into the Xfce4 desktop, create a new terminal window and `cd` to the `NEXT` directory. Run the following commands,

```
cd local
./docker_up.sh # this will stand up the NextML system
```

If this is the first run of NextML it will begin to build many different components, like MongoDB, Redis and Vowpal Wabbit, all of which are required and take a while to build. It may take up to an hour or more but this procedure only needs to be done once.

**Verify the Frontend is Running**

Once done building the various Docker images, open a browser to `http://localhost:8000/home/`. If everything is working as expected you will see a banner stating _Welcome to NEXT!_ and under _Application Documentation_ you will see _ProductClassification_ and _WebsiteRelevanceClassification_, which are custom made NextML applications.

**Exposing port 8000**

So that the crowd can interface with the system you will need to expose port 8000. Follow these [instructions but use port 8000](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/authorizing-access-to-an-instance.html).

## Training the Oracles

With the NextML system up and running we must do two things: a) provide some initial data from which to learn from via an NextML _experiment_ and also b) expose the experiment as an MTurk _survey link_ type HIT.

**Provide Initial Data**

To provide some initial data we will use the `example_input.csv` and the Firm Web Scraping system to generate initial features for training the oracles. With these features we will launch task specific experiments for the oracles to learn from and for MTurkers (or local users) to correct the learner upon.

From the Firm Web Scraping repository, type the following,
```
source ../firms/bin/activate # active the Firm Web Scraping python virtual environment 
ipython # get an easy to use python console
from Database import Stage1
mystage = Stage1()
Stage1.run()
```

In another terminal window, navigate to the Firm Web Scraping repository and type
```
tail -f sink.json.intermediate
```
and in another window, type
```
tail -f product.sink.json.intermediate
```
(assuming the `.intermediate` files have been created yet). You will see various features being dumped to disk and this is a way to monitor progress. When the this Data Staging: Source process is finished you will see two zip files, `database.output.products.zip` and `database.output.website-relevance.zip`.

This will provide some initial training data for this walk through. Note this process takes about 20 minutes to download 49 businesses. The system assumes only 300 businesses per month will be used so this is a slow but acceptable speed by which to extract features from business websites. Note: This process can be multi threaded for some speedup.

**Start the Oracles (NextML Experiments)**

To actually push this data to the oracles we need to launch two new NextML experiments and create two new HITs. The HITs will expose the experiments to the crowd and invite them to participate. To launch the experiments,

1. Go to [Initialize Experiment](http://localhost:8000/initExp/)
1. To start the Website Relevance oracle, select the website relevance experiment configuration file at `./Web Firm Scraping/local/websiterelevance/websiterelevance.yaml`
1. For the "target data" select `./Web Firm Scraping/database.output.website-relevance.zip`
1. Press the `Launch Experiment` button
1. The experiment will successfully launch and indicate a `Query` page and a `Dashboard` page. Right click the `Query` page and save the link. We will need it to for MTurk.

Repeat the above process for the Product Classification oracle, but use `./Web Firm Scraping/local/productclassification/productclassification.yaml` and `./Web Firm Scraping/database.output.product.zip`. Save the `Query` page link as well.

**Expose the Oracles as MTurk HITs**
