**This wiki is due for an update with instructions for the new Python based dsc-datatool, stay tuned!**

***

I have build dsc-datatool in CentOS8 using the following instructions, and gave me a positive result in using dsc-datatool:

```
sudo dnf install perl-XML-Simple \
perl-YAML \
perl-NetAddr-IP  \
perl-App-cpanminus \
perl-Module-Find \
perl-LWP-Protocol-https
```

Found that not all dependencies comes with the packages (perhaps there are, but I didn't search for them further):  
`sudo cpanm --notest IP::Authority IP::Country::Fast common::sense YAML::Tiny XML::LibXML::Simple`

Now create the package and install them (the -I option didn't work for me, so I installed the App:DSC modules):
```
perl Makefile.PL
make
sudo make install
```