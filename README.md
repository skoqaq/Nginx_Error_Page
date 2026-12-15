# Nginx Error Page

一套简洁的 Nginx 自定义静态错误与站点状态页模板。

## 模板清单

| 文件 | 适用场景 |
| :--- | :--- |
| `404.html` | 页面未找到（HTTP 404） |
| `50x.html` | 后端异常或网关超时（HTTP 500 / 502 / 503 / 504） |
| `NewCreated.html` | 站点刚创建时的默认占位页 |
| `Site Not Found.html` | 未绑定域名或虚拟主机未匹配提示页 |
| `Stopped.html` | 站点已停止或维护中提示页 |

## Nginx 配置示例

```nginx
server {
    listen 80;
    server_name example.com;

    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;

    location ~ ^/(404|50x|Stopped)\.html$ {
        root /var/www/error-pages;
        internal;
    }
}
```

## 本地预览

```bash
python -m http.server 8080
```