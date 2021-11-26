Quick example showing data from the response_time indexer.

Using dataset:

```
dataset response_time dns All:null ResponseTime:response_time;
```

Ran on a PCAP with some captured traffic, converted all XMLs to Influx using dsc-datatool as described in this wiki:

https://github.com/DNS-OARC/dsc-datatool/wiki/Setting-up-a-test-Grafana

Imported it into influx and made these graphs.