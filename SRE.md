Service Level Indicator = A quantifiable measure of service reliability. 

Service Level Objectives = Set a reliability target for an SLI.
* SLOs should capture the performance and availability levels that, if barely met, would keep the typical customer of a service happy. 
* SLOs imply an acceptable level of unreliability. This is a budget that can be allocated. 
* Evaluate SLO target performance over a set window (example 28 days) (example 99.95% successful in previous 28 days)

Four Golden Signals 
* Latency - amount of time services take to respond to a request.
  * define a benchmark for good latency rates. 
  * monitor latency of successful vs failed requests.
* Traffic - amount of demand for services from end users. 
* Errors - rate of failed requests. 
* Saturation - extent to which system resources are being used at any point. 

Downtime 

| Availability | Downtime per year | Downtime per quarter | Downtime per month | Downtime per week | Downtime per day | 
|    ---       |        ---        |        ---           |        ---         |        ---        |       ---        | 
|    99.9%     |      8.77 hours   |     2.19 hours       |    43.83 minutes   |   10.08 minutes   |    1.44 minutes  |	
|    99.95%    |	 4.38 hours	   |     65.7 minutes     |    21.92 minutes   |      5.04 minutes |    43.20 seconds |
|    99.99%    |	52.60 minutes  |   	13.15 minutes     |    4.38 minutes	   |    1.01 minutes   | 	8.64 seconds  | 


# SLI

Make sure that your SLIs have an event, a success criterion, and specify where and how you record success or failure.

SLI = (good events / valid events) * 100 

Availability 
---

Availability SLI = the proportion of valid requests served successfully. 
  * which of the requests this system serves are valid for the sli 
  * what makes a successful response? 

A commonly used signifier of success or failure is the status code of an HTTP response. 

The Availability of a VM could be defined as the proportion of minutes it was booted and accessible via ssh.

Latency
--- 

Latency SLI = the proportion of valid requests served faster than a threshold.
  * which of the requests this system serves are valid for the SLI.  
  * when does the timer measuring request latency start and stop.

> It can be useful to have multiple thresholds with different SLOs...because the translation of percieved latency to unhappiness is an S-curve rather than a binary. 

Other Latencys
* batch processing latency
* data processing latency 

# Prometheus 

Metrics Types:
* Gauges - a value that goes up and down, usually known from another source beforehand
  * have increment and decrement methods, add/subtract methods 
* Counters - cumulative count over time, only go up never down (except for counter resets which restart at 0)
  * no methods to decrease value or set an absolute value; only increment (by 1) or add (to increment by numbers other than 1 such as fractions or integers)
  * `rate()`, `irate()`, `increase()` - functions are what you wrap a counter around to see the rate of increase during a specfic time  window
  * any decrease in a counter is treated as a reset 
* Summaries - demonstrate a distribution (you set the quantiles )
* Histograms -also track the distribution of numeric values but instead of preconfigured quantiles - outputs range buckets 
  * created by setting the upper bucket limit of the ranges (because all ranges start at zero the lower limit is always zero for each bucket)
  * `histogram_quantile()` - example `histogram_quantile(0.9, rate(http_request_duration_seconds_bucket[5m]))`
Selectors: 
* Instant Vector Selectors - one sample for each time series all aligned at the same instant in time 
  * staleness markers only for instanct vector selectors  
  * 5 minute lookback delta (from chosen timestamp)
  * can offset - timeshift a selector
* Range Vector Selectors - [1m]
  * cannnot graph - needs to be fed into a function that condenses it back to an instance vector (example - rate)
  * can offset 

Label Matchers:  
* equality matcher = 
* Inequality matcher !=
* Regex matcher =~
* Negative Regex matcher !~ 

Default Scrape Metrics: 
* Up - prometheus was able to scrape the target successfully: 1, not able to scrape the target: 0  
  * useful to see if prometheus is scraping all your targets, which is also a very basic health alert 
* scrape_duration_seconds
* scrape_samples_scraped
* scrape_series_added - number of time series added during scrape that were not present in a previos scrape of target (this can identify churn of time series which is expensive)

## PromQL

Calculate Average Latencies cheaply: 
* rate(http_request_duration_seconds_sum)[5m]
* rate(http_request_duration_seconds_count)[5m]
* sum by (path, method) (rate(http_request_duration_seconds_sum[5m]))
* sum by (path, method) (rate(http_request_duration_seconds_count[5m]))


# GCP Metrics 

Free Infrastructure Metrics
* [Certificate Manager](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-certificatemanager)
* [CloudKMS](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-cloudkms)
* [CloudTrace](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-cloudtrace)
* [Compute](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-compute)
* [GKE](https://cloud.google.com/monitoring/api/metrics_kubernetes#kubernetes-kubernetes)
* [DNS](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-dns)
* [Iam](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-iam)
* [LoadBalancing](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-loadbalancing)
* [Logging](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-logging)
* [Cloud Monitoring](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-monitoring)
* [Networking](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-networking)
* [Cloud Armor](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-networksecurity)
* [Cloud Router](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-router)
* [Cloud Run](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-run)
* [Cloud Storage](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-storage)
* [VPC](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-vpc%20access)
* [VPN](https://cloud.google.com/monitoring/api/metrics_gcp#gcp-vpn)


