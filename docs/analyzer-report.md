# CI 静态分析与测试报告

本文件由 CI 的 verify job 自动生成，请勿手工编辑。

- 生成时间：2026-12-03 04:12:01Z
- 触发：push @ main
- 提交：`03fbb23160fb5aaa671e0e1b501798ef9d3c2fed`
- Flutter：Flutter 3.44.9 • channel stable • https://github.com/flutter/flutter.git
- `flutter analyze` 退出码：0
- `flutter test` 退出码：0

## flutter analyze

```text
Resolving dependencies...
Downloading packages...
  archive 3.6.1 (4.7.1 available)
  clock 1.1.2 (1.1.3 available)
  code_assets 1.2.1 (2.2.0 available)
  cross_file 0.3.5+5 (0.4.0 available)
  dart_pubspec_licenses 3.0.12 (3.2.0 available)
  dbus 0.7.15 (0.8.1 available)
  equatable 2.1.0 (3.0.0 available)
  excel 3.0.0 (4.0.6 available)
  file_picker 10.3.8 (13.4.1 available)
  flutter_lints 3.0.2 (6.0.0 available)
  flutter_riverpod 2.6.1 (3.5.0 available)
  flutter_secure_storage 10.3.4 (11.2.0 available)
  flutter_secure_storage_darwin 0.3.2 (0.4.3 available)
  flutter_secure_storage_windows 4.1.0 (4.2.2 available)
  hooks 2.0.2 (2.2.0 available)
  intl 0.20.2 (0.20.3 available)
  jni 1.0.3 (1.2.1 available)
  jni_flutter 1.0.3 (1.1.0 available)
  lints 3.0.0 (6.1.0 available)
  matcher 0.12.19 (0.12.20 available)
  material_color_utilities 0.13.0 (0.13.1 available)
  meta 1.18.0 (1.19.0 available)
  objective_c 9.5.0 (9.6.4 available)
  package_info_plus 9.0.1 (10.2.2 available)
  package_info_plus_platform_interface 3.2.1 (4.1.0 available)
  pdfrx 1.3.5 (3.2.0 available)
  permission_handler 11.4.0 (13.0.2 available)
  permission_handler_android 12.1.0 (14.1.1 available)
  permission_handler_platform_interface 4.4.1 (4.5.0 available)
  petitparser 7.0.2 (7.2.0 available)
  record_use 0.6.0 (1.1.1 available)
  riverpod 2.6.1 (3.5.0 available)
  shared_preferences_android 2.4.28 (2.5.5 available)
  shared_preferences_foundation 2.5.7 (2.6.2 available)
  stack_trace 1.12.1 (1.12.2 available)
  synchronized 3.4.2 (3.6.1+1 available)
  test_api 0.7.11 (0.7.15 available)
  url_launcher_android 6.3.33 (6.3.35 available)
  vector_math 2.2.0 (2.4.4 available)
  vm_service 15.3.0 (15.4.0 available)
  web 1.1.1 (1.1.2 available)
  win32 5.15.0 (6.4.0 available)
  xml 6.6.1 (7.1.0 available)
Got dependencies!
43 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
Analyzing Smart-classroom...                                    
No issues found! (ran in 12.2s)
```

## flutter test

