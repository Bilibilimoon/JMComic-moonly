# JM_moonly_version 开发文档（moonly）

> 最后更新：2026-12-20｜适用分支：`moonly`｜代码基线：`v2.7.16`（`47daf94`）｜维护者：参与本仓库的 agent 与用户
> 定位：团队成员（含后续 agent）接手开发的第一入口。动手前先读本文件，尤其是 §7 需求状态与 §8 开发约定。

## 1. 文档定位与维护约定

- 本文件是 JM_moonly_version（moonly 分支）的长期开发文档，供后续 agent 与用户共用；**任何 agent 动手前先读本文件**。
- 维护责任：每个功能完成、方案拍板、阻塞解除或架构调整后，当轮责任人必须更新 §7 的“状态/下一步”和 §9 的变更记录；不要另建平行状态文档。
- 状态词统一：**待讨论**（方案未定）、**待确认**（缺用户信息/授权）、**待开始**、**进行中**、**阻塞**（有明确阻塞点）、**已完成**、**较后阶段**。不得把未验证的事标为已完成。
- 需求原话：§7 的“要点”来自 lead 转述，非逐字原话；取得用户原话后可原样补录并保留日期。不得把推测写成用户要求。
- 证据标注：初始版本由只读调研整理（源码阅读 + grep + git 状态），**测试未实跑**；凡标“未实跑/静态判断”的结论，动代码前/后都需实测并在 §9 记录命令与结果。
- 相关路径：源码 `src/jmcomic/`；测试 `tests/test_jmcomic/`；工作流 `usage/`、`.github/workflows/`；配置与模板 `assets/option/`；文档 `assets/docs/sources/tutorial/`；发版脚本 `.github/release.py`；本文件 `docs/moonly/DEVELOPMENT.md`。

## 2. 项目速览

- 项目：`jmcomic` 2.7.16（Python 下载器 / API 封装，基于 jmcomic 2.7.16，上游 hect0x7/JMComic-Crawler-Python）；支持网页端与移动端 API、同步/异步、批量下载、插件与 Feature 导出。
- 远程与分支策略：`origin` = 你的 fork（Bilibilimoon/JMComic-moonly，当前分支上游）；`upstream` = 官方仓库 hect0x7/JMComic-Crawler-Python。约定 **`master` = 上游镜像，`moonly` = 个人开发分支**；日常开发在 `moonly`，上游同步时以 `upstream/master` 为准更新镜像，再同步进 `moonly`（同步命令与推送时机由用户/lead 决定；当前仅有该策略约定）。
- 当前状态（2026-12-20 更新）：分支 `moonly`（跟踪 `origin/moonly`）；HEAD `02cb681`（= 上游 `47daf94` / `v2.7.16` + 开发文档提交，已推送 `origin/moonly`）；`master` / `origin/master` / `upstream/master` 仍在 `47daf94`。调研时无独有提交；当前唯一独有提交是 `docs: 建立 moonly 开发文档并记录项目调研`。
- 版本与入口：`__version__` 单源在 `src/jmcomic/__init__.py:5`（`2.7.16`）；console scripts：`jmcomic = jmcomic.cli:main`、`jmv = jmcomic.cli:view_main`；`python -m jmcomic` 亦可。
- 约束：Python >= 3.10（README 推荐 3.14）；核心依赖 `curl-cffi>=0.11.2`、`pillow`、`pycryptodome`、`pyyaml`；重依赖/可选能力走 extras/插件（见 §5、§8）。
- 本项目没有现成图形界面（无“多选/获取信息按钮/状态栏”，见 §7 R1）；当前分支 `moonly` 不在 CI 的 `push dev` 触发条件内（见 §3）。

## 3. 环境与测试

