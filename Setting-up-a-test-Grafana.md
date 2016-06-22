This wiki describes how to set up a test Graphite/Grafana instance and feed DSC XML data to it and was what I did to get [this test site](https://dev.dns-oarc.net/dsc-grafana/dashboard/db/dsc) up and running.

### **UPDATE 2016-06-22**

Added change to [[Graphite configuration|Setting up a test Grafana#configure-graphite]] so that retention works, if you already have this running you would need to recreate the Graphite instance and redo step [[Graphite|Setting up a test Grafana#graphite]] and [[Configure Graphite|Setting up a test Grafana#configure-graphite]].

```
docker stop graphite
docker rm graphite
```

The [[dashboard|Setting up a test Grafana#grafana-dashboard]] has been updated w.r.t. Graphite configuration, you can delete the old and import the new or reimport the new and overwrite the old.

# Create a VM

The test site runs in a Ubuntu 14.04 VM because it houses a few docker containers so go ahead and create a VM for this.

# Docker

Install Docker and add yourself to the `docker` group to manage the instances, you need to logout and login again to get the group.

```
sudo apt-get install -y docker.io
sudo adduser $USER docker
exit
ssh $VM_IP
```

# Graphite

Create a docker container for Graphite, this uses the container from [hopsoft](https://hub.docker.com/r/hopsoft/graphite-statsd/) but other Graphite docker containers could be used as long as they expose the Carbon port 2003.

```
docker run -d \
  --name graphite \
  --restart=always \
  -p 80:80 \
  -p 2003-2004:2003-2004 \
  -p 2023-2024:2023-2024 \
  -p 8125:8125/udp \
  -p 8126:8126 \
  $HOME/graphite-conf:/opt/graphite/conf \
  hopsoft/graphite-statsd
```

# Configure Graphite

Graphite's default configuration has the 6 first hours on a 10 second granularity and DSC default configuration is per minute. This will create problems with missing data points and Graphite's default retention does not work so we need to remove the first storage settings and this must be done before any data has been written.

```
docker stop graphite
sudo sed -i -e 's%10s:6h,1min:6d,10min:1800d%1min:6d,10min:1800d%' $HOME/graphite-conf/storage-schemas.conf
docker start graphite
```

# Grafana

This uses the official [Grafana docker container](https://hub.docker.com/r/grafana/grafana/), like with Graphite others containers could be used.

```
docker run -d \
  --name grafana \
  --restart=always \
  -p 3000:3000 \
  grafana/grafana
```

# Grafana Data Source

Log in to Grafana at `http://$VM_IP:3000/`, the default administrator and password is `admin/admin`.

Now create a Data Source with the following settings:
- Name: graphite
- Default: yes
- Type: Graphite
- Url: http://$VM_IP:80/
- Access: proxy
- Basic Auth: no
- With Credentials: no

`Save & Test` and check that it is working.

# Grafana Dashboard

As a starting dashboard you can use the one that is in the `contrib/test-site`, to import it into Grafana do the following:
- Download the dashboard JSON file [here](https://github.com/DNS-OARC/dsc-datatool/raw/develop/contrib/test-site/dsc-grafana-dashboard.json)
- Press `Home` at the top left next to the Grafana logo
- In the dialog that opens, press `Import` button at the bottom
- Browse and select the JSON file you downloaded
- Press the save icon top left or press CTRL+S so actually save the dashboard

# Transfer DSC XML data

Now you need to feed the DSC XML data to the VM somehow, this set is up to you but for the following parts to work without modification the DSC XML files should end up in a directory called `in` located in the home directory of the user running the scripts.

If you are `rsync`/`ssh`/`cp`-ing the files to the VM it is also recommended that you put them in another directory (example `new`) and then do an atomic move on the files to `in` so that there is no chance of the importing scripts to run while your transferring the files.

# Install `dsc-datatool`

First we need a couple of dependencies.

```
sudo apt-get install -y git libmodule-find-perl libxml-libxml-simple-perl libyaml-tiny-perl libcommon-sense-perl
```

Then we clone the `dsc-datatool` repository.

```
git clone https://github.com/DNS-OARC/dsc-datatool.git
```

# Cron Job || Manually Import

You can now use the contributed script `load.sh` in a cron job to import the data every minute.

```
crontab -e
```

Add the following cron job.

```
* * * * * $HOME/dsc-datatool/contrib/test-site/load.sh
```

Or you can run the script yourself, this will show you what it does.

```
bash -x $HOME/dsc-datatool/contrib/test-site/load.sh
```

# View the Dashboard

You should now have data in your dashboard at `http://$VM_IP:3000/dashboard/db/dsc`.

Enjoy!

# Explaining the `dsc-datatool` in `load.sh`

If we look in `load.sh` you can see:
```
... dsc-datatool \
--dataset pcap_stats,transport_vs_qtype,rcode,qtype,edns_bufsiz \
--output ";Carbon;prefix=dsc;host=localhost;port=2003" \
--server oarc \
--node oarc \
--xml $file ...
```

`--dataset` will limit the data imported into Graphite to the ones that exist in the Grafana dashboard, you can add more dataset to import or remove the option completely to import everything. **NOTE** that importing everything will eat A LOT of disk since some of the dataset are not optimized for time-based storage _yet_. The [Transformers](https://github.com/DNS-OARC/dsc-datatool/tree/develop/lib/App/DSC/DataTool/Transformer) are coming to solve that.

`--output` configures the Carbon output, the options are a bit self explaining, it will prefix the metric path with `dsc` (required for the contributed dashboard) and send it to the Carbon daemon at `localhost`:`2003`.

`--server` this sets the server from where the data came from, to use the contributed dashboard this must be set to `oarc`.

`--node` this sets the node from where the data came from, to use the contributed dashboard this must be set to `oarc`.

`--xml` points to the DSC XML data file to import.

See `perl -Idsc-datatool/lib dsc-datatool/bin/dsc-datatool -m` for more information.