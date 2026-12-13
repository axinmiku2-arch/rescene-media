# ReScene 媒体资源 / Media distribution

本仓库用于准备 ReScene 在 PICO / Quest 上使用的媒体资源。目前未发布媒体，也未启用正式下载清单。应用源码、安装包和个人采集内容不放在此处。

## 发布约定

- 使用固定版本的 GitHub Releases 附件，不将大文件提交到 Git 历史。每个附件须小于 2 GiB；分片按原始字节顺序生成，不重新压制。
- 发布清单记录主备直链、分片顺序、字节数与 SHA-256，以及整片字节数与 SHA-256。镜像必须提供一致字节并支持 HTTP Range。
- 只上架已确认可分发的资源。正式提交前用头显核验无需登录的下载、清单主源和媒体主源故障切换、续传、自动入库与播放。

[GitHub Releases 规范](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