**本机现状（2026-12-20 调研）**
- 调研时（已过时）：系统 Python 3.11.13 缺 `curl_cffi` 等，`PYTHONPATH=src python -c 'import jmcomic'` 报 `ModuleNotFoundError: No module named 'curl_cffi'`（`src/jmcomic/jm_async_client.py:18`）。
- **环境已就绪（2026-12-20）**：仓库内已建 `.venv`（Python 3.11.13，已被 .gitignore 忽略）；执行 `.\.venv\Scripts\python.exe -m pip install -r .github\requirements-dev.txt -e . -i https://pypi.tuna.tsinghua.edu.cn/simple` 成功，`import jmcomic` → `2.7.16`（pip exit=0）。已跑离线基线：`cd tests && ..\.venv\Scripts\python.exe -m unittest test_jmcomic.test_jm_dir_rule test_jmcomic.test_workflow_download test_jmcomic.test_jm_download_manifest` → **Ran 31 tests in 0.210s — OK**。在线集成测试仍未实跑；下列在线/离线分组仍是基于测试基类与 fixture 的静态判断。
- 运行测试/命令请统一使用 `.venv\Scripts\python.exe`（勿污染系统 Python）。
- 依赖安装（`CONTRIBUTING.md:26-32`）：
```bash
uv venv
uv pip install -r .github/requirements-dev.txt -e ./
```
- 或使用 pip：`python -m pip install -r .github/requirements-dev.txt && python -m pip install -e ./`
- `.github/requirements-dev.txt`（9 行）：`curl_cffi>=0.11.2`、`PyYAML`、`Pillow`、`psutil`、`pycryptodome`、`rich`、`jm-view-server`、`zhconv`、`img2pdf`。**不含** `pikepdf`、`py7zr`、`pyzipper`、`browser_cookie3`、`jmcomic-calibre` 等可选插件依赖；相关用例需另装。
- 测试框架：标准库 `unittest`（`tests/test_jmcomic/` 下 `test_*.py`；无 pytest）。`tests/test_jmcomic/__init__.py` 导入时 `os.chdir(project_dir)` 并设 stdout/stderr 为 UTF-8；`JmTestConfigurable(:100)` 读 `JM_OPTION_PATH_TEST`（失败回退仓库不存在的 `./assets/option/option_test.yml`）并 `build_jm_client(cache='level_option')`；`JmAsyncTestConfigurable(:173)` 强制 API 实现并同时建同步/异步客户端做对拍；文件内提供 `http_response`、`mock_option` 等辅助。
- 常用命令：`cd tests && python -m unittest`（全量；`CONTRIBUTING.md:48-50` 亦写 `uv run python -m unittest`）；离线排查可指定模块，如 `cd tests && python -m unittest test_jmcomic.test_jm_dir_rule`。
- 在线测试分组（继承 `JmTestConfigurable/JmAsyncTestConfigurable`，会真实访问 JM 网络；静态判断、未实跑）：`test_jm_api.py`、`test_jm_client.py`、`test_jm_async_client.py`、`test_jm_async_api.py`、`test_jm_cli.py`、`test_jm_custom.py`、`test_jm_async_custom.py`、`test_jm_feature.py`、`test_jm_plugin.py`、`test_jm_async_plugin.py`、`test_jm_async_feature.py`。CI 为它们配置 `JM_OPTION_PATH_TEST=./assets/option/option_test_api.yml`（HTML 工作流为 `option_test_html.yml`）。
- 离线测试分组（fake/离线快照/临时目录，不依赖 JM 网络；仍会 `import jmcomic` 顶层，核心依赖须齐全；静态判断、未实跑）：`test_jm_dir_rule.py`、`test_workflow_download.py`、`test_jm_release.py`、`test_jm_download_manifest.py`、`test_jm_download_progress.py`（部分需 rich）、`test_jm_task_context.py`、`test_jm_runtime.py`、`test_jm_exception.py`、`test_jm_html_domains.py`、`test_jm_image_decode.py`、`test_jm_api_resilience.py`、`test_jm_cancellation.py`、`test_jm_checkin.py`、`test_jm_album_favorite.py`、`test_jm_discovery.py`、`test_jm_auth_expired.py`、`test_jm_favorite.py`、`test_jm_user_extra.py`、`test_jm_async_html_client.py`（约 `:908` 有一处真实环境用例，`skipUnless`）、`test_jm_week.py`。
- CI 测试触发（`.github/workflows/test_api.yml`、`test_html.yml`）：`schedule` 每日 `0 0 * * *`、`workflow_dispatch`、`push` 到 **`dev`** 且改动命中 `paths`（`src/**/*.py`、`tests/**/*.py`、`.github/requirements-dev.txt`、对应 workflow、`option_test_*.yml`）；schedule 只跑 Python 3.13，其余事件矩阵 3.10/3.11/3.13/3.14；流程为装 requirements-dev → `pip install -e ./` → `cd ./tests/ && python -m unittest`，超时 5 分钟。**推送 `moonly` 不会自动触发 test workflow**；需手动 `workflow_dispatch` 或在 `dev` 运行。`download.yml` 的 push 触发则没有分支过滤（见 §8）。
- 其他工作流测试：`benchmark.yml`（push/PR `master` 命中 `**/*async*.py` 或 workflow 本身、dispatch；运行 `usage/benchmark_async_vs_sync.py` 并上传报告）；`export_favorites.yml`（仅 dispatch，inputs `IN_JM_USERNAME/IN_JM_PASSWORD/IN_ZIP_PASSWORD` 等；运行 `usage/workflow_export_favorites.py`，上传 90 天 artifact）。
- 建议验证顺序（待依赖安装后执行，并把真实结果写入 §9）：先离线子集回归；再设 `JM_OPTION_PATH_TEST=./assets/option/option_test_api.yml` 跑在线集成；涉及 `pikepdf/pyzipper/py7zr/browser_cookie3/jmcomic-calibre` 等插件能力的用例装齐依赖后单跑。**未执行前保持“未实跑”标记。**

## 4. 架构地图与关键调用链

### 4.1 模块速查（覆盖全部 19 个 `.py`）

