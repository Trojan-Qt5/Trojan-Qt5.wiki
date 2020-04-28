Trojan Official have defined trojan's uri as below(not finalised):
```
trojan://password@domain:port
```

Trojan Qt5 in version before ``v0.0.7`` support:
```
trojan://password@domain:port#remarks
```

Trojan Qt5 in version after ``v0.0.7(included)`` support:
```
trojan://password@domain:port?allowinsecure=value&tfo=value#remarks
```

Trojan Qt5 in version after ``v1.0.0(included)`` support:
```
trojan://Url Encode(password)@domain:port?allowinsecure=value&tfo=value&sni=value&group=Url Encode(value)#Url Encode(remarks)
```