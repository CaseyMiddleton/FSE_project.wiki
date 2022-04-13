Testing is done through Pytest. This will be used to unit test all of the functionality of our python code. To learn more about pytest or to get help installing it so you can run pytest tests, visit https://docs.pytest.org/en/7.1.x/getting-started.html.

**Tests invoked:**

Sample test: Just tests a basic sample function to ensure that our pytest and automatic GitHub Actions are working correctly

`test_auth()`: tests the authorization function to ensure a string is returned for the Twitter API Bearer Token

`test_write_query()`: ensures the query function returns the expected query for a one-term and two-term request

`test_connect_to_endpoint()`: ensures that connecting to the Twitter API returns a json file, by proxy of `json.dump()` returning a string

All tests are currently passing, but we anticipate that the `test_auth()` will be especially helpful once we try to hide our API key in Heroku!