```text
Resolving dependencies...
Downloading packages...
  archive 3.6.1 (4.7.1 available)
  clock 1.1.2 (1.1.3 available)
  code_assets 1.2.1 (2.2.0 available)
  cross_file 0.3.5+5 (0.4.0 available)
  dart_pubspec_licenses 3.0.12 (3.2.0 available)
  dbus 0.7.15 (0.8.1 available)
  equatable 2.1.0 (3.0.0 available)
  excel 3.0.0 (4.0.6 available)
  file_picker 10.3.8 (13.4.1 available)
  flutter_lints 3.0.2 (6.0.0 available)
  flutter_riverpod 2.6.1 (3.5.0 available)
  flutter_secure_storage 10.3.4 (11.2.0 available)
  flutter_secure_storage_darwin 0.3.2 (0.4.3 available)
  flutter_secure_storage_windows 4.1.0 (4.2.2 available)
  hooks 2.0.2 (2.2.0 available)
  intl 0.20.2 (0.20.3 available)
  jni 1.0.3 (1.2.1 available)
  jni_flutter 1.0.3 (1.1.0 available)
  lints 3.0.0 (6.1.0 available)
  matcher 0.12.19 (0.12.20 available)
  material_color_utilities 0.13.0 (0.13.1 available)
  meta 1.18.0 (1.19.0 available)
  objective_c 9.5.0 (9.6.4 available)
  package_info_plus 9.0.1 (10.2.2 available)
  package_info_plus_platform_interface 3.2.1 (4.1.0 available)
  pdfrx 1.3.5 (3.2.0 available)
  permission_handler 11.4.0 (13.0.2 available)
  permission_handler_android 12.1.0 (14.1.1 available)
  permission_handler_platform_interface 4.4.1 (4.5.0 available)
  petitparser 7.0.2 (7.2.0 available)
  record_use 0.6.0 (1.1.1 available)
  riverpod 2.6.1 (3.5.0 available)
  shared_preferences_android 2.4.28 (2.5.5 available)
  shared_preferences_foundation 2.5.7 (2.6.2 available)
  stack_trace 1.12.1 (1.12.2 available)
  synchronized 3.4.2 (3.6.1+1 available)
  test_api 0.7.11 (0.7.15 available)
  url_launcher_android 6.3.33 (6.3.35 available)
  vector_math 2.2.0 (2.4.4 available)
  vm_service 15.3.0 (15.4.0 available)
  web 1.1.1 (1.1.2 available)
  win32 5.15.0 (6.4.0 available)
  xml 6.6.1 (7.1.0 available)
Got dependencies!
43 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
00:00 +0: loading /home/runner/work/Smart-classroom/Smart-classroom/test/settings_test.dart
00:00 +0: /home/runner/work/Smart-classroom/Smart-classroom/test/settings_test.dart: SettingsState JSON 往返序列化保留所有字段
00:00 +1: /home/runner/work/Smart-classroom/Smart-classroom/test/settings_test.dart: SettingsState JSON 空 JSON 回退到默认值
00:00 +2: /home/runner/work/Smart-classroom/Smart-classroom/test/settings_test.dart: SettingsState JSON 字段类型不对时逐项回退，不抛异常
00:00 +3: /home/runner/work/Smart-classroom/Smart-classroom/test/settings_test.dart: SettingsNotifier 落盘 update 后新建 notifier 能读回
00:00 +4: /home/runner/work/Smart-classroom/Smart-classroom/test/settings_test.dart: SettingsNotifier 落盘 存档损坏时用默认值启动
读取设置失败，使用默认值：FormatException: Unexpected character (at character 3)
{ 这不是 JSON
  ^

00:04 +5: /home/runner/work/Smart-classroom/Smart-classroom/test/widget_test.dart: 应用能启动并渲染首屏
00:05 +6: /home/runner/work/Smart-classroom/Smart-classroom/test/rank_system_test.dart: RankSystem.getRank 0 分是倔强青铜 V
00:05 +7: /home/runner/work/Smart-classroom/Smart-classroom/test/rank_system_test.dart: RankSystem.getRank 每个大段位内部从 V 递增到 I（以倔强青铜为例）
00:05 +8: /home/runner/work/Smart-classroom/Smart-classroom/test/rank_system_test.dart: RankSystem.getRank 跨过 50 分进入秩序白银
00:05 +9: /home/runner/work/Smart-classroom/Smart-classroom/test/rank_system_test.dart: RankSystem.getRank 小数分向下取整，49.9 仍属倔强青铜 I
00:05 +10: /home/runner/work/Smart-classroom/Smart-classroom/test/rank_system_test.dart: RankSystem.getRank 负分被夹到 0，不产生越界段位
00:05 +11: /home/runner/work/Smart-classroom/Smart-classroom/test/rank_system_test.dart: RankSystem.getRank 290 分是至尊星耀 I，300 分起进入最强王者
00:05 +12: /home/runner/work/Smart-classroom/Smart-classroom/test/rank_system_test.dart: RankSystem.getRank 350 分及以上封顶荣耀王者，level 不再增长
00:05 +13: /home/runner/work/Smart-classroom/Smart-classroom/test/rank_system_test.dart: 模型派生值 Group.totalScore 是成员分数之和
00:05 +14: /home/runner/work/Smart-classroom/Smart-classroom/test/rank_system_test.dart: 模型派生值 Classroom.allMembers 展开全部小组
00:05 +15: /home/runner/work/Smart-classroom/Smart-classroom/test/rank_system_test.dart: 模型派生值 Member.copyWith 不改 uid，只改传入字段
00:06 +16: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: extractGradeClass 从文件名识别年级班级 年级+阿拉伯数字班级
00:06 +17: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: extractGradeClass 从文件名识别年级班级 年级+中文数字班级
00:06 +18: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: extractGradeClass 从文件名识别年级班级 高中简称
00:06 +19: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: extractGradeClass 从文件名识别年级班级 小学全称带括号（归一化会去掉括号）
00:06 +20: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: extractGradeClass 从文件名识别年级班级 只有班级没有年级
00:06 +21: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: extractGradeClass 从文件名识别年级班级 全角数字按半角处理
00:06 +22: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: extractGradeClass 从文件名识别年级班级 识别不出时返回双 null
00:06 +23: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: identityKey 分组键 三年二班 与 3年2班 归一为同一组
00:06 +24: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: identityKey 分组键 全角与半角数字归一为同一组
00:06 +25: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: identityKey 分组键 高一年级3班 与 高一3班 归一为同一组
00:06 +26: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: identityKey 分组键 初二年级2班 与 初二2班 归一为同一组
00:06 +27: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: identityKey 分组键 关键：高一年级3班 不能与 一年级3班 同组（否则会误删另一个年级）
00:06 +28: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: identityKey 分组键 关键：初中二年级2班 不能与 二年级2班 同组
00:06 +29: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: identityKey 分组键 「初中二年级」这类夹了「中」的写法要保留学段前缀
00:06 +30: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: identityKey 分组键 识别不出时带 ? 前缀，便于保留策略跳过淘汰
00:06 +31: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: pathSegment 供云同步目录使用（必须是纯 ASCII） 年级前缀映射成 ASCII
00:06 +32: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: pathSegment 供云同步目录使用（必须是纯 ASCII） 「小学」前缀会被丢掉，只剩年级数字
00:06 +33: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: pathSegment 供云同步目录使用（必须是纯 ASCII） 纯数字年级班级保持原样
00:06 +34: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: pathSegment 供云同步目录使用（必须是纯 ASCII） 识别不出时落到 _unsorted
00:06 +35: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: pathSegment 供云同步目录使用（必须是纯 ASCII） 结果不含 WebDAV 禁止的字符，也不含非 ASCII
00:06 +36: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: planRetention 保留策略（最旧 1 份 + 最新 5 份） 7 份：保留 6、淘汰中间那 1 份
00:06 +37: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: planRetention 保留策略（最旧 1 份 + 最新 5 份） 恰好 6 份：一份都不淘汰
00:06 +38: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: planRetention 保留策略（最旧 1 份 + 最新 5 份） 少于 6 份：一份都不淘汰
00:06 +39: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: planRetention 保留策略（最旧 1 份 + 最新 5 份） 最旧的一份始终被保留（这就是「最初始的那一份」）
00:06 +40: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: planRetention 保留策略（最旧 1 份 + 最新 5 份） 最新的一份始终被保留
00:06 +41: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: planRetention 保留策略（最旧 1 份 + 最新 5 份） 不同年级/班级互不影响
00:06 +42: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: planRetention 保留策略（最旧 1 份 + 最新 5 份） 三年二班 与 3年2班 混排时视为同一组
00:06 +43: /home/runner/work/Smart-classroom/Smart-classroom/test/roster_manager_test.dart: planRetention 保留策略（最旧 1 份 + 最新 5 份） 识别不出年级班级的文件永不淘汰
00:07 +44: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 音效目录存在且包含全部预期文件
00:07 +45: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 每个 wav 都是可播放的 PCM 文件 add_member.wav
00:07 +46: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 每个 wav 都是可播放的 PCM 文件 click.wav
00:07 +47: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 每个 wav 都是可播放的 PCM 文件 delete_member.wav
00:07 +48: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 每个 wav 都是可播放的 PCM 文件 draw_result.wav
00:07 +49: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 每个 wav 都是可播放的 PCM 文件 draw_roll.wav
00:07 +50: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 每个 wav 都是可播放的 PCM 文件 draw_start.wav
00:07 +51: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 每个 wav 都是可播放的 PCM 文件 score_down.wav
00:07 +52: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 每个 wav 都是可播放的 PCM 文件 score_up.wav
00:07 +53: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 每个 wav 都是可播放的 PCM 文件 sync_complete.wav
00:07 +54: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 每个 wav 都是可播放的 PCM 文件 sync_fail.wav
00:07 +55: /home/runner/work/Smart-classroom/Smart-classroom/test/assets_test.dart: 每个 wav 都是可播放的 PCM 文件 timer_end.wav
00:07 +56: /home/runner/work/Smart-classroom/Smart-classroom/test/http_date_test.dart: IMF-fixdate（主流格式） 解析出正确的 UTC 时间
00:07 +57: /home/runner/work/Smart-classroom/Smart-classroom/test/http_date_test.dart: IMF-fixdate（主流格式） 一位数日期与前后空白
00:07 +58: /home/runner/work/Smart-classroom/Smart-classroom/test/http_date_test.dart: IMF-fixdate（主流格式） 月份大小写不敏感
00:07 +59: /home/runner/work/Smart-classroom/Smart-classroom/test/http_date_test.dart: IMF-fixdate（主流格式） 十二月的边界
00:07 +60: /home/runner/work/Smart-classroom/Smart-classroom/test/http_date_test.dart: RFC 850 与 asctime 兼容 RFC 850 两位年份按 50 年窗口解释
00:07 +61: /home/runner/work/Smart-classroom/Smart-classroom/test/http_date_test.dart: RFC 850 与 asctime 兼容 asctime 格式
00:07 +62: /home/runner/work/Smart-classroom/Smart-classroom/test/http_date_test.dart: 非法输入不崩溃 空串、垃圾串、越界字段都返回 null
00:07 +63: /home/runner/work/Smart-classroom/Smart-classroom/test/http_date_test.dart: 非法输入不崩溃 ISO-8601 走兜底解析
00:08 +64: /home/runner/work/Smart-classroom/Smart-classroom/test/update_service_test.dart: 版本号归一化 去掉开头的 v
00:08 +65: /home/runner/work/Smart-classroom/Smart-classroom/test/update_service_test.dart: 版本号归一化 只去掉开头那一个 v，不误伤中间字符
00:08 +66: /home/runner/work/Smart-classroom/Smart-classroom/test/update_service_test.dart: 版本号归一化 去掉构建号后缀
00:08 +67: /home/runner/work/Smart-classroom/Smart-classroom/test/update_service_test.dart: 版本比较 逐段按数字比较，1.10 大于 1.9
00:08 +68: /home/runner/work/Smart-classroom/Smart-classroom/test/update_service_test.dart: 版本比较 缺失段按 0 处理
00:08 +69: /home/runner/work/Smart-classroom/Smart-classroom/test/update_service_test.dart: 版本比较 当前版本低于最新版本时返回负数
00:08 +70: /home/runner/work/Smart-classroom/Smart-classroom/test/update_service_test.dart: 版本比较 非法段不会让比较抛异常
00:08 +71: /home/runner/work/Smart-classroom/Smart-classroom/test/update_service_test.dart: 版本比较 预发布后缀只比较主版本
00:08 +72: /home/runner/work/Smart-classroom/Smart-classroom/test/update_service_test.dart: 下载页地址使用 v 前缀
00:08 +73: /home/runner/work/Smart-classroom/Smart-classroom/test/textbook_index_test.dart: (setUpAll)
00:08 +73: /home/runner/work/Smart-classroom/Smart-classroom/test/textbook_index_test.dart: 顶层是对象，且至少包含小学/初中/高中
00:08 +74: /home/runner/work/Smart-classroom/Smart-classroom/test/textbook_index_test.dart: 每个学段都符合 科目/版本/[文件] 三层结构
00:08 +75: /home/runner/work/Smart-classroom/Smart-classroom/test/textbook_index_test.dart: 教材总数不低于 1900，且路径不为空
00:08 +76: /home/runner/work/Smart-classroom/Smart-classroom/test/textbook_index_test.dart: 下载地址把中文路径编码成 ASCII
00:08 +77: /home/runner/work/Smart-classroom/Smart-classroom/test/textbook_index_test.dart: (tearDownAll)
00:09 +77: /home/runner/work/Smart-classroom/Smart-classroom/test/duration_input_test.dart: parseSeconds 小数分钟
00:09 +78: /home/runner/work/Smart-classroom/Smart-classroom/test/duration_input_test.dart: parseSeconds 分:秒
00:09 +79: /home/runner/work/Smart-classroom/Smart-classroom/test/duration_input_test.dart: parseSeconds 时:分:秒
00:09 +80: /home/runner/work/Smart-classroom/Smart-classroom/test/duration_input_test.dart: parseSeconds 空串、乱写、非正数都返回 0
00:09 +81: /home/runner/work/Smart-classroom/Smart-classroom/test/duration_input_test.dart: parseSeconds 小数秒四舍五入
00:09 +82: /home/runner/work/Smart-classroom/Smart-classroom/test/duration_input_test.dart: format 小时为 0 时省略
00:09 +83: /home/runner/work/Smart-classroom/Smart-classroom/test/gh_proxy_service_test.dart: 原始地址只在候选末尾兜底
00:09 +84: /home/runner/work/Smart-classroom/Smart-classroom/test/gh_proxy_service_test.dart: 镜像优先时，原始地址仍在最后
00:09 +85: /home/runner/work/Smart-classroom/Smart-classroom/test/gh_proxy_service_test.dart: 非 raw 地址原样返回，不拼接镜像
00:09 +86: /home/runner/work/Smart-classroom/Smart-classroom/test/gh_proxy_service_test.dart: 单镜像转换可指定序号且不越界
00:09 +87: /home/runner/work/Smart-classroom/Smart-classroom/test/gh_proxy_service_test.dart: 镜像列表不含已知失效域名
00:10 +88: /home/runner/work/Smart-classroom/Smart-classroom/test/score_history_test.dart: peekLast 只看不取
00:10 +89: /home/runner/work/Smart-classroom/Smart-classroom/test/score_history_test.dart: undoLast 取出最新一条，并支持连续撤销
00:10 +90: /home/runner/work/Smart-classroom/Smart-classroom/test/score_history_test.dart: 记录按时间倒序（最新在前）
00:10 +91: /home/runner/work/Smart-classroom/Smart-classroom/test/score_history_test.dart: 超过上限后丢弃最旧的，防止内存无限增长
00:10 +92: /home/runner/work/Smart-classroom/Smart-classroom/test/score_history_test.dart: recentRecords 只暴露最近 50 条
00:10 +93: /home/runner/work/Smart-classroom/Smart-classroom/test/score_history_test.dart: clear 之后队列为空
00:10 +94: /home/runner/work/Smart-classroom/Smart-classroom/test/score_history_test.dart: delta 正负判断
00:10 +95: All tests passed!
```
