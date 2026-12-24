# 与你 · 纪念日 | WithYou

**用 Kotlin 与 Jetpack Compose 构建的原生 Android 日常记录应用。**

从纪念日出发，逐步加入个人待办、习惯打卡、双人共享和桌面小组件。个人记录无需登录；确认配对后，才展开伙伴进度和共享入口。项目覆盖从界面交互、本地保存、云端权限到 APK 更新与发布验证的完整实践。

Native Android · Kotlin · Jetpack Compose · Material 3 · Coroutines / StateFlow · CloudBase / PostgreSQL

[下载体验](https://2269642185.github.io/withyou/) · [最新 Release](https://github.com/2269642185/withyou/releases/latest) · [工程亮点](#工程亮点) · [构建与运行](#构建与运行) · [验证记录](#验证与边界)

当前已发布 **1.8.2**，支持 Android 8.0 及以上。APK 与完整工程 ZIP 随 Release 提供；已有安装可同签名覆盖更新。

## 项目速览

| 方向 | 已实现内容 |
| --- | --- |
| 纪念日 | 新增、编辑、删除、置顶与分类；累计天数、倒计时、下次周年日分别计算；处理跨年、闰年和跨日刷新 |
| 个性化 | 六种卡片模板，照片背景与遮罩，自定义背景/文字颜色，六套主题配色与深色模式 |
| 待办与习惯 | 个人待办、每周习惯、共同事项；分人进度、自选状态表情、详细完成时间、隔日完成收纳 |
| 双人共享 | 邮箱认证与受邀注册，邀请码双向确认配对；按需共享事项及纪念日的照片、模板与配色 |
| 桌面与备份 | 小/中/大桌面组件，跟随纪念日外观；纪念日 ZIP 备份恢复与打卡 JSON 导出 |
| 安装与更新 | GitHub Pages 下载页、Release 版本清单、App 内检查与下载、安装前文件和签名校验 |

## 界面预览

<table>
  <tr>
    <td align="center"><img src="documentation/images/anniversary-early.png" width="240" alt="纪念日首页：置顶卡片与累计天数"><br>纪念日首页 · 早期版本</td>
    <td align="center"><img src="documentation/images/checkin-v181.png" width="240" alt="薄荷绿打卡列表：昵称、状态表情和紧凑操作"><br>打卡列表 · 1.8.1</td>
    <td align="center"><img src="documentation/images/history-v182.png" width="240" alt="1.8.2 底部打卡记录面板：昵称和展开后的精确时间"><br>记录详情 · 1.8.2</td>
  </tr>
</table>

以上均为模拟器运行截图和受控测试数据，不是概念效果图；截图标明所属阶段，历史界面不代表当前版本的全部布局。

## 工程亮点

### 1. 将日期边界转成可测试的规则

累计天数与年度纪念日倒计时分别计算，支持“开始当天算第 1 天”和实际间隔两种规则。使用日历日期处理跨日、跨年与闰年；2 月 29 日在非闰年的周年日按 2 月 28 日处理。打卡时间保存为 UTC 时间戳，展示层统一格式化，离线完成不被上传时间替换；旧记录缺少精确时间时明确标注，不补造数据。

源码入口：[DateRules.kt](app/src/main/java/com/withyou/anniversary/DateRules.kt)、[CheckTimes.kt](app/src/main/java/com/withyou/anniversary/CheckTimes.kt)。

### 2. 先保存本机操作，再恢复云端同步

本地记录与待同步队列使用 `AtomicFile` 保存，并通过进程锁协调多实例访问。登录前的本机打卡与不同账号分别保存。同步操作使用 UUID 去重、预期 revision 检查和增量游标；断网保留本机操作，冲突给出确认信息，避免静默覆盖。

多个页面续期登录凭据时共用进程级 `Mutex`，并以条件替换防止覆盖退出登录或其他账号。访问 401 最多续期重试一次，重发沿用原操作编号；确认登录失效后暂停重试，保留待同步记录并提供恢复入口。

源码入口：[TodoViewModel.kt](app/src/main/java/com/withyou/anniversary/TodoViewModel.kt)、[TodoStorage.kt](app/src/main/java/com/withyou/anniversary/TodoStorage.kt)、[SessionRefresher.kt](app/src/main/java/com/withyou/anniversary/SessionRefresher.kt)。

### 3. 将共享权限放到服务端校验

腾讯 CloudBase 提供认证和 PostgreSQL 数据服务。数据库结合 RLS、受控 RPC、账号归属与当前配对关系检查，区分个人数据和共享数据。双方分别记录完成状态，解除配对后停止访问对方共享内容；私有照片按当前身份及关系读取，不通过永久公开链接共享。

登录令牌使用 Android Keystore 支持的加密保存；复制出的同步诊断只含版本、环节、允许的错误码和请求编号等信息，不包含账号、事项内容、密码或令牌。

源码入口：[cloudbase/sql](cloudbase/sql)、[TodoCloud.kt](app/src/main/java/com/withyou/anniversary/TodoCloud.kt)、[SyncErrors.kt](app/src/main/java/com/withyou/anniversary/SyncErrors.kt)。

### 4. 让照片和桌面组件在重启后仍可用

导入照片时复制并重新编码至应用私有目录，避免依赖临时文件选择 URI。桌面组件使用原生 `RemoteViews`，根据尺寸生成简化布局，照片背景采用采样、裁切与有界缓存。记录编辑、日期变化等事件触发刷新，同时保留系统省电与桌面缓存带来的实际限制。

源码入口：[Repository.kt](app/src/main/java/com/withyou/anniversary/Repository.kt)、[AnniversaryWidget.kt](app/src/main/java/com/withyou/anniversary/AnniversaryWidget.kt)、[WidgetBackground.kt](app/src/main/java/com/withyou/anniversary/WidgetBackground.kt)。

### 5. 将可安装交付与验证记录一起发布

更新清单通过 GitHub Releases 分发，安装前核对 SHA-256、大小、包名、内部版本、系统兼容性和签名，再交给系统安装界面确认。测试使用独立 applicationId，避免覆盖日常安装数据；发布前使用相同签名检查覆盖升级及文件保留。

源码入口：[UpdateRules.kt](app/src/main/java/com/withyou/anniversary/UpdateRules.kt)、[UPDATING.md](UPDATING.md)、[发布脚本](scripts/github_release.py)。

## 技术栈与代码导航

| 层次 | 实现与阅读入口 |
| --- | --- |
| UI 与交互 | Jetpack Compose / Material 3；[MainActivity.kt](app/src/main/java/com/withyou/anniversary/MainActivity.kt)、[TodoUi.kt](app/src/main/java/com/withyou/anniversary/TodoUi.kt)、[CheckHistoryUi.kt](app/src/main/java/com/withyou/anniversary/CheckHistoryUi.kt) |
| 状态与并发 | ViewModel、StateFlow、Coroutines；[MainViewModel.kt](app/src/main/java/com/withyou/anniversary/MainViewModel.kt)、[TodoViewModel.kt](app/src/main/java/com/withyou/anniversary/TodoViewModel.kt) |
| 本地数据 | JSON / AtomicFile、私有照片目录、账号隔离存储；[Repository.kt](app/src/main/java/com/withyou/anniversary/Repository.kt)、[TodoStorage.kt](app/src/main/java/com/withyou/anniversary/TodoStorage.kt) |
| 云端 | CloudBase Auth、PostgreSQL / RLS / PL/pgSQL、Node.js 注册服务；[云端说明](cloudbase/README.md) |
| 测试 | JUnit、Compose UI Test、Android 仪器测试、PGlite SQL/RLS 检查；[单元测试](app/src/test)、[设备测试](app/src/androidTest)、[SQL 时间专项](scripts/test_check_times.mjs) |
| 发布 | Gradle Wrapper、手动验证后发布 Release / Pages；[更新与签名说明](UPDATING.md) |

工程采用单个 Android 应用模块，按纪念日、打卡、共享、小组件等功能组织文件。界面通过 ViewModel 暴露的状态更新；本机与云端同步规则由存储层、业务规则和数据库迁移共同约束。

## 构建与运行

1. 克隆仓库，在 Android Studio 中打开根目录。
2. 配置 Android SDK；推荐使用 Android Studio 内置 JBR 21，并安装 Android SDK Platform 36。
3. 等待 Gradle 同步后运行 `app`。无需登录即可体验个人纪念日与本机打卡。

```powershell
git clone https://github.com/2269642185/withyou.git
cd withyou
# 将 JAVA_HOME 指向本机的 Android Studio JBR 21
.\gradlew.bat :app:assembleDebug
```

APK 输出到 `app/build/outputs/apk/debug/app-debug.apk`。

| 工具 | 已验证版本 |
| --- | --- |
| Kotlin / Compose BOM | 2.0.21 / 2024.12.01 |
| Gradle / Android Gradle Plugin | 8.13 / 8.13.2 |
| JDK | Android Studio JBR 21 |
| Android SDK | minSdk 26，compileSdk / targetSdk 36 |

照片 EXIF 依赖位于 `app/libs`，附带原有来源与许可证说明。仓库不包含 `local.properties`、签名私钥或管理员凭据。其他电脑默认生成的 debug 签名通常无法覆盖已发布安装包；体验更新请使用 Release APK。

双人功能需要邮箱账号与邀请资格，不能假设克隆后即可注册。自有 CloudBase 环境的迁移、注册服务和配置方式见[云端文档](cloudbase/README.md)及[邮箱认证说明](cloudbase/email/README.md)，不要把管理员或 SMTP 密钥写入客户端。

## 验证与边界

以下是 **1.8.2 发布时的验证快照**，不是每次文档更新都重新执行的结果：

| 验证项目 | 结果与范围 |
| --- | --- |
| JVM 单元测试 | 39 项通过，覆盖日期、时间、状态、版本判断等规则 |
| Android 仪器测试 | 71 项在 API 36 / Android 16 模拟器通过，包含存储、交互和回归测试 |
| 本地 SQL 检查 | 35 项 PGlite PostgreSQL 检查通过，覆盖权限、去重、旧请求兼容与时间规则 |
| 实际云端 SQL | 时间字段迁移及合成身份的事务回滚专项通过，不等同双手机联调 |
| 覆盖升级 | 同签名从 1.8.1 构建 13 升至 1.8.2；打开前 11 个已有私有文件哈希一致 |
| Android Lint | 0 错误；51 警告、1 提示仍保留在版本报告中 |

详细证据：[1.8.2 验证说明](validation/v1.8.2.md) · [公开发布校验](validation/v1.8.2-publication.md)。

- 未完成 Android 8–15 运行时、全部厂商桌面及实体双手机完整验证；新增时间字段没有完成真实 Android HTTP/Auth 的双设备联调。
- 云端同步以前台检查与网络恢复为主，不承诺应用关闭后的即时推送；离线设备需联网后才能获知共享撤回。
- 当前为 debug 签名体验版，未宣称应用商店正式上线或具备大规模生产运行指标。
- 纪念日 ZIP 备份与打卡 JSON 导出范围不同；打卡 JSON 暂无一键导入，共享伙伴纪念日暂不能直接绑定为本机小组件。
- 云服务有套餐期限和额度限制；历史手机 400 错误的原始根因仍未确认，诊断与恢复机制已保留。

## 迭代与项目说明

项目采用 AI 辅助开发，从个人纪念日逐步迭代到双人共享、邮箱认证、离线同步和版本更新。仓库保留实际实现、数据库迁移、测试及发布记录，便于沿着具体功能检查设计取舍。

[版本更新记录](RELEASE-NOTES.md) · [历史开发说明](documentation/DEVELOPMENT-HISTORY.md) · [安装与发布流程](UPDATING.md)
