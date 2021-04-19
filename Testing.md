Unit, integration, and acceptance tests used in our project are outlined below.

# Unit and integration tests
## Unit tests
* `apps`/`data_analysis`/`test`/[`data_analysis_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/data_analysis/test/data_analysis_test.exs)
    * Unit test for sentiment analyzer to analyze text with a `"positive sentiment"`
    * Unit test for sentiment analyzer to analyze text with a `"neutral sentiment"`
    * Unit test for sentiment analyzer to analyze text with a `"negative sentiment"`

* `apps`/`covid_daily_tweets`/`test`/[`covid_daily_tweets_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/covid_daily_tweets/test/covid_daily_tweets_test.exs)
    * Unit test to check that the parser `"parses Twitter-provided timestamp correctly"`
    * Unit test to check that the function successfully `"gets most common hashtags"`
    * Unit test to check that the function successfully `"sorts tweets by most retweeted"`

* `apps`/`data`/`test`/[`data_tweet_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/data/test/data_tweet_test.exs)
    * Unit test to successfully `"insert and retrieve a tweet"` in the database
    * Unit test to check for `"error on inserting tweet with missing data"` in the database
    * Unit test to check for `"error on inserting tweet with invalid bad sentiment"`
    * Unit test to check for `"error on inserting tweet with invalid good sentiment"`

* `apps`/`data`/`test`/[`data_daily_count_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/data/test/data_daily_count_test.exs)
    * Unit test to successfully `"insert and retrieve a covid tweet daily count"` in the database
    * Unit test to check for `"error on inserting a duplicate daily count"` in the database
    * Unit test to check for `"error on inserting daily count with missing data"` in the database
    * Unit test to check for `"error on inserting daily count with invalid label"` in the database
    * Unit test to check for `"error on inserting daily count less than zero"` in the database

## Integration tests

* `apps`/`covid_vaccines`/`test`/[`covid_vaccines_text.exs`](https://github.com/ivanegam/5828_Project/blob/test_mocks/apps/covid_vaccines/test/covid_vaccines_test.exs)
    * A test mock for the remote CSV reader that checks whether `"process_covid_vaccines processes the values"` from the Our World in Data dataset (live implementation of the remote CSV reader in [`covid_vaccines.exs`](https://github.com/ivanegam/5828_Project/blob/test_mocks/apps/covid_vaccines/lib/covid_vaccines.ex))

* `apps`/`covid_daily_tweets`/`test`/[`covid_daily_tweets_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/covid_daily_tweets/test/covid_daily_tweets_test.exs)
    * A test mock for the ExTwitter client that checks whether `"process_tweet_data processes the values"` from the Twitter API (live implementation of ExTwitter in [`covid_daily_tweets.ex`](https://github.com/ivanegam/5828_Project/blob/main/apps/covid_daily_tweets/lib/covid_daily_tweets.ex))

* `apps`/`covid_cases`/`test`/[`covid_cases_test.exs`](https://github.com/ivanegam/5828_Project/blob/test_mocks/apps/covid_cases/test/covid_cases_test.exs)
    * A test mock for the HTTP client that checks whether `"process_covid_cases processes the values"` from the Data.CDC.gov API (live implementation of the HTTP client in [`covid_cases.ex`](https://github.com/ivanegam/5828_Project/blob/test_mocks/apps/covid_cases/lib/covid_cases.ex))

* `apps`/`data`/`test`/[`data_daily_count_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/data/test/data_daily_count_test.exs)
    * Integration test to successfully retrieve real COVID-19 vaccine data and `"insert real COVID-19 vaccine data"` in the database
    * Integration test to successfully retrieve real COVID-19 case data and `"insert real COVID-19 case data"` in the database

**All unit and integration tests can be invoked from the application's root folder with**

``` mix test```

## Acceptance tests
* `apps`/`covid_tweets_web`/`test`/`covid_tweets_web`/`acceptance`/[`acceptance_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/covid_tweets_web/test/covid_tweets_web/acceptance/acceptance_test.exs)
    * A suite of 8 tests that check for the proper loading of the homepage, the buttons used on the website, etc.

To run acceptance tests:
1. [Download the latest ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/) and start it. **Important:** The ChromeDriver version must match the version of Chrome installed on your system. Update Chrome on the local system if necessary.

2. All acceptance tests can be invoked from the application's root folder with

```mix test.acceptance```