# Git Server Introduction

## git service
git service run at wsl located in `thinkpad-lcz`

> git server platform : [gitea](https://about.gitea.com/)


## local net structure

```shell
server:     +----- Host-Machine -----+
            |        Windows         |
            |                        |
            |    +- git-server -+    |
            |    |      WSL     |    |
            |    +-- port:3000 -+    |
            |           \/           |
            |        forward         |
            |           \/           |
            +------- port:80 --------+

                      ^ ^ ^
                     git clone
           http://Host-Machine/~~~.git
                      | | |

client:         +----------------+
                |   Web Browser  |
                |   git tools    |
                |   Matlab       |
                +----------------+
```

## How to make it work

### 1. Config wsl

***wsl2 is required***

edit wsl.conf in wsl

```shell
sudo vim /etc/wsl.conf
```

Make wsl boot with systemd for gitea service setting

```shell
[boot]
    systemd=true 
~
~
~
"/etc/wsl.conf" 3L, 18C
```


### 2. Install gitea

Steps on [gitea web document](https://docs.gitea.com/category/installation)


### 3. Port forward 

> run blow cmd in powershell(run as administrator)
> 
```powershell
netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=80 connectaddress=<wsl ip> connectport=3000
# forward wsl port 3000 to hostmachine port 80

netsh interface portproxy show all
# show all forwarded ports
```
### Config Windows Defender

[Create inbound rule](learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure#create-an-inbound-port-rule) for port 80

### 4. It works
If all is done, you can visit gitea service on **`http://127.0.0.1` or `http://localhost` in hostMachine** and **`http://hostMachineHostname` in local net machine**

> if port is not `80`, you must add port num 
> for example `http://127.0.0.1:3000`
