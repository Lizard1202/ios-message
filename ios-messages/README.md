# 信息 Demo — iOS 26 风格 PWA
纯前端、本地模拟数据，无短信权限、无发送接收功能。UI 是近似复刻，不是苹果官方应用。

## 本地运行
在项目根目录执行 `python -m http.server 8080`：python 启动解释器，-m 按模块运行，http.server 是内置 HTTP 服务，8080 是端口。电脑浏览器打开 http://localhost:8080 。不要直接双击 HTML，因为 fetch 需要 HTTP 服务。

## iPhone
将整个目录部署至支持 HTTPS 的静态托管服务（例如 GitHub Pages）。Safari 打开部署地址，分享 → 添加到主屏幕 → 作为网页 App 打开（如有该选项）。首次联网加载后可离线使用。局域网 HTTP 可测试界面，但通常不能注册 Service Worker。

## 数据
编辑 data/messages.json。每个会话有 id、name、time、date、unread、type（imessage/sms）、messages。消息 direction 为 in/out，text 为内容；可选 date 插入时间分隔。联系人可选 avatar（相对图片路径）和 color（CSS 颜色）。自定义头像若需要离线，请加入 sw.js 的 FILES。更新离线资源时可增加 CACHE 版本号。仅使用虚构或获授权的数据；公开静态托管上的 JSON 可被其他人访问。

## 交互
列表滚动、搜索、点击会话、聊天滚动、返回按钮、左边缘右滑返回。输入框仅为本地临时草稿；其他装饰按钮显示演示提示。未读状态仅保存在当前页面会话。跟随系统深浅色。系统状态栏与 Home 指示条由 iOS 管理。
