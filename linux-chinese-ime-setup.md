# Linux 中文输入法配置指南（fcitx5 + RIME 雾凇拼音 + 万象语法模型）

> 本文档对应本机 2026-12-09 实际配置并已验证通过的环境：
> Ubuntu 24.04 LTS / GNOME / X11 / fcitx5 5.1.7 / fcitx5-rime 5.1.4 / librime 1.10。
> 重装系统后照本文逐步执行即可恢复到相同状态。

---

## 0. 一句话说明这套是什么

**fcitx5（输入法框架）+ RIME（输入法引擎）+ 雾凇拼音（词库/方案）+ 万象 LTS 语法模型（预训练 n-gram 语言模型）**

关键点：候选词的排序由一个 **384MB 的预训练语言模型**按上下文打分，所以长句可以整句直接上屏，不需要逐字挑选。模型是装好即用的静态文件，不依赖长期使用去"学习"你。

---

## 1. 快捷键（最常用的先记住）

| 快捷键 | 作用 | 说明 |
|---|---|---|
| **`Ctrl + Space`** | **中英文切换** | fcitx5 全局切换（rime ↔ 键盘） |
| **`Shift`（轻按一下）** | 中/英切换 | RIME 内部 `中 / Ａ` 状态切换，IM 仍然是 Rime |
| `-` / `=` | 候选翻页 | 上一页 / 下一页 |
| `1` – `9` | 选择候选词 | 每页 9 个 |
| `Space` | 上屏第一个候选 | 整句时直接上屏整句 |
| `F4` | 方案选单 | 切换输入方案/开关 |
| `Ctrl + Shift + 3` | 中英标点切换 | `，。` ↔ `,.` |
| `Ctrl + Shift + 4` | 简繁切换 | |
| `Esc` | 取消当前输入 | |

补充：因为设置了 `ActiveByDefault=True`，**新打开的窗口默认就是中文状态**，不需要每次按 Ctrl+Space。

---

## 2. 前置检查

```bash
# 发行版与桌面会话类型
lsb_release -a
echo "$XDG_CURRENT_DESKTOP  $XDG_SESSION_TYPE"   # 期望 ubuntu:GNOME  x11

# 当前输入法框架
im-config -n          # 期望输出 fcitx5
echo "$GTK_IM_MODULE $QT_IM_MODULE $XMODIFIERS"
# 期望 fcitx fcitx @im=fcitx
```

> 如果是 Wayland 会话，Rime 也能用，但部分 Electron 应用可能出现候选框不跟随的问题；本机是 X11，无此问题。

---

## 3. 安装软件包

```bash
sudo apt update
sudo apt install -y \
  fcitx5 fcitx5-chinese-addons fcitx5-config-qt \
  fcitx5-frontend-gtk3 fcitx5-frontend-gtk4 \
  fcitx5-frontend-qt5 fcitx5-frontend-qt6 \
  fcitx5-rime librime-plugin-octagram librime-plugin-lua
```

各包作用：

| 包 | 作用 |
|---|---|
| `fcitx5` | 输入法框架本体 |
| `fcitx5-frontend-*` | 让 GTK/Qt 程序能接入 fcitx5（漏装会导致某些程序打不出中文） |
| `fcitx5-rime` | RIME 引擎的 fcitx5 封装（`/usr/lib/.../fcitx5/librime.so`） |
| `librime-plugin-octagram` | **语法模型插件**，没有它 `.gram` 文件不会生效 |
| `librime-plugin-lua` | 雾凇拼音的 Lua 脚本（纠错提示等）依赖 |

> Ubuntu 24.04 的 librime 是 1.10（包名 `librime1t64`，会自动装上）。
> 其他发行版包名不同：Arch 用 `fcitx5-rime librime`（octagram 需从 AUR），Fedora 用 `fcitx5-rime` + `librime-octagram`。

把 fcitx5 设为默认输入法框架：

