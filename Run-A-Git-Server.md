# Git Server Introduction

## git service
git service run at wsl located in thinkpad-lcz

> git server platform : [gitea](https://about.gitea.com/)


## local net structure

```shell
server:     +----- ThinkPad-lcz -----+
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
           http://thinkpad-lcz/~~~.git
                      | | |

clinet:         +----------------+
                |   Web Browser  |
                |   git tools    |
                |   Matlab       |
                +----------------+
```