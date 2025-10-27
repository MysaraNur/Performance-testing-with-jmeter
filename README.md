
## Performance-test-with-jmeter

This project is designed to perform performance testing on a set of APIs using Apache JMeter. The test simulates different load levels, with the number of threads set to 100, 200, 300, 400, and 500 to measure the response times, throughput, and other performance metrics.

# Prerequisites
Before you begin, ensure you have the following:
- Apache JMeter: Download from here(https://jmeter.apache.org/download_jmeter.cgi)
- Java (Java 8 or higher): Required to run JMeter.

Verify your Java installation by running:

```bash
java -version
```
# Setup
# 1. Clone this repository to your local machine:
```bash
git clone https://github.com/MysaraNur/Performance-testing-with-jmeter
```
# 2. Prepare the CSV Data File
- The CSV file provides user data (username, password, etc.) for testing.
- Ensure that the CSV file contains the required fields corresponding to the API you're testing.
# 3. Configure JMeter Test Plan
- Open JMeter and create a Test Plan for API performance testing.
- Add a Thread Group to simulate user traffic.
# 4. Thread Group Setup
- Number of Threads (users): Set to 100, 200, 300, 400, 500 (to simulate different load levels).
- Ramp-Up Period: Set the ramp-up period to a reasonable value, e.g., 10 seconds (to gradually add users).
- Loop Count: Set to 1 or Infinite (for continuous testing).
- Action on Error: Choose Continue or Stop Test based on how you want the test to behave after a sampler error.
# 5. HTTP Requests for Restful Booker API
For each API endpoint of the Restful Booker API, you'll use HTTP Request Samplers in JMeter:
1. Login Request (POST):
- URL: https://restful-booker.herokuapp.com/auth
-Body Data:
```javascript
{
  "username": "admin",
  "password": "password123"
}
```
2. Create Booking (POST):
- URL: https://restful-booker.herokuapp.com/booking
-Body Data:
```javascript 
{
  "firstname": "Jim",
  "lastname": "Brown",
  "totalprice": 111,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2023-01-01",
    "checkout": "2023-01-01"
  },
  "additionalneeds": "Breakfast"
}
```
3. Get Booking (GET):
- URL:  https://restful-booker.herokuapp.com/booking/:id
4. Update Booking (PUT):
- URL: https://restful-booker.herokuapp.com/booking/:id
- Body Data (Example):
```javascript
{
  "firstname": "James",
  "lastname": "Brown",
  "totalprice": 111,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2018-01-01",
    "checkout": "2019-01-01"
  },
  "additionalneeds": "Breakfast"
}
```
# 6. Add HTTP Header Manager
- HTTP Header Manager is used to add necessary headers ( Content-Type: application/json) to each request.
Example headers:
- Content-Type: application/json
- Accept: application/json
# 7. Use JSON Extractor
To extract data from responses (like Booking ID or Token), use the JSON Extractor post-processor.
For extracting Booking ID:
- JSON Path Expression: $.bookingid
- Variable Name: bookingid
# 8. Listeners
Add listeners to collect and visualize the results:
- View Results Tree
- Summary Report
- Response Time Graph
- Aggregate Report
# 9. Run the Test
- Start the test by clicking the Start button in JMeter.
- Monitor real-time results in the listeners.
# Performance Testing Strategies
- Load Testing: Simulate normal usage to determine how many users your application can handle.
- Stress Testing: Push the system beyond its limits (e.g., 500 threads) to evaluate its behavior under heavy load.
- Spike Testing: Sudden bursts of traffic to test how your system handles spikes in requests.
# Performance Metrics
- Response Time: Measures how long it takes for the system to respond to a request.
- Throughput: The number of requests handled per unit of time (e.g., requests per second).
- Error Rate: Percentage of failed requests out of the total.
- Concurrency: The number of simultaneous users or threads running during the test.
# Example Metrics:
- Response Time: 200ms average
- Throughput: 50 requests/second
- Error Rate: 0%
# Analyzing Results
1. View Results Tree: See detailed responses for each HTTP request.
2. Summary Report: Check the overall summary of the performance tests.
3. Aggregate Report: Aggregated metrics like average response time, throughput, and error rates.
# Common Issues & Troubleshooting
- High Response Time: May indicate a bottleneck on the server or network. Check server logs.
- Error Rate: Inspect failed requests to identify errors such as timeouts, 5xx server errors, or broken endpoints.


## Report

![performance testing report  Screenshot](https://drive.google.com/drive/folders/1796NThQNhvX0itjRQ5IIA_PCeQn2g18F)

"# Performance-testing-with-jmeter" 
