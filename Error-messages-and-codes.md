# Below is a list of error messages and codes you may run across while using the utilities API.


***

## Errors
| Code| Message                      |  Details                                                               |
| ----|:----------------------------:| ----------------------------------------------------------------------:|
| 200 | response                     |  Successful request                                                    |
| 404 | are you blind? read the docs |  That endpoint doesn't exist or you've misspelt it                     | 
| 405 | you suck kys                 |  That endpoint only accepts a type of request (`POST`, `GET`, `DELETE`, etc) |
| 401 | dead token momento?          |  The account token you passed was invalid/dead                         |
| 403 | locked token momento?        |  The account token you passed was locked (phone &or email)             |
| 403 | ratelimited [...]            |  Either discord is ratelimiting one of our proxies or you have hit your ratelimit for our API |
| 500 | error                        |  An error occurred on our servers, - nothing to do with you - and has been raised to staff |

adding more as needed