| 范围 | 关键文件与职责 |
|---|---|
| 入口与顶层 API | `__init__.py`（版本、导出、自动注册）、`__main__.py`、`cli.py`（`JmcomicUI`/`JmViewUI`）、`api.py`（`download_album/download_photo/download_batch` 及 async、`new_downloader`） |
| 配置与注册表 | `jm_config.py`（`JmModuleConfig`、默认 option、域名、常量、`jm_log`）、`jm_option.py`（`JmOption`、`DirRule`、客户端工厂、登录、插件调度） |
| 下载调度 | `jm_downloader.py`（`BaseDownloader/JmDownloader`、`DownloadResult/BatchResult`、`DownloadManifest`、`DownloadCallback`）、`jm_async_downloader.py`（`JmAsyncDownloader`） |
| 实体模型 | `jm_entity.py`（`DetailEntity`、`JmAlbumDetail`、`JmPhotoDetail`、`JmImageDetail`、分页模型；命名规则取字段） |
| 客户端与解析 | `jm_client_interface.py`（接口、响应包装、分页生成器）、`jm_client_impl.py`（`JmHtmlClient/JmApiClient/PhotoConcurrentFetcherProxy`）、`jm_async_client.py`（Async 镜像）；`jm_toolkit.py`（`JmcomicText/JmPageTool/JmImageTool/JmCryptoTool/CommentParser`） |
| 扩展机制 | `jm_plugin.py`（`JmOptionPlugin` + 21 内置插件）、`jm_feature.py`（`Feature/PluginFeature/FeatureChain`、`Feature.export_*`） |
| 运行时与支撑 | `jm_task_context.py`（`JTC`、`DownloadControl`、`jm_task_context`）、`jm_runtime.py`（`JmRuntime` 分级线程池）、`jm_exception.py`（异常体系、`ExceptionTool`、监听器）、`common.py`（路径清洗、`AdvancedDict`、`PackerUtil`、代理、`Postman` 传输层） |

### 4.2 下载主链路（同步；异步镜像）

```text
jmcomic <ids...>
  -> cli.JmcomicUI.main (:104) -> parse_arg (:41) / parse_raw_id (:85)
  -> jm_task_context(...) -> create_option(option) 或 JmOption.default()
  -> enable_download_progress (:254，rich 可用时自动挂载 download_progress)
  -> fallback_unwritable_base_dir (:204，cwd 不可写则改用系统下载目录/主目录)
  -> run (:276) -> api.download_album / api.download_photo（多 ID 自动转 download_batch）
  -> _execute_sync_download (:50)：自动登录 -> jm_task_context -> dler.add_features(extra)
  -> JmDownloader.download_album (:545) / download_photo (:572)
       -> client.get_album_detail / get_photo_detail（由 option.build_jm_client 创建）
       -> before_photo -> 线程池逐图 download_by_image_detail
            -> image.save_path = option.decide_image_filepath(image) -> client.download_by_image_detail
            -> after_image（download_success_dict、回调、after_image 插件）
       -> after_photo -> [album] after_album（导出插件/Feature 在此触发）
  -> 返回 DownloadResult（manifest 记录图片与导出文件）；多 ID 返回 BatchResult
```
- 关键点：`JmcomicUI` 名字带 UI，但只是 argparse 命令行封装。`run(:276)` 在同时有 album 与 photo 时用两个线程分别下载，任一失败 `sys.exit(1)`。`--dry-run` 只调用 `DownloadProgressPlugin.preview`，不发网络/不写文件，且与 `--no-progress` 冲突。`--option` 缺省读 `JM_OPTION_PATH`，否则 `JmOption.default()`。
- `download_album(id)`/`download_photo(id)`：单 ID 返回 `DownloadResult`；传入可迭代多 ID 走 `download_batch`（`api.py:123`），去重保序，每项独立任务上下文，失败项记入 `BatchResult.failed` 而不中断其他项；取消/并发由 `DownloadControl` 与 `JmRuntime` 控制（见 §6）。
- **搜索/详情/评论 API**：客户端由 `option.new_jm_client()`（默认 `impl='api'` → `JmApiClient`；可 `html` → `JmHtmlClient`）或 `option.new_jm_async_client()` 创建。搜索 `client.search(search_query, page, main_tag, order_by, time, category, sub_category, year=None, month=None)` / `search_gen(...)`；详情 `get_album_detail(album_id)`、`get_photo_detail(photo_id, fetch_album=True, fetch_scramble_id=True)`；评论 `album_comment(video_id, comment, originator='', status='true', comment_id=None)`（发评/回复）、`album_pagination(jm_id, page=1, series=1, with_ad_wcm=1, need_total=True)` 及 `*_gen` 分页生成器、`delete_comment(...)`（API 端）；另有 `like_album/favorite_folder/album_tracking/week_filter/serialization/latest/hot_tags` 等。CLI 没有搜索/评论子命令。
- **CLI 入口**：`jmcomic`（下载；位置 `id_list`，`--option`、`--no-progress`、`--dry-run`）与 `jmv`（`JmViewUI`，`cli.py:317`；位置 `texts` 可多车号/链接/含数字文本，`--option`、`--json`、`-y/--yes`；只查询不下载，`--json` 内部临时关 `jm_log` 并输出单车对象/多车数组）。JSON 结构组装见 `JmViewUI.album_to_dict`（`cli.py:404`）。
- **GitHub Actions 入口**：`download.yml`（push 命中 3 个 path + dispatch；下载 ID 写在脚本 `jm_albums/jm_photos` 或环境变量，无表单 inputs）与 `download_dispatch.yml`（仅 dispatch，带 `JM_ALBUM_IDS/.../PDF_OPTION` 表单）最终都运行 `usage/workflow_download.py`；`release_auto.yml`（push master 且提交以 `v` 开头）/`release.yml`（手动、仅 master）调用 `.github/release.py`；`test_api.yml`/`test_html.yml` 见 §3；`benchmark.yml`、`export_favorites.yml`、`close_specific_pr.yml` 见 §3/§8。

## 5. 插件体系与配置

### 5.1 注册、配置与执行

