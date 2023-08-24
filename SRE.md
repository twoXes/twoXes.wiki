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
