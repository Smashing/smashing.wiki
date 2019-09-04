## Overview

To leverage an existing code base or separate the dashboard from the data source using only an HTTP connection, it may be desirable to POST data to the widgets easily using PHP.

## Setup

1. Create a function library to allow POSTing data to the dashing widget.

[This GIST has a function library and an example Smashing job](https://gist.github.com/halfordfan/7dea9c3c3f2293ac0125c8d4987cc37e)

2. Edit the function library to insert the Smashing widget URL and the auth token.

3. Use PHP's `json_encode` function to turn an array or object into a JSON string.

4. Use the function library's `send_event()` function to POST data.

## Examples: 

* There will be some here soon.