# DoubaoKey 发布步骤

工程目录：`D:\Data\Study\Project\MicYou-VoiceKey-Doubao`
当前版本：**v1.0.1**（v1.0.0 误用左 Alt，v1.0.1 修正为右 Alt；仓库已建好并推送）

> 本项目参考 MicYou-VoiceKey 的发布规范：市场仓库只提交 manifest + 缩略图 + 源码，不提交二进制；二进制由 GitHub Actions 从源码交叉编译并挂到 Release。

---

## 一、仓库准备（首次）

```powershell
cd D:\Data\Study\Project\MicYou-VoiceKey-Doubao
git init -b main
git remote add origin https://github.com/zzzzzy2k/MicYou-VoiceKey-Doubao.git
```

> ⚠️ 若 GitHub 操作卡住，先查代理：`git config --global --get-regexp proxy` 和 `env | grep -i proxy`。
> 本机直连可用，代理是多余的一层；必要时 `env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY git push`。

## 二、CI 自动构建发布

`.github/workflows/release.yml` 已就位：推 `v*` 标签即自动在 CI runner 上用 zig 从源码编译 `doubaokey.dll`、打包 `plugin.zip`、创建 Release 并上传 `plugin.zip` + `plugin.json`。

发新版流程：

```powershell
cd D:\Data\Study\Project\MicYou-VoiceKey-Doubao
# 1) 同步版本号三处：plugin.json 的 version、src/voicekey.c 的 PLUGIN_VERSION、market 里的 plugin.json + src
# 2) 提交
git add -A; git commit -m "vX.Y.Z: ..."; git push origin main
# 3) 打 tag 触发 CI（tag 名以 v 开头）
git tag -a vX.Y.Z -m "DoubaoKey vX.Y.Z"; git push origin vX.Y.Z
```

> `releases/latest/download/plugin.zip` 有 CDN 缓存，刚发完短时间内可能仍指向旧版，属正常。

## 三、给插件市场提 PR

市场仓库：https://github.com/MicYou-Dev/MicYou-Plugins
贡献要求：https://github.com/MicYou-Dev/MicYou-Plugins/blob/main/CONTRIBUTING.md

**提交目录**：`market\plugin\dev.zzzzzy2k.doubaovoicekey\`，里面只有 5 个文件（无二进制）：

```
plugin.json
preview.png          # 640×360
README.md
src/voicekey.c
src/micyou_plugin_abi.h
```

提 PR 前先确认：`plugin.json` 里的 `downloadUrl` / `updateUrl` 指向本仓库 Releases，且 `id` = `dev.zzzzzy2k.doubaovoicekey`。

### 命令行提法

```powershell
git clone https://github.com/zzzzzy2k/MicYou-Plugins.git
cd MicYou-Plugins
New-Item -ItemType Directory -Force plugin\dev.zzzzzy2k.doubaovoicekey\src
Copy-Item D:\Data\Study\Project\MicYou-VoiceKey-Doubao\market\plugin\dev.zzzzzy2k.doubaovoicekey\* `
          plugin\dev.zzzzzy2k.doubaovoicekey\ -Recurse -Force
git add plugin/dev.zzzzzy2k.doubaovoicekey
git commit -m "Add plugin dev.zzzzzy2k.doubaovoicekey (DoubaoKey)"
git push
# 然后到 GitHub 对 MicYou-Dev/MicYou-Plugins 开 PR
```

> CI 会自动重新生成 `index.json` 和根 README 表格，不用手动改。

## 四、市场 PR 评估（2026-12-06）

参考：https://github.com/MicYou-Dev/MicYou-Plugins/blob/main/CONTRIBUTING.md

规范要求：
1. 目录 `plugin/<反向域名 ID>/`，我们的是 `plugin/dev.zzzzzy2k.doubaovoicekey/`
2. `plugin.json` 必须通过 `micyou plugin validate`
3. **`micyou plugin package <目录> -o plugin.zip`，把 zip 放同目录**（本机没有 micyou-cli）
4. 可选 `README.md`、`preview.png`（建议 640×360，我们已按此规格）
5. 源码开源、`repository` 字段写仓库地址、能力声明与实际调用一致、版本 semver 递增

⚠️ 实证：市场上现有的 `dev.denlist.voicekey` 目录里**也没有 plugin.zip**（只有 README/plugin.json/preview.png/src），说明第 3 步在实践中可能由 CI 处理或未严格执行。提 PR 前建议先看 `index.json` 的生成逻辑，或直接在 PR 里说明「按现有 VoiceKey 目录的同构方式提交」。

当前市场目录 `market/plugin/dev.zzzzzy2k.doubaovoicekey/` 已有 5 个文件（无二进制），与现有 VoiceKey 条目结构一致。若维护者要求 zip，可从 Release 下载 v1.0.1 的 `plugin.zip` 放入同目录补提。

## 五、本机验证记录

| 项目 | 结果 |
| --- | --- |
| `plugin.json` 字段校验 | ✅ id=`dev.zzzzzy2k.doubaovoicekey`，version=1.0.0，entry=`doubaokey.dll`，keys=`alt` |
| `loadprobe.exe`（复刻宿主加载链） | ✅ RESULT: PASS |
| `hostsim.exe`（假宿主注入验证，断言只按 Alt） | ✅ 12 passed / 0 failed；捕获 vk=0xA4（VK_LMENU），无其他按键注入；灵敏化后特意在 `streaming=false` 下验证仍能触发 |
| market 包与主目录一致性 | ✅ plugin.json / README / preview.png / src 全部一致 |
| 本地 plugin.zip | ✅ `out/plugin.zip`（59,180 B），6 个文件全在根：doubaokey.dll / plugin.json / panel.html / README.md / LICENSE / preview.png，可直接用 MicYou「从文件安装插件」导入 |
| GitHub Actions 构建 | ✅ v1.0.0 / run 47624535748、v1.0.1 / run 47625840427 均全绿；Release 资产 `plugin.zip` + `plugin.json` |
| CI 产物实测 | ✅ 下载 Release 的 DLL 跑 loadprobe PASS / hostsim 12/12；静音窗口 1.8s；钩子按 `LLKHF_EXTENDED` 过滤，排除其他进程注入的左 Alt 噪声 |
| 右 Alt 修正（v1.0.1） | ✅ 实测 `vk=0xA5`（VK_RMENU）；反向用例（假宿主给 `"alt"`）4 项失败，护栏有效 |

## 六、本地构建（windows + mingw64 或 zig）

```powershell
# mingw64 gcc（本机已装，D:\Program Files\mingw64\bin）
gcc -shared -O2 -Wall -Wextra -o out/dev.zzzzzy2k.doubaovoicekey/doubaokey.dll src/voicekey.c -Isrc
gcc -municode -O2 -o dist/loadprobe.exe test/loadprobe.c -Isrc
gcc -municode -O2 -o dist/hostsim.exe  test/hostsim.c  -Isrc
.\dist\loadprobe.exe
.\dist\hostsim.exe
```