```bash
im-config -n fcitx5
```

> 执行后**注销重新登录**一次，确保环境变量生效。

---

## 4. 部署雾凇拼音词库

```bash
RIME="$HOME/.local/share/fcitx5/rime"
mkdir -p "$RIME/build"

# 取词库（约 66MB）
cd /tmp
rm -rf rime-ice
git clone --depth 1 https://github.com/iDvel/rime-ice.git

# 拷贝方案、词库、脚本、简繁转换数据
cp -r rime-ice/cn_dicts rime-ice/en_dicts rime-ice/opencc rime-ice/lua "$RIME"/
cp rime-ice/*.yaml rime-ice/custom_phrase.txt "$RIME"/
```

拷贝完成后 `~/.local/share/fcitx5/rime/` 里应该有 `rime_ice.schema.yaml`、`default.yaml`、`cn_dicts/`、`opencc/` 等。

> 如果这个目录之前已经跑过 fcitx5，里面会有旧的 `build/` 和 `*.userdb/`，建议先改名备份，避免旧缓存干扰。

---

## 5. 下载万象 LTS 语法模型（384MB）

**国内网络注意**：GitHub 的 release 资源域名（`objects.githubusercontent.com`）在国内经常不通，`curl` 会卡住。用万象官方的 CNB 镜像：

```bash
cd "$HOME/.local/share/fcitx5/rime"
curl -L --retry 3 -o wanxiang-lts-zh-hans.gram \
  "https://cnb.cool/amzxyz/rime-wanxiang/-/releases/download/model/wanxiang-lts-zh-hans.gram"
```

校验（重要）：

```bash
ls -l wanxiang-lts-zh-hans.gram          # 应为 383928364 字节
head -c 16 wanxiang-lts-zh-hans.gram     # 应显示 Rime::Grammar/1.0
```

备用下载地址（GitHub 能通时）：

```
https://github.com/amzxyz/RIME-LMDG/releases/download/LTS/wanxiang-lts-zh-hans.gram
```

> 简体用 `zh-hans`，繁体用 `zh-hant`，只差一个字母；填错的表现是"语法模型静默不生效"，不会报错。

---

## 6. 写两个补丁文件

### 6.1 `~/.local/share/fcitx5/rime/default.custom.yaml`

每页候选数从雾凇默认的 5 改为 9（接近 Windows）：

```yaml
# encoding: utf-8
patch:
  menu/page_size: 9
```

### 6.2 `~/.local/share/fcitx5/rime/rime_ice.custom.yaml`

挂载语法模型（这几行是"下一个字排序变准"的核心）：

```yaml
# encoding: utf-8
patch:
  grammar:
    language: wanxiang-lts-zh-hans
    collocation_max_length: 6
    collocation_min_length: 2
    collocation_penalty: -14
    non_collocation_penalty: -6
    weak_collocation_penalty: -100
    rear_penalty: -18
  translator/contextual_suggestions: false
  translator/max_homophones: 8
```

---

## 7. 离线构建词库

```bash
rime_deployer --build "$HOME/.local/share/fcitx5/rime" /usr/share/rime-data
```

- 约 30 秒，无输出即成功（有错误会打印到 stderr）。
- 构建完成后 `build/rime_ice.table.bin` 约 60MB。
- 校验补丁是否生效：

```bash
grep -A3 "^grammar:" ~/.local/share/fcitx5/rime/build/rime_ice.schema.yaml
grep "page_size" ~/.local/share/fcitx5/rime/build/default.yaml
```

> 这一步只是为了先建好缓存、避免第一次输入时卡顿；跳过它，fcitx5 启动时也会自己构建。

---

## 8. 配置 fcitx5 使用 Rime

### ⚠️ 关键坑

**fcitx5 运行时会在退出时回写 `profile` 文件。** 直接改配置文件会被覆盖，必须先退出 fcitx5 再改。

