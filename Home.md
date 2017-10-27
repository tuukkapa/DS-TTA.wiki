# Twitter Trend Analysis - Report

## The group

* Max Koppatz
* Tuukka Paukkunen
* Markus Tuominen

## Project plan

We wanted to study currently trending and popular hashtags on twitter to understand what people's feelings are on hot subjects at the moment, as well as visualize what sort of words are heavily used in discussions about them.

The selected hashtags will have to be mined using tools like tweepy, and a free Twitter sentiment corpus like Niek Sanders' dataset or one from Kaggle will be used to train a semantic classifier.

Using libraries like NLTK we will train and use a classifier to study the mined tweets of a handful of currently active hashtags for public opinion, as well as form statistical representations of popular vocabulary within each topic.

The topical popular vocabulary can be visually represented with word clouds, and their relative positivity/negativity compared with histograms for instance.

### The added value

Social media presence is vital for any modern company or community. Hashtags are in big role in communication at social media. Our Twitter trend analysis gives a tool to get a feeling of the sentiment climate around certain hashtags. The tool can be used for instance by a data scientist, either an individual or a company or community representative. It gives individuals and communities an opportunity to check what kind of discussion around certain hashtag is going on and whether the discussion is such that it is beneficial (or not harmful!) to get into that discussion.

Being aware of how "the masses" feel about current topics is valuable in itself, and combined with knowing what words people use to express themselves there you can for example guide PR involvement what to involve yourself in and perhaps how.
Or at the very least, what not to say publicly! The word clouds also help find topics which seem to be related. For instance from Spain's word cloud one can see topics like "Catalonia" or "vote".

## The implementation

### Functionality of the application shortly

#### 1. Collecting tweets from Twitter's API

A hashtag is given as an input for the application. It searches newest tweets in English with the given hashtag from Twitter's API. Tweets can be saved into a file (one tweet per row as text) for later processing or the tweets are also accessible as a list for immediate processing.

#### 2. Processing tweets

The application classifies the tweets into three classes: positive, neutral and negative. Input for processing is either from a file (one tweet per row as text) or from a list. 

#### 3. Visualising

Visualizer creates a word cloud from the words in tweets. Visualizer creates also a bar chart which contains the proportions of positive, neutral and negative tweets from a topic. The results are saved as png files.

### The application and process under the hood

