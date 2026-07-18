# PalworldPanel

一个简洁、强大的幻兽帕鲁（Palworld）专用服务器 Web 控制面板。

通过浏览器即可完成服务端安装、更新、启动、监控、游戏配置、玩家管理、存档备份与模组管理等操作。

## 主要功能

- 安装、校验和更新 Palworld Dedicated Server
- 启动、停止和重启游戏服务器
- 查看 CPU、内存、进程和服务器运行状态
- 在线编辑 `PalWorldSettings.ini`
- 管理在线玩家、公告、踢出、封禁和解封
- 创建、下载、导入和恢复存档备份
- 创建自动备份、重启和更新任务
- 管理 Steam 创意工坊服务端模组（Windows）
- 支持 Windows 和 Docker

## Windows 使用方法

1. 从项目发布页面下载 Windows 压缩包并完整解压。
2. 双击 `PalworldPanel.exe`。
3. 程序启动后会自动打开浏览器；也可以手动访问：

   ```text
   http://127.0.0.1:8000
   ```

4. 首次打开时创建面板管理员账号并登录。
5. 进入“安装与更新”，先安装 SteamCMD，再安装 Palworld 服务端。
6. 在“游戏配置”中设置服务器名称、端口和 `AdminPassword` 等配置。
7. 进入“服务器控制”，点击“启动”。

Windows 分发包中包含更详细的 `使用说明.txt`。

## Docker 使用方法

   ```text
   curl -fsSL https://github.com/hasaky-zoro/palworld-panel-release/docker-compose.yml -o docker-compose.yml
   docker compose up -d
   ```



## 常用端口

| 端口 | 协议 | 用途 |
| --- | --- | --- |
| 8000 | TCP | Web 管理面板 |
| 8211 | UDP | Palworld 玩家连接 |
| 8212 | TCP | Palworld 官方 REST API |

公网服务器需要在防火墙和路由器中放行 `8211/UDP`。不建议直接把管理面板和 REST API 暴露到公网。

## 数据目录

- `data`：面板数据库和日志
- `PalServer`：Palworld 服务端和世界存档
- `steamcmd`：SteamCMD 和 Workshop 下载缓存
- `backups`：面板创建的存档备份