```bash
fcitx5-remote -e          # 退出 fcitx5
sleep 2
pgrep -x fcitx5 || echo "已退出"
```

### 8.1 `~/.config/fcitx5/profile`

```ini
[Groups/0]
Name=Default
Default Layout=us
# Default Input Method
DefaultIM=rime

[Groups/0/Items/0]
Name=keyboard-us
Layout=

[Groups/0/Items/1]
Name=rime
Layout=

[Groups/0/Items/2]
Name=pinyin
Layout=

[GroupOrder]
0=Default
```

> 注意上面 `Default Input Method` 那行是注释，真正的键是下一行 `DefaultIM=rime`。
> `pinyin` 保留在列表里作为备用；要用它可以在 `fcitx5-configtool` 里把默认输入法改回拼音，或直接把 `rime` 从列表移除。

### 8.2 `~/.config/fcitx5/config`

让新窗口默认处于中文状态（不加这个，每开一个新窗口都要按一次 Ctrl+Space）：

```ini
[Behavior]
ActiveByDefault=True
```

### 8.3 启动

```bash
fcitx5 -d
```

---

## 9. 验证

```bash
# 1) 进程在跑
pgrep -ax fcitx5

# 2) 聚焦任意输入框后，当前输入法应为 rime
fcitx5-remote -n          # 期望 rime
fcitx5-remote             # 期望 2（输入法激活）

# 3) 语法模型是否真的加载进进程
P=$(pgrep -x fcitx5)
grep -c "\.gram" /proc/$P/maps    # 期望 1

# 4) 实际打字
#    在任意输入框打：nihaoshijie  → 应出「你好世界」
#    打：womendeyanjiuzhuyaojizhongzaiyuyanmoxing → 应出「我们的研究主要集中在语言模型」
```

第 3 步是最可靠的判据：`.gram` 文件出现在进程的 `/proc/<pid>/maps` 里，说明语言模型已经 mmap 进内存、真正在参与排序。

---

## 10. 常见问题

| 现象 | 原因与处理 |
|---|---|
| 候选框里是方框/乱码 | 缺中文字体：`sudo apt install fonts-noto-cjk` |
| 打不出中文，`fcitx5-remote -n` 显示 `keyboard-us` | 输入法没激活：按一次 `Ctrl+Space`；或检查 `ActiveByDefault=True` |
| 新窗口总是英文 | 见 8.2 |
| 中文能打但排序很笨、长句识别差 | `.gram` 没加载：检查文件名/大小/`/proc/<pid>/maps` |
| `Ctrl+Space` 无反应 | 检查 `~/.config/fcitx5/config` 里有没有误配 `TriggerKey` |
| 某些程序（微信/WPS/Electron）打不出中文 | 漏装 `fcitx5-frontend-gtk3/gtk4/qt5/qt6` |
| 第一次输入卡 1–2 秒 | 正常，384MB 模型首次读入页缓存；之后不会 |
| 想把每页候选改回 5 | 改 `default.custom.yaml` 的 `menu/page_size`，重新部署 |

重新部署命令（改完任意 yaml 后都要执行）：

```bash
rime_deployer --build "$HOME/.local/share/fcitx5/rime" /usr/share/rime-data
fcitx5 -r -d
```

---

## 11. 备份与迁移

整套输入法配置 = 两个目录：

```bash
# 备份（约 500MB，主要是语法模型）
tar czf ~/rime-backup.tar.gz -C ~/.local/share/fcitx5 rime
cp ~/.config/fcitx5/profile ~/.config/fcitx5/config ~/fcitx5-conf-backup/

# 恢复
tar xzf ~/rime-backup.tar.gz -C ~/.local/share/fcitx5
```

换机器时把这两个目录搬过去即可，不需要重新下载模型（前提是架构一致、librime 版本相近）。

---

## 12. 回退 / 卸载

