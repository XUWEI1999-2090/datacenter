# Rocky Linux 9 Zabbix Agent 2 离线部署

适用于 Rocky Linux 9 x86_64、Zabbix 7.0、Agent 2 被动采集。示例目标为 rocky-target-01（192.0.2.20），SSH 端口为 2222。示例假设采集端的实际源 IP 为 192.0.2.10。有 Proxy 时，Agent 配置和防火墙均使用实际采集端的源 IP。

## 1. 准备和上传 RPM

在目标机用 `cat /etc/os-release` 和 `uname -m` 核对系统及架构。

安装包为 `zabbix-agent2-7.0.24-release1.el9.x86_64.rpm`，大小 6,673,026 字节。已上传到目标机家目录时跳过传输。可从能够直连目标的机器在 RPM 所在目录执行：

```bash
scp -P 2222 zabbix-agent2-7.0.24-release1.el9.x86_64.rpm opsuser@192.0.2.20:/home/opsuser/
```

经过标准 SSH 跳板时可加 `-J 用户名@跳板机:端口`。菜单式堡垒机使用其文件上传功能。如果 `rz` 打印 ZMODEM 握手字符且没有弹出文件选择窗口，退出后使用堡垒机的上传功能。

## 2. 在目标机离线安装

```bash
rpm -q zabbix-agent2 zabbix-agent
sudo ss -lntp 'sport = :10050'
stat -c '%s %n' ~/zabbix-agent2-7.0.24-release1.el9.x86_64.rpm
```

Agent 2 已安装时直接进入配置。经典 Agent 已占用 10050 时，先确认现有监控并安排切换。Agent 2 尚未安装时执行：

```bash
sudo dnf --disablerepo='*' install ~/zabbix-agent2-7.0.24-release1.el9.x86_64.rpm
rpm -q zabbix-agent2
```

如果 DNF 报缺少依赖，按报错补齐对应的 EL9 RPM，并与 Agent RPM 一起交给 DNF 安装。

## 3. 配置 Agent 并启动

编辑 `/etc/zabbix/zabbix_agent2.conf`，修改已有配置行。仅使用被动采集时，注释现有的 `ServerActive=` 行。

```ini
Server=192.0.2.10
Hostname=rocky-target-01
```

```bash
sudo systemctl enable zabbix-agent2
sudo systemctl restart zabbix-agent2
systemctl is-active zabbix-agent2
sudo ss -lntp 'sport = :10050'
```

## 4. 仅对采集端放行 TCP 10050

先运行 `sudo firewall-cmd --get-active-zones`，确定接收采集请求的网卡所属区域。下例使用 `public`。

```bash
rule='rule family="ipv4" source address="192.0.2.10/32" port port="10050" protocol="tcp" accept'
sudo firewall-cmd --zone=public --add-rich-rule="$rule"
sudo firewall-cmd --zone=public --permanent --add-rich-rule="$rule"
sudo firewall-cmd --zone=public --list-rich-rules
sudo firewall-cmd --zone=public --permanent --list-rich-rules
```

两条添加命令分别写入运行时和永久配置，无需重载。SSH 上传用 2222，Agent 被动采集用 10050。NFS 客户端需访问 NFS 服务端的 TCP 2049。

## 5. 从实际采集端验证并登记主机

```bash
zabbix_get -s 192.0.2.20 -p 10050 -k agent.ping
```

预期返回 1。没有 zabbix_get 时，可先用 `nc -vz -w 3 192.0.2.20 10050` 测试 TCP 连通性，再在 Zabbix 验证实际采集。

在 Zabbix 的 **Data collection → Hosts** 创建主机，设置 Host name 为 rocky-target-01、Agent 地址为 192.0.2.20、端口为 10050，并选定 Server 或 Proxy。保存后在 **Monitoring → Latest data** 核对采集时间。

## 6. 按需关联 NFS 监测模板

1. 在目标机运行 `findmnt -t nfs,nfs4 -o SOURCE,TARGET,OPTIONS`，确认挂载路径、实际服务端地址（选项中的 addr=）和端口。
2. 如已取得 NFS 监测模板，导入 `nfs_monitoring_zabbix_7.0.json`，关联到主机并设置主机宏 `{$NFS.MOUNT.PATH}`、`{$NFS.SERVER}` 和 `{$NFS.PORT}`。如果目标已有相同监控项，先核对键冲突和重复告警。
3. 在 Agent 的 Include 目录添加 `nfs.conf`。下面的示例只适用于挂载路径为 /mnt/nfs-share 的主机。其他路径应修改匹配条件，与模板宏保持一致。

```ini
UserParameter=nfs.mount.status,grep -Eq '^[^ ]+ /mnt/nfs-share nfs4? ' /proc/self/mounts && echo 1 || echo 0
```

```bash
sudo systemctl restart zabbix-agent2
sudo -u zabbix zabbix_agent2 -c /etc/zabbix/zabbix_agent2.conf -t nfs.mount.status
```

在 Latest data 验证挂载、TCP 连通性和目录计数都在更新。挂载项的 1 表示存在挂载记录，断网时记录可能仍在。TCP 和挂载项连续三次返回 0 时告警，目录项连续 3 分钟无新数据时告警。

