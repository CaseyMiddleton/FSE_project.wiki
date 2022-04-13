TODO: In addition to creating these test cases, please update your wiki documentation to highlight what tests have been created, how they are invoked, and what the current status of your test cases are at the end of your iteration. For instance, how many tests are currently passing and how many require more work before they can pass.

Testing is done through Pytest. This will be used to unit test all of the functionality of our python code. To learn more about pytest or to get help installing it so you can run pytest tests, visit https://docs.pytest.org/en/7.1.x/getting-started.html.

**Tests invoked:**

Sample test: Just tests a basic sample function to ensure that our pytest and automatic GitHub Actions are working correctly

`test_auth()`: tests the authorization function to ensure a string is returned for the Twitter API Bearer Token

`test_write_query()`: ensures the query function returns the expected query for a one-term and two-term request

`test_connect_to_endpoint()`: ensures that connecting to the Twitter API returns a json file, by proxy of `json.dump()` returning a string