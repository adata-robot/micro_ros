## v1.0.0 — 2026-10-06

| | |
|---|---|
| Imported | 2025-11-12, as a source snapshot without upstream git history |

| Package | Version | Origin |
|---|---|---|
| `micro_ros_agent` | 1.0.0 | [micro-ROS/micro-ROS-Agent](https://github.com/micro-ROS/micro-ROS-Agent) 3.0.6 |
| `micro_ros_msgs` | 1.0.0 | [micro-ROS/micro_ros_msgs](https://github.com/micro-ROS/micro_ros_msgs) 3.0.1 |
| `micro_xrce_dds_agent_vendor` | 1.0.0 | in-house ament wrapper, tracking eProsima Micro-XRCE-DDS-Agent 2.4.2 |

| Bundled source (not a ROS package) | Version | Origin |
|---|---|---|
| `Micro-XRCE-DDS-Agent/` | 2.4.2 | [eProsima/Micro-XRCE-DDS-Agent](https://github.com/eProsima/Micro-XRCE-DDS-Agent) |

This repository collects the open-source micro-ROS pieces the AMR needs for the
serial link to the STM32 CCU. Two of the three ROS packages come from upstream
micro-ROS at the releases listed above; `micro_xrce_dds_agent_vendor` is our own
ament vendor wrapper, and `Micro-XRCE-DDS-Agent/` is eProsima's source tree
vendored into the repository rather than fetched at build time.

This is the first tag cut on this repository, and the start of our own version
line. All three packages now share the single version `1.0.0`, and our version
numbers are **not comparable** with the upstream micro-ROS numbers they replace.

Our changes on top of upstream:

- Vendor the Micro-XRCE-DDS-Agent source into the repository and build it from
  the sibling directory, instead of having CMake clone it from GitHub at build
  time. Builds no longer need network access.
- Add `micro_xrce_dds_agent_vendor`, an ament vendor package that builds the
  bundled agent with the AMR's feature set (system Fast DDS and Fast CDR, no
  CED or P2P profile, library only).
- Add a README covering the ROS 2 host to STM32 CCU serial link and how to run
  the agent inside the container.
- Ignore build output at the repository level instead of per package.
- Reset all three `package.xml` versions to `1.0.0`.

Notes:

- The upstream `CHANGELOG.rst` files inside `micro_ros_agent` and
  `micro_ros_msgs` are left untouched. They are upstream's history and stop at
  the releases we imported (3.0.6 and 3.0.1). Our tags are recorded only in
  this file.
- Package versions go **downwards** (3.0.6 / 3.0.1 / 2.4.2 → 1.0.0). If these
  packages are ever deployed as `.deb` via bloom/apt, an already-installed
  higher version will not be upgraded to 1.0.0 automatically — purge first, or
  use `--allow-downgrades`. Building from source is unaffected.
- The `v1.0.0` tag itself predates this file, so this entry was written after
  the tag was cut. The tag is not moved.

本 repo 收集 AMR 與 STM32 CCU 進行序列通訊所需的開源 micro-ROS 元件。三個 ROS
套件中有兩個來自上游 micro-ROS，版本如上表；`micro_xrce_dds_agent_vendor` 是我們
自行撰寫的 ament vendor 套件，`Micro-XRCE-DDS-Agent/` 則是把 eProsima 的原始碼直接
收進 repo，而非在編譯時才抓取。

這是本 repo 第一次打 tag，也是我們自有版本線的起點。三個套件現在統一為 `1.0.0`，
我們的版號與它們原本的上游 micro-ROS 版號**不可互相比較**。

我們在上游之上的修改：

- 把 Micro-XRCE-DDS-Agent 原始碼收進 repo，改由同層目錄編譯，不再讓 CMake 在
  編譯時從 GitHub clone。編譯不再需要網路。
- 新增 `micro_xrce_dds_agent_vendor` ament vendor 套件，以 AMR 需要的設定編譯
  內附的 agent（使用系統的 Fast DDS 與 Fast CDR，關閉 CED 與 P2P profile，只產生
  函式庫）。
- 新增 README，說明 ROS 2 主機與 STM32 CCU 的序列連線方式，以及如何在容器內執行
  agent。
- 改在 repo 層級忽略編譯產物，不再逐套件設定。
- 三個 `package.xml` 版本全部重設為 `1.0.0`。

注意事項：

- `micro_ros_agent` 與 `micro_ros_msgs` 內的上游 `CHANGELOG.rst` 保持不動。那是
  上游的歷史，停在我們匯入的版本（3.0.6 與 3.0.1）。我們自己的 tag 只記在本檔案。
- 套件版號是**往下走**的（3.0.6 / 3.0.1 / 2.4.2 → 1.0.0）。若日後透過 bloom/apt
  以 `.deb` 佈署，已安裝較高版本的機器不會自動升級到 1.0.0 — 需先移除，或使用
  `--allow-downgrades`。從原始碼編譯不受影響。
- `v1.0.0` tag 早於本檔案，本節是在 tag 打完之後補寫的。tag 不會被移動。
