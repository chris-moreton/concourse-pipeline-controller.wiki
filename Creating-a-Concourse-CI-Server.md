# Creating a Concourse CI/CredHub Server

We created the Netsensia CI server using [Control Tower](https://github.com/EngineerBetter/control-tower)

```
AWS_ACCESS_KEY_ID=<id> AWS_SECRET_ACCESS_KEY=<secret> control-tower deploy --iaas aws --worker-size medium --region eu-west-2 --domain concourse.wonderpath.com --github-auth-client-id <id> --github-auth-client-secret <secret> netsensia-concourse
```

```
sudo rm /etc/resolv.conf
sudo ln -s ../run/resolvconf/resolv.conf /etc/resolv.conf
sudo resolvconf -u
sudo apt install resolvconf
sudo vi /etc/resolvconf/resolv.conf.d/head

# Make edits to /etc/resolvconf/resolv.conf.d/head.
nameserver 8.8.4.4
nameserver 8.8.8.8

sudo service resolvconf restart
```

Then reboot.
