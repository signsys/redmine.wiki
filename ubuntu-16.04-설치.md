Ubuntu 저장소(repository) 변경하기

    cd /etc/apt
    sudo cp sources.list sources.list.bak
    sudo vi sources.list


vi 바꾸기 명령어

    :%s/kr.archive.ubuntu.com/ftp.daumkakao.com/g
    :%s/security.ubuntu.com/ftp.daumkakao.com/g
    :wq


ssh 설치

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install ssh (server와 client 동시 설치)