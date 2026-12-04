# 安装与部署

## 本地运行

在仓库根目录使用 Node.js 22（与项目 Docker 镜像一致）运行以下命令。

```bash
cp .env.example .env
npm ci
```

先按下文的「环境配置」编辑 `.env`，再启动开发服务。

```bash
npm run dev
```

在本机打开 `http://localhost:5173`。开发服务器会将 API 请求和作业图片请求转发到本机的 `3001` 端口，请在开发时保留 `.env` 中的 `PORT=3001`。

如果需要直接运行构建后的版本，在项目根目录执行以下命令，然后打开 `http://localhost:3001`。

```bash
npm run build
npm start
```

## Docker Compose 部署

在装有 Docker 和 Compose v2 的 Linux 主机上检查工具是否可用。

```bash
docker --version
docker compose version
```

### 使用预构建镜像

将仓库中的 `docker-compose.yml` 和 `.env.example` 保存到同一部署目录。创建并编辑 `.env` 后，启动服务。仓库的发布流程构建 `linux/amd64` 镜像。ARM 主机可按下一节从源码构建。 [Compose 配置](docker-compose.yml) · [环境变量模板](.env.example)

```bash
cp .env.example .env
mkdir -p data/uploads
```

```bash
docker compose pull
docker compose up -d
```

### 从源码构建镜像

克隆仓库并按下文填写 `.env`。

```bash
git clone https://github.com/guohai163/QiqiCraft.git
cd QiqiCraft
cp .env.example .env
mkdir -p data/uploads
```

```bash
docker build -t ghcr.io/guohai163/qiqicraft:latest .
docker compose up -d
```

两种方式默认都通过主机的 `3001` 端口访问。需要更换对外端口时，修改 Compose 文件 `ports` 映射的左侧端口，例如 `8080:3001`。

## 环境配置

| 变量 | 用途 |
| --- | --- |
| `PARENT_PIN` | 家长控制台 PIN。部署时填入自定义值。 |
| `CHILD_NAME`、`CHILD_GENDER` | 孩子的冒险昵称和角色形象。`CHILD_GENDER` 可填 `boy` 或 `girl`。 |
| `OPENAI_API_KEY` | 识别真实作业照片所需的密钥。仅体验内置作业示例或跳绳计时的首次部署，可将模板中的占位值清空。 |
| `OPENAI_BASE_URL`、`OPENAI_MODEL` | API 地址和模型。代码默认使用 `https://api.openai.com/v1` 和 `gpt-4o`。使用兼容接口时，选择支持图片输入和 JSON 输出的模型。 |
| `DAILY_WORLD_MINUTES` | 每日方块建造时长上限，默认 60 分钟。 |
| `EDGE_TTS_VOICE` | 中文朗读音色，默认 `zh-CN-XiaoxiaoNeural`。 |
| `PORT` | 后端监听端口，默认 `3001`。 |

在应用地址后加上 `/parent` 即可打开家长控制台。输入配置好的 PIN 后，可在「基础与AI」里调整昵称、PIN、每日建造时长和 AI 配置。容器部署时，Compose 会把 `.env` 挂载到容器内以保存这些配置。

## 在 iPad 上打开

1. 将 iPad 和运行服务的电脑或服务器连接到同一个家庭局域网。Linux 主机可运行 `hostname -I` 查看局域网地址。
2. 在 iPad 的 Safari 中打开应用。例如服务器地址为 `192.168.1.100` 时，Docker 部署访问 `http://192.168.1.100:3001`，开发模式访问 `http://192.168.1.100:5173`。
3. 点击 Safari 的「分享」→「添加到主屏幕」，然后通过「淇淇方块学院」图标打开全屏界面。
4. 家长可在手机浏览器中打开同一地址下的 `/parent` 页面，例如 `http://192.168.1.100:3001/parent`。

## 数据与备份

- `data/state.json` 保存进度、背包、建筑、宠物和作业提交记录。
- `data/uploads/` 保存已上传的作业照片。
- `data/settings.json` 与 `.env` 保存应用配置，可能包含 API 密钥和家长 PIN。

在部署目录备份数据和配置。备份文件包含家庭数据，存放时请限制访问。

```bash
tar -czf "qiqicraft_backup_$(date +%F).tar.gz" data/ .env
```

## Docker Compose 运维

| 操作 | 命令 |
| --- | --- |
| 查看日志 | `docker compose logs -f qiqicraft` |
| 重启服务 | `docker compose restart` |
| 更新预构建镜像 | 依次执行 `docker compose pull` 和 `docker compose up -d` |
| 停止服务 | `docker compose down` |

## HTTPS 与远程访问

家庭作业照片和进度记录应通过可信局域网或 VPN 访问。若通过域名提供远程访问，可使用 HTTPS 反向代理，并为整个站点配置访问认证。

以下示例适用于 Caddy 与 Compose 运行在同一台主机的情况。将 Compose 的端口映射设为 `127.0.0.1:3001:3001`，并把示例域名替换成自己的域名。

```caddy
qiqi.example.com {
    reverse_proxy 127.0.0.1:3001
}
```
