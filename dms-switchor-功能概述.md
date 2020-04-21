# dms 整体架构

![dms 架构图](https://user-images.githubusercontent.com/7439290/69144856-4182f700-0b07-11ea-89f5-2c1ff582fb4d.png)

# dms-switchor

## 配置文件

配置说明：

- [switchor]
    - `elector-role-check-period` 设置获取 elector role 的时间周期
    - `radar-reconnect-period` 设置 radar 断链重连时间
    - `switch-threshold` 设置控制 role 发生变更时执行切换动作的确认时间长度
- [redis] 提供 local 和 remote redis 信息，用于切换 master-slave 状态
- [mysql] 提供 local 和 remote mysql 信息，用于切换 master-slave 状态
- [modb] 提供 local modb 信息，用于控制其保存于 zk 的 control 状态标志


```sh
# This is an example of switchor's config file

[switchor]

# rader server host
radar-server-host = 11.11.11.12:2185

# elector request server host
elector-role-service-host = 11.11.11.12:8355

# elector request server unix domain path
elector-role-service-path = /tmp/dms.elector.sock

log-path = /opt/log/dms/switchor.log
log-level = debug

# role check period, in second
elector-role-check-period = 1

# radar server reconnect period
radar-reconnect-period = 2

# mode, as single-point|master-slave|cluster
mode = master-slave

# service switchor trigger threshold:
# if a new role(R) appear, following `switch_threshold` consecutive same R, then tigger switchor
# eg.
# follower -> leader -> leader -> leader -> leader -> leader
#               1         2         3         4         5|------- swithor tiggered
switch-threshold = 5

#######################################################
# This section contains all services to be switched
# according to the role of elector
#######################################################

[redis]

redis-local-addr = 11.11.11.12:6379
redis-local-passwd = 111111

redis-remote-addr = 11.11.11.22:6380
redis-remote-passwd = 111111


#[mysql]

mysql-local-addr = 11.11.11.12:3306
mysql-local-user = root
mysql-local-passwd = 111111

mysql-remote-addr = 11.11.11.22:3306
mysql-remote-user = root
mysql-remote-passwd = 111111

# mysql connect timeout
mysql-conn-timeout = 3

# mysql sync timeout, in second
mysql-sync-timeout = 30


#[modb]

domain-moid = mooooooo-oooo-oooo-oooo-defaultplatf
# alias to resource-moid
machine-room-moid = mooooooo-oooo-oooo-oooo-defaultmachi
group-moid = basecloud_dea8c38c-066f-11e8-a595-001e675a2800
server-moid = 168aeca8-0670-11e8-a595-001e675a2800
```

## 主要逻辑

### 和 elector 之间的交互

- 定时获取 elector role 提供给各个 operators 用于控制是否需要执行 switch 动作

### 和 radar 之间的交互

主要用于 modb 在 zk 上 control 状态的控制

- 在 switch_role 中调用 SetAppControl 更新 control 值
- 在 check_role 中调用 GetAppControl 获取 control 值

### switchor 主要逻辑

- 启动和 elector 的交互协程
- 启动和 radar 的交互协程
- 启动各个 operators 的交互协程
    - 根据 elector role 执行 check_and_switch 进而确定是否要进行切换
    - redis/mysql/modb 分别有自己的切换判定逻辑
