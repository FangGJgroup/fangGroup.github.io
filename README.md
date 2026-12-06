# 多页面版本

将 ZIP 解压后上传全部文件到 GitHub 仓库根目录。**若线上已经更新过 content.js，首次升级不要覆盖它**，保留线上版本即可。原有 admin.html / admin.js 与 content.js 数据结构兼容。网站内容编辑方式不变：打开 admin.html，修改表单，导出 content.js 并上传覆盖。PI 页面自动选择职称包含“负责人”的教师。首页新闻为空时显示暂无发布内容。页面静态初始文本及描述来自本包旧数据，JS 加载后显示最新 content.js；若需要完全同步搜索引擎静态文本，需额外构建流程。图片仍依赖学院网站外链。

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


AI视觉升级：上传 assets 文件夹、site.js、style.css、admin.js 即可保留现有 content.js。首页和研究方向默认加载本地 WebP 图；后台可替换图片，留空恢复默认。AI文字为拟探索方向，图片为概念艺术，不代表实测结果。
