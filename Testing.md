In developing our project, we have designed several tests, outlined below. For functions handling external resources, we developed test mocks to avoid repeated calls to APIs and hosted CSV files.

* `apps`/`data`/`test`/[`data_tweet_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/data/test/data_tweet_test.exs)
    * Unit test to `"insert and retrieve a tweet"` in the database
    * Unit test to check for `"error on inserting tweet with missing data"` in the database

* `apps`/`data`/`test`/[`data_daily_count_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/data/test/data_daily_count_test.exs)
    * Unit test to `"insert and retrieve a covid tweet daily count"` in the database
    * Unit test to check for `"error on inserting a duplicate daily count"` in the database
    * Unit test to check for `"error on inserting daily count with missing data"` in the database
    * Unit test for check for `"error on inserting daily count with invalid label"` in the database
    * Unit test to check for `"error on inserting daily count less than zero"` in the database

* `apps`/`covid_cases`/`test`/[`covid_cases_test.exs`](https://github.com/ivanegam/5828_Project/blob/test_mocks/apps/covid_cases/test/covid_cases_test.exs)
    * A test mock for the HTTP client that checks whether `"process_covid_cases processes the values"` from the Data.CDC.gov API (live implementation of the HTTP client in [`covid_cases.ex`](https://github.com/ivanegam/5828_Project/blob/test_mocks/apps/covid_cases/lib/covid_cases.ex))

* `apps`/`covid_vaccines`/`test`/[`covid_vaccines_text.exs`](https://github.com/ivanegam/5828_Project/blob/test_mocks/apps/covid_vaccines/test/covid_vaccines_test.exs)
    * A test mock for the remote CSV fetcher that checks whether `"process_covid_vaccines processes the values"` from the Our World in Data dataset (live implementation of the remote CSV fetcher in [`covid_vaccines.exs`](https://github.com/ivanegam/5828_Project/blob/test_mocks/apps/covid_vaccines/lib/covid_vaccines.ex))

All tests can be invoked from the application's root folder:

``` mix test```

Currently, all the tests are passing. As we continue to develop the project, we will be adding further tests as appropriate.

## Acceptance Tests
* `apps`/`covid_tweets_web`/`test`/`covid_tweets_web`/`acceptance`/[`acceptance_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/covid_tweets_web/test/covid_tweets_web/acceptance/acceptance_test.exs)

To run acceptance tests:
1. [Download the latest ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/) and start it. **Important:** The ChromeDriver version must match the version of Chrome installed on your system. Update Chrome on the local system if necessary.
1. All acceptance tests can be invoked from application's root folder with `mix test.acceptance`.