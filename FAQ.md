# Frequent Ask Question

## 1. Can't connect to Internet.

Please check your log and system proxy settings. All binary release before ``v0.0.4`` have issue with PAC on Windows and Safari(macOS).

### 1.Socks5 port 1080 is being used / Http port 1080 is being used
There is something listening on 1080 or 1081, try to find them using ``lsof -i:1080`` and ``lsof -i:1081``.  
You Should get the result similar to this:
```
has-MacBook-Pro:~ xxx$ lsof -i:1080
COMMAND PID USER FD TYPE DEVICE SIZE/OFF NODE NAME
v2ray 396 xxx 4u IPv4 xxxx 0t0 TCP localhost:socks (LISTEN)
```
Kill the process by using ``kill -9 ProcessID``  
In this example, we use this command: ``kill -9 396``

### 2.SSL handshake failed with xxx.xxx.xxx:443: certificate verify failed
The certificate of the server is self-signed, go to the profile editor.  
Disable ``Verify Certificate`` and Disable ``Verify Hostname``.  
The issue should be solved by now.

### 3.trojan service (client) started at 127.0.0.1:1080 and nothing else
Check if the system proxy is set, disable PAC Mode and check the auto set system proxy option.

### 4.[INFO] 127.0.0.1:xxx disconnected, 57 bytes received, 335 bytes sent, lasted for 0 seconds
Check your server password length, previous version have issue pasting the password.
