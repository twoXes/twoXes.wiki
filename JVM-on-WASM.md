> Unfortunately, Java runtimes and packages are typically larger than other languages, thereby incurring higher cold start latencies which might be sub-optimal for user facing code.

> I've found that the total size of your deployment can make a big difference in the Java Cold Start execution time. Going from a 50mb deployment zip to a 15mb zip can make a big difference. [source](https://www.petefreitag.com/item/930.cfm)

- [GCP Cpu boost](https://cloud.google.com/blog/products/serverless/announcing-startup-cpu-boost-for-cloud-run--cloud-functions) improving cold start - 30-50% faster on certain Java applications like [this one](https://github.com/spring-petclinic/spring-petclinic-rest)