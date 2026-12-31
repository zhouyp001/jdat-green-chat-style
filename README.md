# 绿聊风格 · Green Chat style

清爽灰色界面、原创绿芽头像与绿色日报气泡。记录仍是自己的日报，不包含聊天联系人或额外聊天功能。

- 主题 ID：`zhouyp001.green-chat`
- 作者：`zhouyp001`（个人社区主题）
- 版本：`1.0.0`（整数版本 1）
- 兼容：JustDid Android v1.3.0 起（versionCode ≥ 8）
- 许可证：[Apache-2.0](LICENSE)；[版权与衍生说明](NOTICE)；[素材来源](assets-provenance.md)

这是从 JustDid 官方[对话风格 v1.0.0](https://github.com/just-did/jdat-chat-style/tree/v1.0.0)衍生的个人社区主题，不冒充官方内置主题。正式签发状态以本仓库 Releases 和 Android 实际验签为准。

## 界面预览

以下为 GitHub 托管 API35 模拟器（JustDid Android v1.3.1）的真实 320dp 应用视口，来自[独立 Android 验收](https://github.com/zhouyp001/jdat-green-chat-style/actions/runs/52883893524)的合成测试数据。已通过实际包验证及浅色/深色三项仪器测试；仅裁切测试宿主外部空区和系统栏，没有修改应用区像素。

| 浅色 | 深色 |
| --- | --- |
| <img src="preview/android-light.png" width="240" alt="浅色绿聊风格 Android 实际渲染"> | <img src="preview/android-dark.png" width="240" alt="深色绿聊风格 Android 实际渲染"> |

原创 [HTML 浅色原型](preview/prototype-light.png) / [HTML 深色原型](preview/prototype-dark.png) 仍保留，使用不同的长篇合成示例。具体显示受真实 Android 宿主、字体和系统设置影响。

## 安装

在本仓库 Releases 查看实际已发布的 .jdtheme 包。手机端进入「数据管理 → 主题管理 → 导入安装」，选择下载的包并手动应用；安装不会自动切换主题。

个人本地构建的免签包会显示「未验证」，只有使用者本人明确确认后才允许安装；结构、哈希、兼容性、资源及动态渲染安全检查仍然强制执行。不要将免签包冒充官方认证包。同一 ID/整数版本已经安装不同内容的测试包时，先切换其他主题，再卸载该测试版后安装正式版；不会影响日报数据。

## 文件与开发

| 文件 | 用途 |
| --- | --- |
| `theme.json` | 主题 ID、作者、版本及能力声明 |
| `src/global.json` | 明暗语义色和全局样式 |
| `src/home.json` | 动态首页和原生业务槽样式 |
| `src/diary/day-header.json` | 动态日期标题 |
| `src/diary/entry.json` | 日报气泡、头像、实际时间和同步状态 |
| `src/assets/green-chat-avatar.png` | 包内原创静态头像 |
| `design/green-chat-avatar.svg` | 原创可编辑矢量素材，不进入主题包 |

数据、扫码、推送、记录、日历及管理由手机端提供，主题只声明外观与绑定，不运行私有逻辑或访问网络、数据库。

- [主题开发模板](https://github.com/just-did/just-did-theme-template)
- [主题开发手册](https://github.com/just-did/just-did-theme-template/blob/main/docs/主题开发手册.md)
- [主题注册与发布手册](https://github.com/just-did/just-did-theme-registry/blob/main/docs/主题注册与发布手册.md)
- [可信固定版本工具](https://github.com/just-did/just-did-theme-registry/blob/b6140adeb7478b09572bd9bc1cd2d60db4d45e67/tools/README.md)

`validate.yml` 仅验证元数据、源码及临时免签包，不持有或生成官方签名密钥，不执行正式发布。正式签发由中央 Registry 按现有准入、审批、Android 门禁及签名发布流程完成。

## License

Licensed under Apache-2.0. Derived from the open-source JustDid Chat style v1.0.0. All bundled assets are local and original. No app source, private signing keys or real diary data are distributed.
