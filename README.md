# undergraduate_news_app_flutter

基于 Flutter 的新闻推荐客户端。App 侧包含频道推荐、新闻详情、浏览历史、收藏与用户设置等模块，通过 HTTP 接口与后端服务交互。

## 功能概览

- 首页频道推荐，支持自定义频道选择
- 新闻列表：下拉刷新、上拉加载更多
- 新闻详情：HTML 正文解析、原文链接跳转
- 搜索结果页
- 浏览历史记录
- 我的收藏
- 注册 / 登录与用户中心
- 个性化推荐、相似新闻推荐

## 目录结构

```
undergraduate_news_app_flutter/
├── android/                  Android 工程配置（Gradle、清单、资源）
├── ios/                      iOS 工程配置（Xcode 工程、配置与资源）
├── assets/
│   ├── images/               头像、Logo 等位图资源
│   └── RemixIcon/            RemixIcon 图标集（SVG 图标与字体）
├── lib/
│   ├── main.dart             应用入口：MaterialApp、路由表、全局初始化
│   └── rebuild/
│       ├── Models/           数据模型
│       │   ├── News.dart             新闻列表项
│       │   ├── NewsDetail.dart       新闻详情
│       │   ├── User.dart             用户信息
│       │   ├── HistoryItem.dart      历史记录项
│       │   └── SaveItem.dart         收藏项
│       ├── Views/            页面层
│       │   ├── HomePage.dart         首页（底栏 + 频道内容）
│       │   ├── DetailPage.dart       新闻详情
│       │   ├── WebNewsPage.dart      原文网页浏览
│       │   ├── ResultPage.dart       搜索结果
│       │   ├── HistoryPage.dart      浏览历史
│       │   ├── SavePage.dart         我的收藏
│       │   ├── LoginPage.dart        登录 / 注册
│       │   ├── UserPage.dart         用户中心
│       │   └── XadminPage.dart       后台入口页
│       ├── Widget/           组件层
│       │   ├── ButtomBar.dart        底部导航栏
│       │   ├── Drawer.dart           侧边抽屉
│       │   ├── NewsRow.dart          新闻列表行
│       │   ├── DetailBody.dart       详情正文
│       │   ├── RecommendList.dart    推荐列表
│       │   ├── RefreshNewsList.dart  刷新列表容器
│       │   ├── HistoryBody.dart / HistoryRow.dart   历史页组件
│       │   ├── SaveBody.dart / SaveRow.dart         收藏页组件
│       │   ├── ResultBody.dart / ResultRow.dart     搜索结果组件
│       │   ├── RegisterForm.dart     注册表单
│       │   └── MyToast.dart          轻提示
│       ├── Util/
│       │   └── DataUtils.dart        网络请求与数据解析工具
│       └── Demo/             频道选择与列表的示例页面
│           ├── ChannelNewsList.dart
│           ├── ChannelSelect.dart
│           ├── EasyRefresh.dart
│           └── TestNewsList.dart
├── pubspec.yaml              依赖与资源声明
└── README.md
```

## 技术栈

| 依赖 | 用途 |
| --- | --- |
| dio | 网络请求与 JSON 解析 |
| flutter_html | 将新闻正文 HTML 渲染为 Widget |
| flutter_webview_plugin | 在 App 内打开新闻原文链接 |
| flutter_easyrefresh | 下拉刷新、上拉加载更多 |
| shared_preferences | 登录态、历史、收藏等本地持久化 |
| fluttertoast | 轻提示 |
| cupertino_icons | iOS 风格图标 |

## 运行

```bash
flutter pub get
flutter run
```

后端接口地址在 `lib/rebuild/Util/DataUtils.dart` 中配置。

## 来源

本项目代码基于 GitHub 开源仓库 [DropYearning/undergraduate_news_app_flutter](https://github.com/DropYearning/undergraduate_news_app_flutter)（原作者 DropYearning），提交历史一并保留。本 README 按项目实际结构重新整理，原有效果图（外链 GIF）已移除。
