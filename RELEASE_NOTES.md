修复浏览器控制台 /favicon.ico 404：新增内嵌站点图标与根目录 favicon.ico，覆盖 Node/Docker/SEA/Vercel 部署场景

```bash
docker pull mobufan/fan-random:latest
```
```bash
docker pull mobufan/fan-random:v1.0.3
```

```bash
docker pull ghcr.io/meimolihan/fan-random:latest
```
```bash
docker pull ghcr.io/meimolihan/fan-random:v1.0.3
```

## 二进制安装
```bash
bash -c "$(curl -sSL https://raw.githubusercontent.com/meimolihan/fan-random/main/scripts/install.sh)" -p 8588 -y
```

## 二进制卸载
```bash
bash -c "$(curl -sSL https://raw.githubusercontent.com/meimolihan/fan-random/main/scripts/uninstall.sh)" -y --purge
```

## Docker 部署
```bash
docker run -d --name fan-random --restart always -p 8588:3000 mobufan/fan-random:v1.0.3
```