- 基类 `JmOptionPlugin`（`src/jmcomic/jm_plugin.py:24`）：子类声明 `plugin_key`、`plugin_dependencies`（可覆写 `required_dependencies_for(kwargs)`），实现 `invoke(**kwargs)`（异步可选 `async_invoke`，默认 `asyncio.to_thread` 调 `invoke`）。
- 注册：`src/jmcomic/__init__.py` 通过 `register_jmcomic_component` 自动收集包内 `JmOptionPlugin` 子类；手动注册用 `JmModuleConfig.register_plugin(Cls)`（`jm_config.py:637`；工作流压缩插件即运行时注册）。
- 配置：YAML `plugins.<事件>` 为列表，每项 `{plugin: <plugin_key>, kwargs: {...}}`，可加 `valid`/`safe`/`log`；事件包括 `after_init`、`before_album`、`before_photo`、`before_image`、`after_image`、`after_photo`、`after_album`、`main`、`after_download`（`after_download` 由 `usage/workflow_download.py:293` 显式调用）。
- 执行：`option.call_all_plugin(group, **extra)`（`jm_option.py:931`）→ `invoke_plugin`（`:954`）：合并/展开 kwargs（`${ENV}` 由 `fix_kwargs` 展开，`extra` 覆盖同名参数）→ `build(option)` → `invoke(**kwargs)`；异步用 `call_all_plugin_async`/`invoke_plugin_async`。参数校验失败抛 `PluginValidationException`，按 `valid` 策略 `ignore/log/raise`（默认取 `plugins.valid='log'`）；其他 `JmcomicException` 记录后重抛。
- 依赖检查：`plugins.dependencies_strategy` 默认 `failed-fast`，可选 `auto-install`、`ignore-only-log`；`check_plugins_dependencies`（`:900`）在启动时检查。缺失可选库应抛带解决建议的 `PluginValidationException`。
- 导出类插件的公共工具：`default_export_filename_rule(is_album)`、`collect_export_images(...)`（优先取本次 `download_success_dict`，否则按目录扫描）、`decide_filepath(album, photo, filename_rule, suffix, base_dir, dir_rule_dict)`、`decide_password`（支持 `encrypt.password` 与 `type=random` 随机密码）、`execute_deletion`/`delete_original_file`、`wait_until_finish`。


**最小插件配置示例（`option.yml` 片段）**
```yaml
plugins:
  after_init:
    - plugin: download_progress
      kwargs:
        terminal_log_lines: 6
  after_album:
    - plugin: img2pdf
      kwargs:
        pdf_dir: ./output
        filename_rule: '[JM{Aid}]{Atitle}'
        delete_original_file: true
```

### 5.2 内置插件速查（21 个；均在 `src/jmcomic/jm_plugin.py`）

| # | plugin_key | 类:行 | 用途 / 关键 kwargs |
|---|---|---|---|
| 1 | `login` | `JmLoginPlugin:441` | 强制登录写回 auth/同步缓存；`username, password, impl` |
| 2 | `usage_log` | `UsageLogPlugin:466` | psutil 周期打印 CPU/内存/线程；`interval, enable_warning, warning_*`；依赖 psutil |
| 3 | `find_update` | `FindUpdatePlugin:564` | 按 `album_id→photo_id` 只下新章节；`after_init`；调用 `download_album` |
| 4 | `zip` | `ZipPlugin:611` | ZIP/7z 打包；`zip_dir, suffix='zip', filename_rule, delete_original_file, encrypt`；加密需 pyzipper（或 py7zr） |
| 5 | `client_proxy` | `ClientProxyPlugin:780` | 包装 `new_jm_client`；`proxy_client_key, whitelist`；`photo_concurrent_fetcher_proxy` 提升移动端取图并发 |
| 6 | `image_suffix_filter` | `ImageSuffixFilterPlugin:805` | 只保留 `allowed_orig_suffix` 内原后缀，其他 `image.skip` |
| 7 | `send_qq_email` | `SendQQEmailPlugin:830` | SMTP SSL 发信；`msg_from, msg_to, password, title, content` |
| 8 | `log_topic_filter` | `LogTopicFilterPlugin:861` | 日志 topic 白名单；`whitelist` |
| 9 | `download_progress` | `DownloadProgressPlugin:1263` | rich 终端进度条与日志面板；`log_file, terminal_log_lines, log_dir, enable_log_file`；CLI 自动启用；`preview` 供 `--dry-run` |
| 10 | `auto_set_browser_cookies` | `AutoSetBrowserCookiesPlugin:1574` | 从浏览器 cookie 取登录项；`browser, domain`；依赖 browser_cookie3 |
| 11 | `favorite_folder_export` | `FavoriteFolderExportPlugin:1637` | 收藏夹导出 CSV；`save_dir, zip_enable, zip_filepath, zip_password, max_retry`；加密用系统 `7z` |
| 12 | `img2pdf` | `Img2pdfPlugin:1836` | 整本/单章 PDF；`pdf_dir, filename_rule, dir_rule, encrypt, delete_original_file`；依赖 img2pdf，加密需 pikepdf |
| 13 | `long_img` | `LongImgPlugin:1941` | Pillow 纵拼 PNG 长图；`img_dir, filename_rule, dir_rule, delete_original_file` |
| 14 | `jm_server` | `JmServerPlugin:2045` | 启动外部 jm-view-server 本地浏览；`password, base_dir, run`；依赖外部包；单例 |
| 15 | `subscribe_album_update` | `SubscribeAlbumUpdatePlugin:2205` | 追更检查/下载新章/可选邮件；`album_photo_dict, email_notify, download_if_has_update, auto_update_after_download` |
| 16 | `skip_photo_with_few_images` | `SkipPhotoWithFewImagesPlugin:2265` | 图片数少于 `at_least_image_count` 时跳过章节；单例 |
| 17 | `delete_duplicated_files` | `DeleteDuplicatedFilesPlugin:2296` | MD5 去重报告/删除；`limit, delete_original_file`（默认仅报告） |
| 18 | `replace_path_string` | `ReplacePathStringPlugin:2355` | 保存路径字符串替换；`replace` |
| 19 | `advanced_retry` | `AdvancedRetryPlugin:2386` | 已废弃占位（重试已内置客户端） |
| 20 | `download_cover` | `DownloadCoverPlugin:2396` | 下载封面；`dir_rule`（必填）、`size`（如 `_3x4`） |
| 21 | `calibre_metadata` | `CalibreMetadataPlugin:2437` | 生成 `metadata.opf`（可选 `cover.jpg`）；`dir_rule, fields, include_cover`；依赖 jmcomic-calibre；非 EPUB |

