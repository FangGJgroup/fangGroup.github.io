# AEFDT 可视化管理版

## 首次升级
1. 解压 ZIP，将所有文件放在原 GitHub Pages 仓库根目录，替换旧 index.html 等文件。保留 .nojekyll。若仓库中已修改内容，先备份旧网站，本包以此前提供的版本为基础。
2. Commit changes。Settings → Pages 仍保持 main / (root)。
3. 网站底部点击“网站管理”，或访问 https://fanggjgroup.github.io/admin.html（以实际部署地址为准）。

## 日常更新（推荐，无需令牌）
在管理页面选择栏目，展开条目进行编辑，支持新增、删除、排序和本地照片压缩。点击“导出修改后的 content.js”，在 GitHub 仓库 Code → Add file → Upload files 上传到根目录，确认替换原 content.js，再 Commit changes。不要上传 ZIP。以后只需更新此文件。编辑前打开最新线上管理页并刷新，避免覆盖他人修改。未导出或发布的修改仅在当前页面内存中，关闭页面会丢失。

## 可选直接发布
在 GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens 中创建令牌，选择仅本仓库，Repository permissions → Contents → Read and write。设置合理有效期。管理页展开 GitHub 发布，填写实际 owner/repo/branch，在本地输入令牌，点击读取仓库最新内容，然后编辑并确认发布。令牌仅在当前页面内存中，断开或刷新即清除。不应发给任何人或提交到仓库。此静态管理页本身可以公开打开，真正发布由 GitHub 权限控制，不是独立账号登录系统。若组织仓库限制令牌、分支保护或 API 不可达，使用手动上传方式。大图片建议用公开图片链接，以免 content.js 过大。

## 内容与限制
保留旧版 10 位教师、6 组学生及博士后、28 篇论文、3 个研究方向、2 组科研设施。新闻栏目初始为空，有新闻后显示。原版的简写作者和未核实的论文著录保留；外链照片仍依赖学院官网。未核验实际仓库的在线部署和令牌写权限。请确认人员信息、图片转载许可后公开。网站内容由 content.js 驱动，部分搜索引擎对 JavaScript 内容的索引可能有限。
