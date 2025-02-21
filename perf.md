


```mermaid
---
title: Benchmark Performance Metrics
---

%%{init: {
  'theme': 'default',
  'themeVariables': {
    'primaryColor': '#0A0',
    'secondaryColor': '#00A',
    'tertiaryColor': '#A00'
  }
}}%%
barchart
    title Throughput Analysis (requests/s & tokens/s)
    direction TB
    axes
    10K-Req "10K Requests" : 1.98
    10K-Out "10K Output Tokens" : 419.82
    10K-Tot "10K Total Tokens" : 813.40
    50K-Req "50K Requests" : 1.67
    50K-Out "50K Output Tokens" : 367.10
    50K-Tot "50K Total Tokens" : 786.97

---
title TTFT Analysis (ms)
---
barchart
    title Time to First Token
    direction TB
    axes
    10K-Mean "10K Mean" : 20325.68
    10K-Med "10K Median" : 13598.18
    10K-P99 "10K P99" : 69689.96
    50K-Mean "50K Mean" : 33665.81
    50K-Med "50K Median" : 19450.75
    50K-P99 "50K P99" : 83842.15

---
title Latency Analysis (ms)
---
barchart
    title Inter-token Latency
    direction TB
    axes
    10K-Mean "10K Mean" : 151.35
    10K-Med "10K Median" : 103.77
    10K-P99 "10K P99" : 802.00
    50K-Mean "50K Mean" : 134.84
    50K-Med "50K Median" : 103.09
    50K-P99 "50K P99" : 839.14
```