### 5.3 配置与 `dir_rule` / 命名

- `JmOption` 默认结构（`jm_config.py:551` `DEFAULT_OPTION_DICT`）：`log`、`auth{username,password,cookies,user_id,jwt_token}`、`dir_rule{rule, base_dir, normalize_zh}`、`download{cache, image{decode, suffix}, threading{image, photo}}`、`client{impl, async_impl, cache, domain, retry_times:5, postman{type:'curl_cffi', meta_data{...}}}`、`plugins{valid:'log', dependencies_strategy:'failed-fast', ...}`。默认 `dir_rule.rule='Bd / Pname'`、`base_dir` 为 cwd；`${ENV}` 在 auth、插件 kwargs、部分配置中展开。示例：`assets/option/option_workflow_download.yml`。
- `dir_rule.rule` 语法（`DirRule`，`jm_option.py:60`）：首段 `Bd` 是 `base_dir`（首段非 `Bd` 自动前置）；含 `/` 按 `/` 切分，否则含 `_` 按 `_` 切分，否则单段；含 `{` 的段按 f-string 用实体合并属性渲染；以 `A`（album）或 `P`（photo）开头的段按字段取 `DetailEntity` 属性；`only_album_rules`（`decide_album_root_dir`）遇到 photo 段即停止，`decide_image_save_dir` 得到完整路径；非 `Bd` 段经 `fix_windir_name` 清洗非法字符；`normalize_zh` 可选繁简转换（zhconv，失败回退）。
- 字段：`A*` 取 album 属性（如 `Aid/Atitle/Aauthor/Apage_count/Aviews/Alikes/Acomment_count/Aupdate_date/Apub_date/Adescription`），`P*` 取 photo 属性（如 `Pid/Ptitle/Pauthor/Pindex/Pname`），也可用 `{Aid}` 等 f-string 写法；可扩展点 `AFIELD_ADVICE/PFIELD_ADVICE`（`jm_config.py`）。默认目录 `Bd / Pname`；workflow 默认 `Bd / Aauthor / Atitle / Pindex`（`assets/option/option_workflow_download.yml:6`，可用 env `DIR_RULE` 覆盖）。
- 图片保存路径：`JmOption.decide_image_filepath(image)`（`jm_option.py:333`）= `decide_image_save_dir(photo)` + `fix_windir_name(decide_image_filename(image))` + `decide_image_suffix(image)`；`decide_image_filename(:297)` 取 `image.filename_without_suffix`（JM 原始 `img_file_name`，默认不含 JM 号）；后缀默认取原后缀（`download.image.suffix` 可统一覆盖，gif 保持原后缀）。路径清洗与长度限制见 `common.py:87`（`fix_windir_name`）、`JmModuleConfig.VAR_FILE_NAME_LENGTH_LIMIT=100`。
- 导出默认文件名（`JmOptionPlugin.default_export_filename_rule(:154)`）：整本 `[JM{Aid}]{Atitle}`，单章 `[JM{Pid}]{Ptitle}`；可被各插件 `filename_rule` 覆盖。workflow PDF 默认（`usage/workflow_download.py:364`）：整本 `[JM{Aid}] {Atitle}`，单章 `[JM{Aid}] 第{Pindex}章-JM{Pid}-{Ptitle}`；`PDF_NAME_RULE` 可覆盖。默认输出目录为 `dir_rule.base_dir`（插件可设 `pdf_dir/zip_dir/img_dir`）。
- 命名变更提醒：2.7.15 修复过“自定义 `{...}` 组合目录导致 ZIP、下载清单、去重找不到目录”的 bug（`CHANGELOG.md:59`）。新增/修改命名、导出、清单、清理、去重时不要硬编码层数或目录格式，一律通过 `album.save_path/photo.save_path/image.save_path` 与成功记录工作。

## 6. 导出与结果

