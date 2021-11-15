# HTTP Status Code

HTTP status code are used to report success, errors, or other information such as redirect.

An abstraction for these codes is available inside the `HTTP` namespace: an `enum` is used to represent almost every HTTP status code by
its name.

The `toStatusCode` function can be used to convert an unsigned integer to the corresponding status code, given that the passed number relates to a known status code.

Example usage:
```cpp
#include <iostream>
#include "http/status.hpp"

HTTP::StatusCode codeByEnum = HTTP::BAD_REQUEST;
HTTP::StatusCode codeByInteger = HTTP::toStatusCode(400);

std::cout << std::boolalpha << (codeByEnum == codeByInteger) << std::endl;
```
This code will output `true` because these two status codes, although obtained differently, are the same.