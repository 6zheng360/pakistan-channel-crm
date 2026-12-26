# Pakistan Channel CRM 2.0

## 新增功能
1. 名片拍照识别：手机相机拍摄/选择英文名片，浏览器内OCR提取文字，尝试识别公司、联系人、邮箱、电话。识别后需人工核对；OCR引擎和英文语言模型首次使用需要联网。照片不作为联系人档案保存。
2. WhatsApp沟通记录：伙伴卡片可直接打开WhatsApp；也可先输入沟通要点，自动形成一条WhatsApp沟通记录，再打开聊天。系统不会读取WhatsApp聊天内容。
3. 关系维护提醒：每个伙伴可设置7/15/30/45/60/90天维护频率；点击“生成关系维护提醒”按最近沟通日期生成跟进事项。已存在未完成提醒的伙伴不会重复生成。

## 其他功能
- 伙伴档案、城市/类型筛选、联系人电话邮箱
- 沟通记录、商机阶段和金额、跟进任务
- XLSX四工作表Excel导出；JSON完整备份/恢复；CSV可由Excel打开
- 手机本地存储，无账号、无云同步

## 重要限制
- 本程序目前为本地优先单机版。数据保存在当前浏览器 localStorage 中，不会自动同步其他设备。清理浏览器数据、卸载浏览器或更换手机前请先导出JSON。
- Excel导出为原生.xlsx工作簿（首次使用需联网加载Excel组件）；CSV也可作为兼容导出格式。
- 名片OCR首版重点支持英文/拉丁字母名片；中文、乌尔都语及复杂版式可能识别不准。请人工检查号码和邮箱。
- WhatsApp快捷功能通过 wa.me 打开聊天，不会自动读取或抓取对话。沟通摘要由用户手动录入。
- PWA安装和离线缓存要求HTTPS网站。直接从文件管理器打开HTML不能标准安装为PWA。

## HTTPS部署（GitHub Pages示例）
1. 登录自己的 GitHub 账户，创建一个新的 Public repository（例如 pakistan-channel-crm）。
2. 将本目录内 index.html、manifest.webmanifest、sw.js、icon.svg 上传到仓库根目录。
3. 仓库 Settings -> Pages -> Build and deployment，选择 Deploy from a branch；Branch 选 main，目录选 /(root)，保存。
4. 等待GitHub Pages发布，打开页面显示的 https://用户名.github.io/仓库名/ 地址。
5. 在华为手机Chrome打开网址，菜单 -> 安装应用/添加到主屏幕。
6. 若使用华为浏览器，打开HTTPS网址后点菜单，选择添加到主屏幕（不同版本菜单名称略有差异）。

## 维护和备份
- 每周在“备份”导出JSON，并另存到安全位置。
- CSV用于Excel分析；JSON用于完整恢复。
- 客户联系人数据属于商业敏感信息，不建议使用公开共享链接传播备份文件。
