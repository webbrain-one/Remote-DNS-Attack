

# Remote-DNS-Attack
远程DNS缓存攻击__山东大学网络攻防实验三__代码与资源，其他分支分别有缓冲区溢出实验，TCP/IP实验，XSS实验代码

### 编译与使用
源码位于 `remote_dns_attack.c`，编译需链接 `libpcap`：
```bash
gcc -lpcap remote_dns_attack.c -o remote_dns_attack
```
运行需 root 权限，参数顺序为源 IP 和目标 IP：
```bash
sudo ./remote_dns_attack <src_IP> <dest_IP>
```
