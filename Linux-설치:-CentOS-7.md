설치 화면이 안나오고 검은 화면만 보이는 경우  
~~~
-> choose troubleshooting 선택  
-> Install CentOS 7 in basic graphics mode 선택  
~~~
IP변경
~~~
sudo vi /etc/sysconfig/network-scripts/ifcfg-ens33
sudo service network restart
~~~
방화벽 열기
~~~
$ sudo firewall-cmd --permanent --zone=public --add-port=3000/tcp
$ sudo firewall-cmd --reload
~~~
