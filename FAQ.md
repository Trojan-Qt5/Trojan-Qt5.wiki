# Frequent Ask Question

## 1. Can't connect to Internet.

Please check your log and system proxy settings. All binary release before ``v0.0.4`` have issue with PAC on Windows and Safari(macOS).

### 1.Socks5 port 1080 is being used / Http port 1080 is being used

#### 1.the bound address is already in use
There is something listening on 1080 or 1081, try to find them using ``lsof -i:1080`` and ``lsof -i:1081``.  
You Should get the result similar to this:
```
has-MacBook-Pro:~ xxx$ lsof -i:1080
COMMAND PID USER FD TYPE DEVICE SIZE/OFF NODE NAME
v2ray 396 xxx 4u IPv4 xxxx 0t0 TCP localhost:socks (LISTEN)
```
Kill the process by using ``kill -9 ProcessID``  
In this example, we use this command: ``kill -9 396``

#### 2.The address is protected

Change your port to greater than **10000** should resolve this issue.

### 2.SSL handshake failed with xxx.xxx.xxx:443: certificate verify failed
The certificate of the server is self-signed, go to the profile editor.  
Disable ``Verify Certificate`` and Disable ``Verify Hostname``.  
The issue should be solved by now.

### 3.trojan service (client) started at 127.0.0.1:1080 and nothing else
Check if the system proxy is set, disable PAC Mode and check the auto set system proxy option.

### 4.[INFO] 127.0.0.1:xxx disconnected, 57 bytes received, 335 bytes sent, lasted for 0 seconds
Check your server password length, previous version have issue pasting the password.

### 5.Can not ping google, etc.

The proxy is for HTTP, HTTPS Traffic Only. If you want to proxy TCP, UDP or ICMP traffic, you may try ``tun2socks``.

### 6.unknown protocol
Windows does not support ``Socks5`` system proxy natively, you may try to use ``privoxy`` as a system proxy.   
You can find the settings ``SOCKS5 + HTTP`` in Profile Editor.

## 2.How to set proxy for LAN usage?

On Windows:  
type ``ipconfig`` in your command line.  
You should see your LAN IP such as this:

On macOS/Linux:
type ``ifconfig`` in your command line.  

**WARNING**
You should not use ``0.0.0.0`` as Local Address(Socks5, Http, PAC).  
It may cause some strange issue