- 单 ID 下载返回 `DownloadResult`（`jm_downloader.py:438`）：`detail`（album/photo 实体）、`downloader`、`manifest`、`duration`；便捷属性 `album`/`photo`。`manifest`（`DownloadManifest:73`）含 `image_filepath_list`、`export_filepath_dict`、`duration`，用 `get_export_filepath_list('pdf'|'zip'|'png')` 查询导出文件。
- 多 ID 返回 `BatchResult`（`:475`）：`succeeded`（按输入顺序）、`failed`（字典：ID→异常）、`total`、`all_succeeded`；可迭代成功项、`result['123']` 按 ID 取、`len`；`download_batch` 去重保序且单项失败不中断。异步有对应 `download_album_async/download_photo_async/download_batch_async`。
- 失败与取消：部分图片/章节失败抛 `PartialDownloadFailedException`，其 `downloader.download_failed_image/download_failed_photo` 为 `(实体, 异常)` 列表；取消用 `DownloadControl.cancel`，异常为 `DownloadCancelledException`（带已完成结果与未完成 ID）；单图失败回调可覆写 `DownloadCallback.on_image_failed(image, error)`（同步/异步）。API/HTML 客户端内置重试与域名切换，可用 `client.retry_times` 配置。
- 现有导出实现：`img2pdf`（PDF；依赖 img2pdf，加密用 pikepdf）、`zip`（zip/zip AES/7z；标准库/pyzipper/py7zr）、`long_img`（Pillow 纵向拼 PNG）、`calibre_metadata`（仅 metadata.opf + 可选 cover.jpg，依赖 jmcomic-calibre）；`Feature.export_pdf/export_zip/export_long_img`（`jm_feature.py:173` 起）把常用导出封装为 `extra=Feature.export_pdf`（支持 `+`/`|`/列表组合与自定义 kwargs；通过任务 `download_type` 自动在 `after_album` 或 `after_photo` 触发）。示例：`download_album('123', option, extra=Feature.export_pdf)`。
- **EPUB 现状**：全仓无 EPUB/MOBI/AZW 生成或转换实现；唯一与电子书生态相关的是 `calibre_metadata`（生成 OPF，不是 EPUB）；测试 `tests/test_jmcomic/test_jm_download_manifest.py:369-423` 仅把 `cbz` 作为 zip 自定义 `suffix` 的示例。新增 EPUB 需自行开发（见 R3）。
- 结果可靠性要点：`download_success_dict` 是导出插件与清单的可信来源（记录本次成功/缓存命中的图片）；`delete_original_file=True` 的删除动作只针对本次成功导出的文件；`after_image` 阶段新增的处理（如工作流图片压缩）需正确更新 `image.save_path` 并保持后续阶段记录一致。

## 7. 当前个性化需求清单与状态

> 状态截至 2026-12-20；要点为 lead 转述的用户需求，非逐字原话。开发顺序与优先级由用户/lead 确认；未拍板前不要直接实现阻塞或待讨论项。

**状态总览**

| 编号 | 需求 | 状态 |
|---|---|---|
| R1 | 批量获取信息失败自动重试 | 阻塞（待确认“获取信息”来源） |
| R2 | 下载文件名可选加 JM 号 | 待开始（先确认展示形式） |
| R3 | 导出 EPUB | 待讨论（开发前先议方案） |
| R4 | MCP 服务 | 较后阶段（待讨论） |
| R5 | 后续需求 | 待讨论（占位） |


### R1 批量获取信息：失败自动重试 —— **阻塞（待用户确认“获取信息”来源）**
- 要点：对“获取信息”的批量操作，遇到失败需要自动重试。
- 阻塞点：仓库内**未找到**“获取信息按钮”“状态栏”或类似图形界面/代码；无法确定该“获取信息”指现有入口、计划新增的界面，还是外部工具/下游项目里的功能。需用户确认后再定方案。
- 现有最接近机制（不能当作该需求已存在）：`jmv`（`JmViewUI`，`cli.py:317`）支持一次查询多个车号/链接/混合文本并 `--json` 输出，逐 album 调 `get_album_detail`，没有独立“重试/状态栏”实现；`download_batch`/`BatchResult` 提供批量下载与失败收集；`client.retry_times:5` 与域名切换重试属于客户端请求层；`DownloadProgressPlugin`/`usage_log` 是终端进度与资源状态反馈。
- 下一步：向用户确认来源与验收标准；盘点重试语义时区分“读信息失败重试”与“下载重试/写操作不重试”（见 §8）。
- **2026-12-20 新线索（待用户确认）**：`tonquer/JMComic-qt`（禁漫天堂 PC 客户端，PySide6/Qt）的“批量下载”窗口（`ui/ui_download_some.ui`）有 `获取信息` 按钮（`loadInfoButton`）与“状态”列；`src/view/download/download_some_view.py` 的 `Start()` 目前会调用 3 次 `StartGetBookInfo()`，`OpenBookBack` 失败后不回队重试。其 `src/requirements_nosr.txt` 固定 `jmcomic==2.6.20`。若用户确认使用的是该软件，R1 应改在 JMComic-qt 仓库，而非本库。

