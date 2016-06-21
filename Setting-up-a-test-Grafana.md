This wiki describes how to set up a test Graphite/Grafana instance and feed DSC XML data to it and was what I did to get [this test site](https://dev.dns-oarc.net/dsc-grafana/dashboard/db/dsc) up and running.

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
  hopsoft/graphite-statsd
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
- Download the dashboard JSON file [here](https://github.com/DNS-OARC/dsc-datatool/blob/develop/contrib/test-site/dsc-grafana-dashboard.json)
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
sudo apt-get install -y git libmodule-file-perl libxml-libxml-simple-perl libyaml-tiny-perl libcommon-sense-perl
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