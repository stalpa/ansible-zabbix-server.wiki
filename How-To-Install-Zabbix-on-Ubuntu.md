#https://www.percona.com/doc/percona-server/LATEST/installation/apt_repo.html

Installing Percona Server from Percona apt repository
1. Fetch the repository packages from Percona web:
> wget https://repo.percona.com/apt/percona-release_0.1-4.xenial_all.deb

2. Install the downloaded package with dpkg. To do that, run the following commands as root or with sudo:
> dpkg -i percona-release_0.1-4.xenial_all.deb

Once you install this package the Percona repositories should be added. You can check the repository setup in the /etc/apt/sources.list.d/percona-release.list

3. Remember to update the local cache:
> sudo apt-get update

4. After that you can install the server package:
> sudo apt-get install percona-server-server-5.7

#https://www.zabbix.com/documentation/3.2/manual/installation/install_from_packages/repository_installation

