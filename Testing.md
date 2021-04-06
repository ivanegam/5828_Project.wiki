In developing our project, we have developed several tests, outlined below. For functions handling external resources, we developed test mocks to avoid repeated calls to APIs and hosted CSV files.

* `apps`/`data`/`test`/[`data_tweet_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/covid_daily_tweets/test/covid_daily_tweets_test.exs)
    * Unit test to `"insert and retrieve a tweet"` in the database
    * Unit test to check for `"error on inserting tweet with missing data"` in the database

* `apps`/`data`/`test`/[`data_daily_count_test.exs`](https://github.com/ivanegam/5828_Project/blob/main/apps/data/test/data_daily_count_test.exs)
    * Unit test to `"insert and retrieve a covid tweet daily count"` in the database
    * Unit test to check for `"error on inserting a duplicate daily count"` in the database
    * Unit test for check for `"error on inserting daily count with missing data"` in the database
    * Unit test for check for `"error on inserting daily count with invalid label"` in the database
    * Unit test to check for `"error on inserting daily count less than zero"` in the database

* `apps`/`covid_vaccines`/`test`/[`covid_vaccines_text.exs`](https://github.com/ivanegam/5828_Project/blob/test_mocks/apps/covid_vaccines/test/covid_vaccines_test.exs)
    * A test mock for the HTTP client that tests whether `"process_covid_vaccines processes the values"`

* `apps`/`covid_cases`/`test`/[`covid_cases_test.exs`](https://github.com/ivanegam/5828_Project/blob/test_mocks/apps/covid_cases/test/covid_cases_test.exs)
    * A test mock for the remote CSV fetcher the test whether `"process_covid_cases processes the values"`

All tests can be invoking application's root folder:

``` mix test```

Currently, all the tests are passing. As we continue to develop the project, we will be adding further tests as appropriate.