Quick example showing data from the response_time indexer.

![](https://gist.github.com/jelu/5d5f0587006002278585e0185c3c3397/raw/e674eed7a15611012fdf01855edc61f81cae5067/Screenshot%2520from%25202021-11-26%252009-56-25.png)

Using dataset:

```
dataset response_time dns All:null ResponseTime:response_time;
```

Ran on a PCAP with some captured traffic, converted all XMLs to Influx using dsc-datatool as described in this wiki:

https://github.com/DNS-OARC/dsc-datatool/wiki/Setting-up-a-test-Grafana

Imported it into influx and made these graphs.