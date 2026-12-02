# /boot 용량 부족
커널 업데이트를 할 경우에  
/boot 이하의 용량이 부족할 경우  

```
rpm -q kernel-core; uname -r
```

해서 kernel 버전을 찾는다. 이 중에서 낮은 버전을 지워준다.    
```
 sudo dnf remove -y kernel-core-<old-ver> kernel-modules-<old-ver> kernel-modules-core-<old-ver>
 ```

예

```
sudo dnf remove kernel-core-0:6.18.9-200.fc43.x86_64 kernel-modules-0:6.18.9-200.fc43.x86_64 kernel-modules-core-0:6.18.9-200.fc43.x86_64
```

`df -h` 로 용량 다시 확인한다. 

 