### R2 下载文件名可选加 JM 号 —— **待开始（先确认展示形式）**
- 要点：下载得到的文件，其文件名支持**可选地**加上 JM 号。
- 现状：下载图片默认沿用 JM 原始 `img_file_name`（`JmImageDetail.filename_without_suffix`，不含 JM 号）；目录与导出默认名已在部分场景包含 JM 号（见 §5.3）。
- 动手前确认：是指图片本身文件名、目录名，还是 PDF/ZIP/长图导出名（或全部可配）；“可选”的配置键与默认值；期望格式示例（前缀 `[JM123]`、后缀、分隔符、album 用 `Aid`/photo 用 `Pid` 等）。
- 相关位置与风险：`JmOption.decide_image_filename(:297)`/`decide_image_filepath(:333)`/`decide_image_suffix(:304)`、`JmImageDetail`；必须回归验证缓存命中、`DownloadManifest`、导出记录、`workflow_image_compress`、去重、删除原图及自定义 `dir_rule`。

### R3 导出 EPUB —— **待讨论（开发前先讨论方案）**
- 要点：支持将下载内容导出为 EPUB 电子书。
- 现状：无 EPUB 实现（见 §6），最接近的是 `calibre_metadata`（OPF+可选封面）与可自定义 `suffix` 的 zip 插件（测试中的 `cbz` 示例）；现有导出骨架为 `img2pdf/long_img/zip` 与 `Feature`。
- 需讨论：输出粒度（整本/单章）、元数据与封面取值（实体 `authors/tags/actors/works/description` 与封面 URL 等）、EPUB 库选型与是否作为可选插件依赖（`plugin_dependencies` + `valid` 报错）、默认命名是否沿用 `[JM{Aid}]{Atitle}`/`[JM{Pid}]{Ptitle}`、输出目录/`delete_original_file` 行为、可靠性与测试策略。结论确定后再实现为 `JmOptionPlugin` 或 `Feature`。

### R4 MCP 服务 —— **较后阶段（待讨论）**
- 要点：为 moonly 版本的 jmcomic 提供 MCP 服务；排在 R1–R3 之后。
- 现状：本仓库无 MCP 代码；README 提到配套独立项目 `jmcomic-ai`（Skills/MCP/CLI），与本项目自建 MCP 的关系和复用方式待确认。不要默认引入其依赖或代码。

### R5 后续需求 —— **待讨论（占位）**
- 用户后续补充的需求按 `R6、R7...` 续编号，记录：要点（尽量原话）、状态、阻塞/待确认、涉及模块、验收标准与验证方式；完成时同步 §9。

## 8. 开发约定与坑

- **先问再做**：R1 阻塞未解除、R3 方案未拍板前不要凭推测实现；需求不明先向 lead/用户提问并列出选项，不要替用户删减需求。
- **测试**：新功能/修复补 `tests/test_jmcomic/` 下的 unittest 用例，离线优先（mock/fake/临时目录）；涉及真实网络/域名的归入集成测试并标注配置依赖。提交前至少跑离线子集并记录真实结果；本仓库当前基线未实跑，首次跑需说明。
- **日志**：业务代码用 `jm_log(topic, msg)`（`src/jmcomic/jm_config.py` 的 `JmModuleConfig.jm_log`），异常对象可直接传给 `jm_log`；不要手拼 `traceback.format_exc()` 或私自添加 `【】` 头。`jmv --json` 等机器输出需保持 stdout 纯净（参考 `JmViewUI.main` 临时关闭日志的做法）。
- **异常**：预期业务错误走 `ExceptionTool.raises(...)`/`raises_resp(...)` 抛 `JmcomicException` 子类，以触发 `ExceptionListener`；插件参数/依赖错误用 `PluginValidationException`；不要随意 `raise Exception(...)`。新增取消路径遵循 `DownloadControl`/`JmTaskContext`。
- **插件与可选依赖**：重依赖放入 `[plugins]` extras 与 `plugin_dependencies`/`required_dependencies_for`，缺失时给出明确可操作的报错；不要把 pikepdf/py7zr/pyzipper/browser_cookie3/jmcomic-calibre 等加进核心依赖。`.github/requirements-dev.txt` 如新增测试必需依赖，要说明原因。
- **`dir_rule` 不能硬编码**：目录/文件名可为 `Bd`、`A*`/`P*`、f-string 混合、任意层级，album 与 photo 规则还不同（`only_album_rules` 截断）。新代码用 `album.save_path`/`photo.save_path`/`image.save_path`/`decide_*`/`collect_export_images` 与 `DownloadManifest`，不要写死 `Bd / Pname` 或目录层数（2.7.15 曾修复自定义 `{...}` 目录导致 ZIP/清单/去重找不到目录）。
- **写操作不能自动重试**：非幂等写操作（收藏切换、建/删收藏夹、发评/回复/删评等）已特意关闭自动重试（`CHANGELOG.md:26/53`），避免重复提交或收藏状态反转；新增写接口沿用此设计。不要给写接口加回自动重试。
- **工作流坑**：① `download.yml`/`download_dispatch.yml` 若仓库不是 `hect0x7/JMComic-Crawler-Python` 且分支不是 `master`，会尝试从上游拉取并**覆盖 `usage/workflow_download.py`**（`continue-on-error`）；本地改这个脚本可能被覆盖，`close_specific_pr.yml` 也会自动关闭只改该脚本且 PR 标题不含 `feat`/`fix` 的 PR。② `download.yml` 的 push 触发没有分支过滤（改动 `.github/workflows/download.yml`、`usage/workflow_download.py`、`assets/option/option_workflow_download.yml` 即命中 paths），在 `moonly` 上推送这三个文件也可能触发下载工作流，推送前确认。③ `download_dispatch.yml` 的 `IMAGE_SUFFIX` 描述写 `download.cache.suffix`，脚本实际写 `option.download.image.suffix`（以代码为准）。④ `IMAGE_QUALITY<100` 才注册工作流压缩插件；默认 100 不压缩；多帧跳过；PNG 仅在 PDF 模式下转 JPEG 后压缩。⑤ 测试 workflow 的 push 仅 `dev` 生效（§3）。
- **分支与发版**：`CONTRIBUTING.md` 约定功能/修复 PR 指向 `dev`，纯文档指向 `docs`，普通 PR 不得指向 `master`（`master` 仅接收 `dev→master` 发版 PR）。发版需同时更新 `__version__`、`CHANGELOG.md` 同版本 `## [x.y.z] - YYYY-MM-DD` 段落，且 `master` 提交标题必须为 `vX.Y.Z: 摘要`；`release.py` 严格校验唯一段落/版本一致，失败则 `release_auto.yml` 不发布；自动失败时按 CONTRIBUTING 补普通修正提交，再手动运行 `Manual Release & Publish`（`release.yml`，仅 master）。
- **本地分支**：当前 `moonly` 与上游同提交、无独有改动；默认不要改远程/upstream 配置，不主动 push/切分支/发版，除非需求明确授权。
- **沟通与证据**：中文沟通；不要用 emoji 堆砌；结论要有证据（实跑/退出码/文件位置），不知道就说不知道，未验证不要写“已完成”。代理流量有限，默认不走代理（见全局约定）。

