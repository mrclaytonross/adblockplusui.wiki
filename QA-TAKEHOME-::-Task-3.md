The following is a rough outline of testing for Task 3:

Test 2xx status code
If the server returns 2xx status code:
assert 2xx status code is received
hit the endpoint to review that timestamp matches todays date. Where the date is anchored is crucial.

Test 3xx status code 
If the server returns 3xx
assert 3xx is received
assert that the request is sent again after 1 minute

Test 3xx status code
If the server returns 3xx 
assert 3xx is received and the count is no more than x+1 where x is the previous count
assert that the request is sent again

(tests for 3xx and 5xx status code should be atomic for future scaling)  

Test 5xx status code 
If the server returns 3xx
assert 3xx is received
assert that the request is sent again after 1 minute

Test 5xx status code
If the server returns 3xx 
assert 3xx is received and the count is no more than x+1 where x is the previous count
assert that the request is sent again

Test 4xx status code
If the server returns 4xx
assert 4xx is received
assert both timestamp and ID are deleted


Outstanding concerns:
   - testing for a repeated 4xx call may be challenging as we delete the id and the timestamp. I might use a tool to monitor these calls. 
   - consideration for date time of server for time parity
   - need to force each status code from server
   - "Keep in mind that the extension is only active when the browser is opened." Admittedly, I'm not yet sure how this comes into play. Perhaps it's something that doesn't require testing. 


