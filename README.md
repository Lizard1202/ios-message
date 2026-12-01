# Messages Demo V2
静态 PWA，三个页面，虚构短信。无真实通信。所有路径为相对路径，可部署到 GitHub Pages 仓库根目录。修改 data/messages.json 后提交；更新静态资源时建议同步增加 sw.js 的 CACHE 版本。首次联网打开主屏幕应用后等待缓存完成，再测试飞行模式。iOS 可能清除缓存。电脑预览：python -m http.server 8080。打开 http://localhost:8080。Edit、Compose、电话等为演示按钮；搜索、未读筛选、返回、联系人详情、Hide Alerts 本次会话切换可用。没有真实设备测试。
