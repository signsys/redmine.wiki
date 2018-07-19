Ubuntu 저장소(repository) 변경하기

```
$ cd /etc/apt
$ sudo cp sources.list sources.list.bak
$ sudo vi sources.list
```

vi 바꾸기 명령어 사용하여 sources.list 파일의 repository 변경

```
:%s/kr.archive.ubuntu.com/ftp.daumkakao.com/g
:%s/security.ubuntu.com/ftp.daumkakao.com/g
:wq
```

ssh 설치

```
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install ssh (server와 client 동시 설치)
```

user 추가
```
$ sudo adduser sigadmin
```

sudo group에 추가
```
$ sudo usermod -aG sudo sigadmin
```