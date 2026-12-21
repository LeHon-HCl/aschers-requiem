# 灰烬余晖（Aschers' Requiem）

Minecraft 1.7.10 · Forge 10.13.4.1614 的核科技主题整合包，以 HBM 的核科技（HBM-NTM 1.0.27_X5896）为核心，搭配 HQM 任务书提供章节式引导。

当前版本：**v0.3.0 · 序章 + 第一章 + 第二章体验版**

## 下载

前往 [Releases](../../releases/latest) 下载 `aschers-requiem-v0.3.0-cf.zip`（约 107 MB，CurseForge 整合包格式，可直接拖入 PCL2 窗口安装）。

## 环境要求

- Windows 64 位
- Java 8（64 位）
- 启动器：PCL2（推荐，支持直接拖入 zip 安装；其他支持 1.7.10 Forge 的启动器也可手动安装）

## 安装步骤

1. 把 `aschers-requiem-v0.3.0-cf.zip` **直接拖进 PCL2 窗口**，等待它识别为整合包。
2. 确认安装后，PCL2 会自动下载 Minecraft 1.7.10 与 Forge 10.13.4.1614，并把包内 `overrides/`（mods、config、光影等）释放到版本「灰烬余晖」。
3. 启动游戏前确认使用 **Java 8（64 位）**，且不要添加 `-Dfile.encoding=UTF-8`。
4. 进入游戏后**新建世界**，进入存档会自动收到任务书；打开任务书即可看到序章、第一章与第二章任务（开启版本隔离时中文显示最稳妥）。

手动安装（可选）：zip 内 `overrides/` 就是完整的 `mods/`、`config/`、`falsepattern/`、`resourcepacks/`、`shaderpacks/` 与 `options.txt`，可自行解压到隔离的版本目录。

## 内容

- 游戏版本：Minecraft 1.7.10 / Forge 10.13.4.1614
- 核心 mod：HBM 的核科技（HBM-NTM 1.0.27_X5896）、HQM 任务书（The Journey 4.4.4）、Iron Backpacks、Storage Drawers
- 辅助 mod（共 27 个 jar，全部随包内置）：NotEnoughItems、JourneyMap 小地图、Mouse Tweaks、Inventory Tweaks、ShoulderSurfing、Waila/Wawla、SmoothFont、InputFix、I18nUpdateMod、AromaBackup、Angelica 等
- 任务共 57 个，章节之间按主线串联解锁：
  - **序章 10 个**：从石镐到钢板，带玩家完成 NTM 入门；
  - **第一章 29 个**：主线 21 个（铁砧、拔丝、高炉、坩埚铸造、电路与焊接，为石油线做准备）+ 支线 8 个（赤铁矿/孔雀石熔炼、青金石→钴工具、太阳能发电）；
  - **第二章 18 个**：主线 9 个（高速合金钻头 → 钻油塔 → 大型锅炉 → 炼油厂 → 化工厂 → 聚合物 → 离心机 → Desh 锭 → 催化裂化塔）+ 支线 9 个（分馏工艺与重油/石脑油/轻油分馏、柴油发电、天然气火炬、橡胶、电木、油品储罐）。
- 画面：内置 2 个光影包（BSL v10.1.9、Complementary Reimagined r5.10.1），默认启用 Complementary Reimagined r5.10.1；附带汉化资源包。
- 定制补丁：HQM 与 QuestSheets 为修补版（任务图标显示所需数量、检测类任务实时进度、铁砧/铅砧任选判定、`/qs load` / `/qs save` 任务表导入导出、跨章节前置解锁等）；请勿用原版 jar 覆盖 `mods/` 中的 `[困难任务] HQM-The Journey-4.4.4.jar` 与 `QuestSheets-1.7.10-0.1.4.jar`。

## 说明

- 当前包含序章、第一章与第二章体验内容，后续章节开发中。
- 章节解锁关系：完成序章「钢板」解锁第一章「砧上添钢」；完成第一章「霉菌雷达」解锁第二章「高速合金钻头」。
- 若此前装过旧版本，本包会安装为同名版本「灰烬余晖」（覆盖该版本目录，存档不受影响）；旧存档中的任务进度可能不完整，建议新建世界体验。
- 整合包为非商业同好分享；其中各 mod 版权归原作者所有，请勿用于商业用途。
- 遇到问题或有建议，欢迎提交 Issue。