## 9. 变更记录

格式：`日期｜类型｜变更摘要｜涉及文件｜验证/证据`；新记录追加在表首行。未实跑测试的改动必须注明“未实跑”。

| 日期 | 类型 | 变更摘要 | 涉及文件 | 验证/证据 |
|---|---|---|---|---|
| 2026-12-20 | 调研与文档建立 | 只读调研 jmcomic 2.7.16（moonly @ 47daf94）：模块职责、调用链、插件、配置/命名、导出、测试与 CI、界面检索；建立本开发文档并登记 R1–R5 | `docs/moonly/DEVELOPMENT.md`（新增；未改源码/配置） | 静态阅读 + grep + `git status/rev-parse`；**未安装依赖、测试未实跑** |
| 2026-12-20 | 文档提交 | 初版开发文档提交并推送（`02cb681`） | `docs/moonly/DEVELOPMENT.md` | commit `02cb681` → `origin/moonly`；push exit=0 |
| 2026-12-20 | 环境与基线 | 建 `.venv` 并安装 dev 依赖 + editable jmcomic；跑 3 个离线测试模块 | `.venv/`（未入库），无源码改动 | pip exit=0，`import jmcomic` → 2.7.16；unittest **Ran 31 tests OK**；在线测试未跑 |
| 2026-12-20 | 线索 | 找到与用户描述一致的“获取信息/状态/批量下载”界面：tonquer/JMComic-qt（依赖 jmcomic==2.6.20 使用本库）；待用户确认是否为所用软件 | 仅文档 | GitHub 代码搜索 + 读取 `ui/ui_download_some.ui`、`src/view/download/download_some_view.py`、`src/requirements_nosr.txt` |

## 10. 给下一个 agent 的接手清单

- [ ] 先读本文件 §7 与 §8；向 lead 确认本轮可推进的需求：R1 仍阻塞（需用户确认“获取信息”来源），R3 需先讨论方案，勿擅自开工；R2 先确认文件名格式与作用范围。
- [ ] `git status`、`git branch --show-current`、`git rev-parse HEAD` 核对状态（写本文件时：`moonly`、`02cb681`）；未经明确授权不切分支、不改远程、不 push、不发版。
- [ ] 安装 dev 依赖（§3）；先跑离线测试子集并记录真实退出码/结果到 §9；在此之前不得引用任何“已通过”的测试结论（初始基线未实跑）。
- [ ] 读相关源码与教程：`src/jmcomic/jm_option.py`（`DirRule`/`JmOption`）、`jm_downloader.py`、`jm_plugin.py`、`jm_feature.py`、`cli.py`、`api.py`、`assets/docs/sources/tutorial/13_export_and_feature.md`、`2_command_line.md`。
- [ ] 设计时优先复用：批量 `download_batch`/`BatchResult`、`jmv` 的 `album_to_dict` 信息结构、`Feature`/`JmOptionPlugin`、`collect_export_images`/`DownloadManifest`、`DownloadControl`。
- [ ] 任何涉及路径/命名/导出的改动：逐项回归缓存命中、清单、导出、压缩、去重、删除原图、自定义 `dir_rule`（`Bd`、`A*`/`P*`、f-string、混合层级），并验证 R2/R3 的额外场景。
- [ ] 需要新依赖时：尽量作为可选插件依赖并保留缺失时报错与安装提示；同步更新依赖说明与测试；不要默认依赖代理或联网下载素材。
- [ ] 完成后：补离线优先测试与教程文档；更新 §7 对应需求状态、§9 追加变更记录；在给 lead 的回复中列出改动文件、真实运行的验证命令与结果（实跑/未实跑），不要只写“已完成”。
- [ ] 不要把本文件当成用户原话记录：R1–R5 要点是转述；拿到用户确认后补充原话要点、日期与结论。
