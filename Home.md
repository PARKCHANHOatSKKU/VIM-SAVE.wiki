Welcome to the VIM-SAVE wiki!
#problem

1. 임베디드 보드에서의 ycm 실행 문제  (메모리가 부족한 경우, 컴파일 에러가 발생할 수 있다.)

*  swap파일을 생성한다.
```
$ grep -q "swapfile" /etc/fstab
```
파일이 없으면 다음과 같이 만들어 준다.
```
$ sudo fallocate -l 512M /swapfile 
$ sudo chmod 600 /swapfile 
$ sudo mkswap /swapfile 
$ sudo swapon /swapfile  
$ sudo echo '/swapfile none swap defaults 0 0' >> /etc/fstab
```

* 컴파일을 수행한다.  
```
cd ~/.vim/bundle/YouCompleteMe
./install.py
```