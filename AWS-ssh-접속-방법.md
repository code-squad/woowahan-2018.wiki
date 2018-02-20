# 인스턴스 리스트 

```
woowa-was : public-IP  13.125.32.66
woowa-nat : public-IP  13.125.139.29
woowa-db  : private-IP 10.100.20.215
```

## 접속 방법 
### woowa-was
```
ssh -i woowa-pem ubuntu@13.125.32.66
```
### woowa-nat
```
ssh -A -i woowa-pem ubuntu@13.125.139.29
```

### woowa-db
```
ssh-add -K woowa.pem 으로 키 등록 (한번만 하면 됨) 
woowa-nat 접속 후 
ssh 10.100.20.215
```

