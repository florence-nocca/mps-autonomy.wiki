## Retrieving Twitter accounts from a pre-existing database
To retrieve Members of Parliament's Twitter handles, we use the EveryPolitician project, which offers data on almost every MPs in the world. The data is freely available on their [website](http://everypolitician.org/) and on their [Github page](https://github.com/everypolitician).

For each country included in our analysis, we download a database in JSON format from which we create a CSV file containing basic data on each MP in the current legislature (name, gender, age, parliamentary group, constituency, Twitter handle). See [`retrieve_mps.py`](https://github.com/florence-nocca/mps-autonomy/blob/master/retrieve-tweets/retrieve_mps.py) for an example with the Italian case (17th Legislature).

## Checking the validity of each Twitter account
Then we check each Twitter account to ensure it is the one currently used by each MP. 

* [`url_exists.sh`](https://github.com/florence-nocca/mps-autonomy/blob/master/retrieve-tweets/url_exists.sh)

Using `bash`, we test the validity of each Twitter url by sending a request with the `curl` command. According to the server's answer, the program then display for each url a message of success or failure.

* [`url_opener.sh`](https://github.com/florence-nocca/mps-autonomy/blob/master/retrieve-tweets/url_opener.sh)

Still using `bash`, we then open our urls five by five (using the `cat` command as a trick to pause the program every five accounts and to resume it by ending the `cat` command) and check them manually.

## Retrieving tweets using the Twitter API
To retrieve tweets, we use the [rtweet package](https://github.com/mkearney/rtweet) which functions with the `R` language. We write the tweets in an unique csv file for each country and regularly update our database to include the latest tweets of each MP: [`retrieve_tweets.r`](https://github.com/florence-nocca/mps-autonomy/blob/master/retrieve-tweets/retrieve_tweets.r). We also retrieve parties' tweets in a similar fashion (for each party included in the analysis, we only took the official Twitter account of the national organization). 