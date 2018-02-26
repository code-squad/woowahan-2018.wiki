# 인스턴스 리스트 

```
woowa-was : public-IP
woowa-nat : public-IP
woowa-db  : private-IP
```

## 접속 방법 
### woowa-was
```
ssh -i woowa-pem ubuntu@{woowa-was:public-IP}
```
### woowa-nat
```
ssh -A -i woowa-pem ubuntu@{woowa-nat:public-IP}
```

### woowa-db
```
ssh-add -K woowa.pem 으로 키 등록 (한번만 하면 됨) 
woowa-nat 접속 후 
ssh {woowa-db:private-IP}
```

