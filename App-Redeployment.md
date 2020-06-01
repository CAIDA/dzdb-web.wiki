## SSH Guide

**SSH Configuration File**
<details><summary>Examples</summary>

***

**In terminal, create / edit ssh config file**
~~~
sudo nano ~/.ssh/config
~~~

**Add the following lines:** 
~~~
Host *.caida.org
  User USERNAME

Host *
  ForwardAgent yes

# CAIDA Gateway
Host limbogw
  Hostname limbonet-gw.caida.org
  User USERNAME

# dzdb gateway
Host dzdbgw
  ProxyCommand ssh -q limbogw nc -q0 10.250.111.3 22
  User dzdb

# dzdb web nodes
Host dzdb-web-prod
  ProxyCommand ssh -q dzdbgw nc -q0 10.240.101.10 22
  User dzdb
Host dzdb-web-dev
  ProxyCommand ssh -q dzdbgw nc -q0 10.240.102.10 22
  User dzdb
Host dzdb-web-test
  ProxyCommand ssh -q dzdbgw nc -q0 10.240.103.10 22
  User dzdb
~~~

</details>

**SSH Issues**
<details><summary>Can't login / asking for password</summary>

***

**Try the following:**

-Check to see if you are able to ssh into the dzdb gateway (dzdbgw) first

-Contact a **systems administrator** and check to see if your ssh key has been added/exists.

-Remove **old host key** on your machine then try to ssh in

~~~
ssh-keygen -f "/home/username/.ssh/known_hosts" -R "hostname"
~~~

> Removes all keys belonging to hostname from a known_hosts file. This option is useful to delete hashed hosts (see the -H option above).


</details>

**Service/VM/Code Mappings**

| Service | Endpoint | IP | Repo:Branch | Heat Stack |
|---------|----------|----|-------------|---------------|
| Gateway | N/A | `10.250.141.3` | N/A | [dzdb-gw](https://github.com/CAIDA/dzdb-deploy/blob/master/heat/dzdb-gw.heat.yaml) |
| Web | [dzdb.caida.org](http://dzdb.caida.org/) | `10.240.101.10` | dzdb-web:master | [dzdb-web](https://github.com/CAIDA/dzdb-deploy/blob/master/heat/dzdb-app-web.heat.yaml) |
| Web | [dev.dzdb.caida.org](http://dev.dzdb.caida.org/) | `10.240.102.10` | dzdb-web:master | [dzdb-web](https://github.com/CAIDA/dzdb-deploy/blob/master/heat/dzdb-app-web.heat.yaml) |
| Web | [test.dzdb.caida.org](http://test.dzdb.caida.org/)  | `10.240.103.10` | dzdb-web:master | [dzdb-web](https://github.com/CAIDA/dzdb-deploy/blob/master/heat/dzdb-app-web.heat.yaml) |

## **Puppet - Automated App Redeployment**
A puppet agent polls for a change in the dzdb-web repository every 5 minutes when it detects a change to the respective branch, it will then redeploy the application.

## **Bash Script - Manual App Redeployment**

### **app-redeploy.sh script**
A script that redeploys the application. (_make docker_ --> _docker-compose up_)

### Run this script to manually redeploy the application: 
~~~
app-redeploy.sh dzdb-web [dev/test/prod]
~~~

### Examples

For use on **dzdb web's dev** node: 
~~~
app-redeploy.sh dzdb-web dev
~~~

For use on **dzdb web's test** node: 
~~~
app-redeploy.sh dzdb-web test
~~~

For use on **dzdb web's prod** node: 
~~~
app-redeploy.sh dzdb-web prod
~~~
