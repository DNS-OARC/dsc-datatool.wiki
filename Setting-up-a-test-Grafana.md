This wiki describes how to set up Grafana and InfluxDB, feed DSC XML data to it and get your own site like [this test site](https://dev.dns-oarc.net/dsc-grafana2/dashboard/db/dsc) up and running.

If you installed it before any of the following updates you should update the cloned repository.

```sh
cd $HOME/dsc-datatool
git pull
```

# InfluxDB, Downsampling and Data Retention

This subject will not be covered here, please refer to InfluxDB documentation in order to set it up in the way you want it.

# Installation

For the instructions of this wiki the base Linux distributions used will be Debian Jessie, other distributions should work also as long as all dependencies are installed.

When you have a Debian Jessie up and running do the following to setup all repositories needed:

```
sudo apt-get install -y apt-transport-https

wget -O - https://repos.influxdata.com/influxdb.key | sudo apt-key add -
echo "deb https://repos.influxdata.com/debian jessie stable" | sudo tee /etc/apt/sources.list.d/influxdb.list

wget -O - https://packagecloud.io/gpg.key | sudo apt-key add -
echo "deb https://packagecloud.io/grafana/stable/debian/ jessie main" | sudo tee /etc/apt/sources.list.d/grafana.list

wget -O - https://jelu.github.io/package.gpg | sudo apt-key add -
echo "deb http://jelu.github.io/zonemaster/debian jessie main" | sudo tee /etc/apt/sources.list.d/jelu.github.io.zonemaster.list
```

Now we can update API and install both InfluxDB and Grafana:

```
sudo apt-get update
sudo apt-get install -y influxdb grafana
```

For some reason InfluxDB does not automatically start on installation and Grafana is disabled, so we fix that to make sure it automatically starts on next boot:

```
sudo service influxdb start
sudo systemctl daemon-reload
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
```

Dependencies for `dsc-datatool` needs to be installed also:

```
sudo apt-get install -y libcommon-sense-perl libyaml-tiny-perl libxml-libxml-simple-perl libmodule-find-perl libnetaddr-ip-perl libip-country-perl
```

# Grafana Pie Chart Panel

The DSC graphs uses an additional panel that is not included in the standard installation so we need to install it:

```
sudo grafana-cli plugins install grafana-piechart-panel
sudo service grafana-server stop
sudo service grafana-server start
```


