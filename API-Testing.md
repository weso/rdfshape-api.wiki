# Unit tests with Munit

The API comes with some built-in unit tests written with [munit](https://scalameta.org/munit/). These are used internally for basic testing.

You can run the tests by running `sbt test` or simply `test` from the SBT shell.

# Integration tests and other

You may use any specific software to test the inner workings of the API and see if they fit your needs. We strongly suggest using one of these:
- [_curl_](https://curl.se/) (CLI)
- [_Postman_](https://www.postman.com/) (GUI)