The application consists of Python scripts. Source code can be found from [Github](https://github.com/tuukkapa/DS-TTA).
#### The architecture

We decided to build a 1-dimensional Convolutional Neural Network with Word2Vec embeddings as a classifier. This seemed the most interesting and proved surprisingly challenging to get to work. Firstly we built the word vector space with gensims Word2Vec, and then the challenging part was feeding the tweets in this format to the CNN. We had a temporary solution with a simple ANN that had a test and validation accuracy of 79%. Converting the tweets to indexed sequences of Word2Vec vectors and using an embedding matrix we managed to feed the data into a CNN which improved the test/validation accuracy to about 85% on the dataset. That is a very good result when considering that people can agree with eachother on a tweets pos/neg sentiment only between 70-90% of the time. We added a neutral class that is whenever the classifier is unsure (0.35-0.65). This is however not a true neutral class, and more directly means uncertainty.

#### Dataset preprocessing

We used a sentiment analysis dataset collected from Ibrahim Naji's blog (Ibrahim Naji, 22.9.2012, para. 4). That dataset contains 1 578 627 classified tweets. The tweets in that dataset are marked as 1 for positive sentiment and 0 for negative sentiment. We only needed the tweet strings and the sentiment label and discarded the rest. 
We removed emojis, hashtags, and similar unhelpful things from the training tweets. We did NOT however remove such stop-words as and/or and so on. Nor did we remove instances of URLS, @user, and emails. We substituted these with the tokens URL_ADDRESS, AT_USER, and EMAIL_ADDRESS as we thought they play a role in sentence structure. The tweets were also tokenized and converted to vectors with Word2Vec.

#### Training the Convolutional Neural Network
The CNN was then trained by being fed this training data, using 80% as training data, 10% as validation and 10% as test data. After iteratively from a small network making changes and arriving at a good enough architecture, GridSearchCV was used to tune the hyper-parameters. This means grid searching a parameter table and using K-Fold Cross Validation on each setup to determine the best one. Further tuning can improve the performance but realistically augmenting the training data among other things would be more beneficial at this point.

#### Classifying tweets

##### Collecting and cleaning tweets

The application uses Tweepy (a Python library) for communication with Twitter's API. The collected tweets are preprocessed where any "clutter" is removed from the tweets. Clutter here means all stopwords, linebreaks, special characters (such as emojis or pictographs), URLs, images or "RT" words (meaning "Retweet"). After the preprocessing the tweets are tokenized and stored in a dataframe.

##### Analyzing the tweets and visualizing the results

The trained CNN classifies the tokenised and cleaned tweets from the given dataframe as positive, neutral or negative and stores the data into a new dataframe. Visualizer receives a dictionary of token frequencies from which it forms a word cloud using Python's WordCloud library. Visualizer also receives a dataframe which contains proportions of positive, neutral and negative tweets. It creates a bar chart using matplotlib using the data in the dataframe to show the proportions of good and bad tweets from the selected hashtag.

![datascience_cloud](https://user-images.githubusercontent.com/7347109/32104801-9652bfa4-baeb-11e7-8a1d-1c12e4e588e8.png)

**Word cloud for #datascience**

![iotdatascienceresults](https://user-images.githubusercontent.com/7347109/32111970-b8ee5ba0-bb44-11e7-9002-9606e0db5567.png)

**Bar chart showing sentiment classification for datascience and iot**


### Usage of the application

Download the contents of the repository from [Github](https://github.com/tuukkapa/DS-TTA).

**Please note**: you need to get your own API keys to [Twitter API](https://apps.twitter.com) and edit the credentials.py file to insert the values to the correct variables: consumer_key, consumer_secret, access_token_key and access_token_secret.

For instance, if your keys are following (these credentials are bogus):

* Consumer key: J43O2JI4O2I
* Consumer secret: 54J3OI5J34IOJ543HHF
* Access token key: 4234324256464-5345GLH35L3H4K54379853
* Access token secret: 5435H34UI5G3LHJ65465FSJFSDIOJ

Then the contents of your crendentials.py should look like this:
```
consumer_key = "J43O2JI4O2I"
consumer_secret = "54J3OI5J34IOJ543HHF"
access_token_key = "4234324256464-5345GLH35L3H4K54379853"
access_token_secret = "5435H34UI5G3LHJ65465FSJFSDIOJ"
```

Packages required to run the program can be installed using the included requirements.txt file e.g. `sudo pip3 install -r requirements.txt`

Main entry point to the program is the main.py file which supports two commands: `get` and `process`. `get` retrieves tweets into files for later use and `process` runs the analysis and creates visualizations.  

Basic syntax for the commands is the following:     
To run analysis on hashtags: `python3 main.py process -q hashtag1 [hashtag2 ... hashtagN] [-n COUNT]`  
To store tweets into files: `python3 main.py get hashtag1 [hashtag2 ... hashtagN] [-n COUNT]`  
To run analysis on files: `python3 main.py process -f file1 [file2 ... fileN]`  
To input custom messages to the classifier: `python3 main.py interactive`  

Result images are stored into the directory called "results". If you save tweets into files, you can find those under "tweets" directory.

Hashtag is the hashtag from which you want to search tweets. Write the hashtag without hash sign (#). For instance, to process the default number of newest tweets from hashtag #datascience, write at terminal:  
`python3 main.py process -q datascience`

## What we learned

### Technically

Python offers many ready made and useful tools for practically all the requirements which we had during this project.

Connecting to Twitter API was very easy using Tweepy. It was surprising how much "clutter" there was inside tweets, e.g. line breaks, emojis, pictograms, URL addresses, truncated words etc. All of those needed to be removed from the tweets before feeding the data to the convolutional neural network. Building the convolutional neural network took some effort to get it working correctly.

### From the results

#### Trump and Putin

From the results we learned that if something is discussed using a hashtag, usually the tone of the discussion is quite positive. Even hashtag #trump or #putin didn't receive too many negative tweets. Looks like hashtags might be used slightly more in positive context than negative. If you take a look at responses to somebodys tweets, for instance Trump, then you will find far more negative comment ratios than when inspecting a hashtag.

![putin_cloud](https://user-images.githubusercontent.com/7347109/32112071-f0d6b364-bb44-11e7-8d12-8f4790db4987.png)

**Word cloud for #putin**

![trump_cloud](https://user-images.githubusercontent.com/7347109/32112069-ef32f37e-bb44-11e7-880c-4e1695e0de1c.png)

**Word cloud for #trump**

![trumpputinresults](https://user-images.githubusercontent.com/7347109/32112052-e54132b8-bb44-11e7-90c1-42f588bd6600.png)

**Bar chart showing sentiment classification for #trump and #putin**

#### Spain and Catalonia

The discussion around Spain and Catalonia is very well visible especially with the word clouds. The sentiment of the tweets between Spain and Catalonia were surprisingly similar.

![spain_cloud](https://user-images.githubusercontent.com/7347109/32104803-98cdd840-baeb-11e7-94a1-a56b743c16d1.png)

**Word cloud for Spain**

![catalonia_cloud](https://user-images.githubusercontent.com/7347109/32104805-9a871750-baeb-11e7-8707-ac4e72c1ba80.png)

**Word cloud for Catalonia**

![spaincataloniaresults](https://user-images.githubusercontent.com/7347109/32111853-67ffb96e-bb44-11e7-8f07-b903ecfbb8ca.png)

**Sentiment classification for #spain and #catalonia**

## Sources

Ibrahim Naji. (22.9.2012). Twitter Sentiment Analysis Training Corpus (Dataset). Retrieved from http://thinknook.com/twitter-sentiment-analysis-training-corpus-dataset-2012-09-22/.