```bash
# 只切回原来的 fcitx5 拼音：把 profile 里 DefaultIM 改回 pinyin，或在 fcitx5-configtool 里移除 Rime
fcitx5-configtool

# 彻底卸载
sudo apt remove --purge fcitx5-rime librime-plugin-octagram librime-plugin-lua
rm -rf ~/.local/share/fcitx5/rime
rm -f ~/.config/fcitx5/profile ~/.config/fcitx5/config
```

---

## 13. 可选的 fcitx5 自带拼音调优

如果暂时不用 Rime、想先让自带拼音好用一点，改 `~/.config/fcitx5/conf/pinyin.conf`：

```ini
# 每页候选数（3–10）
PageSize=10
# 打开联想/预测
Prediction=True
```

---

## 14. 一次性脚本（可选）

把第 3–9 步串起来的脚本，**执行前请先看懂每一段**：

```bash
#!/usr/bin/env bash
set -euo pipefail

RIME="$HOME/.local/share/fcitx5/rime"

sudo apt update
sudo apt install -y fcitx5 fcitx5-chinese-addons fcitx5-config-qt \
  fcitx5-frontend-gtk3 fcitx5-frontend-gtk4 fcitx5-frontend-qt5 fcitx5-frontend-qt6 \
  fcitx5-rime librime-plugin-octagram librime-plugin-lua
im-config -n fcitx5

mkdir -p "$RIME/build"
cd /tmp && rm -rf rime-ice
git clone --depth 1 https://github.com/iDvel/rime-ice.git
cp -r rime-ice/cn_dicts rime-ice/en_dicts rime-ice/opencc rime-ice/lua "$RIME"/
cp rime-ice/*.yaml rime-ice/custom_phrase.txt "$RIME"/

cd "$RIME"
curl -L --retry 3 -o wanxiang-lts-zh-hans.gram \
  "https://cnb.cool/amzxyz/rime-wanxiang/-/releases/download/model/wanxiang-lts-zh-hans.gram"

cat > "$RIME/default.custom.yaml" <<'EOF'
patch:
  menu/page_size: 9
EOF

cat > "$RIME/rime_ice.custom.yaml" <<'EOF'
patch:
  grammar:
    language: wanxiang-lts-zh-hans
    collocation_max_length: 6
    collocation_min_length: 2
    collocation_penalty: -14
    non_collocation_penalty: -6
    weak_collocation_penalty: -100
    rear_penalty: -18
  translator/contextual_suggestions: false
  translator/max_homophones: 8
EOF

rime_deployer --build "$RIME" /usr/share/rime-data

# profile 必须在 fcitx5 退出后写
fcitx5-remote -e || true
sleep 2
cat > "$HOME/.config/fcitx5/profile" <<'EOF'
[Groups/0]
Name=Default
Default Layout=us
DefaultIM=rime

[Groups/0/Items/0]
Name=keyboard-us
Layout=

[Groups/0/Items/1]
Name=rime
Layout=

[Groups/0/Items/2]
Name=pinyin
Layout=

[GroupOrder]
0=Default
EOF

cat > "$HOME/.config/fcitx5/config" <<'EOF'
[Behavior]
ActiveByDefault=True
EOF

fcitx5 -d
echo "完成。聚焦输入框按 Ctrl+Space，打 nihaoshijie 应出「你好世界」。"
```

---

## 附：为什么不用搜狗 / ibus

- **搜狗输入法 Linux 版**：官方多年未维护，对 Wayland、新版 Qt/GTK 兼容差，词库也旧。
- **ibus-libpinyin**：能用，但候选排序、词库覆盖和响应速度都不如 fcitx5 + Rime。
- **fcitx5 自带拼音**：有语言模型但模型和词库都小，长句和生词明显弱于雾凇 + 万象模型。

Rime 的优点：开源、离线、无广告、无账号、配置完全可复现——也就是本文能一字不差地照着重装。
