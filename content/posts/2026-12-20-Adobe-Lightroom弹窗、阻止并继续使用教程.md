---
layout: post
title: "Adobe Lightroom弹窗、阻止并继续使用教程"
date: 2026-12-20
categories: 软件
---

> **先说结论**
>
> 使用 Adobe 的软件，比如Lightroom、Photoshop在最近2026年11月份之后，会出现大面积防盗板弹窗，根本原因是是由 **Adobe Genuine Software Client (AGS)** **.exe**引起，要删除掉这个软件所在文件夹，并且同时安装火绒软件，阻止后面可能死灰复燃的情况具体步骤如下。
>
> 如果AGS文件夹如果安装路径不一样，导致找不到，直接用Everything 搜索AdobeGCClient.exe、AGSService.exe、agcinvokerutility.exe这些软件都是在同一个文件夹里的，找到之后在后台关闭掉进程，就直接整个文件夹删除搞定。



## 一、 问题根源

1. **弹窗元凶**：截图中的“YOU NO LONGER HAVE ACCESS TO THIS APP”及“55% off”促销弹窗，是由 **Adobe Genuine Software Client (AGS)** 引起的。
2. **目录区分**：
   - Lightroom 本体路径：`C:\adobe\Adobe Lightroom Classic`（这是我自己新建文件夹，固定安装到这里的路径，其他人的默认自动安装路径是不一样的，所以你需要先找到自己的软件，安装路径在哪里。）
   - AGS 验证组件真实路径：`C:\Program Files (x86)\Common Files\Adobe\AdobeGCClient`（这个路径文件夹中的组件是 Adobe 自动生成的。）
3. **核心难点**：AGS 是独立后台服务/进程，退出 Lightroom 界面并不会关闭它；且它有自动拉起机制，直接用 Everything 可能因索引或路径偏差搜不到，直接删除会报“文件正在使用”。

## 二、 第一步：彻底清除 AdobeGCClient（解决弹窗与后台驻留）

之前命令行停止无效，最终通过 **任务管理器先结束进程 -> 再直接删除文件夹** 成功。请按此流程操作：

### 1. 打开任务管理器精确杀进程

- 按 `Ctrl + Shift + Esc` 打开任务管理器。
- 切换到 **【详细信息】**（或【进程】）标签页。
- 在搜索/列表中寻找以下进程：
  - `AdobeGCClient.exe`（核心占用元凶）
  - `AGSService.exe`
  - `agcinvokerutility.exe`
- 右键点击 **结束任务**。建议多刷新几次，确保没有残留自动重启。

### 2. 清空整个组件文件夹

打开路径：

`C:\Program Files (x86)\Common Files\Adobe\AdobeGCClient`

## **到这里基本上就搞定了。**但是为了斩草除根，继续试试看。

将该文件夹内的**所有内容**（包括 `temp`、`AdobeGCClient.exe`、`AdobeGCUpdater.dll`、`dispatchtable.xml` 等）全选删除，或者直接删除整个 `AdobeGCClient` 文件夹。
*如果此时仍提示“文件正在使用”，说明还有进程没杀干净，回到第 1 步重新找对应进程结束，然后点“重试”。*

### 3. 斩草除根（可选但推荐）

为防止 Adobe 其他程序重新下载该组件：

- **禁用计划任务**：`Win + R` 输入 `taskschd.msc`，在任务计划程序库中查找包含 `AdobeGCInvoker` 或 `Adobe Genuine` 的任务，右键禁用或删除。
- **检查服务**：`Win + R` 输入 `services.msc`，若有 `AGSService`，设为禁用。

## 三、 第二步：火绒配置（防止死灰复燃 & 禁止联网）

火绒里有两个容易混淆的功能，必须用对地方：

- **联网控制**（在【防护中心】->【系统防护】）：管“能不能联网”。

### 1. 禁止 AGS 再次运行（程序执行控制）

在火绒【访问控制】->【程序执行控制】中，添加拦截规则：

- `C:\Program Files (x86)\Common Files\Adobe\AdobeGCClient\AdobeGCClient.exe`
- `C:\Program Files (x86)\Common Files\Adobe\AdobeGCClient\AGSService.exe`
- 管控方式：**始终阻止**。
  *（即使以后被重新生成，也无法启动）*

### 2. 禁止 Lightroom 整个文件夹联网（联网控制）

1. 进入火绒 **【防护中心】 -> 【系统防护】 -> 【联网控制】** 并开启。
2. 全局策略设置：“规则外程序联网”设为 **【允许联网】**（避免断掉其他正常软件）。
3. 添加规则，使用**通配符**匹配整个目录：`C:\adobe\Adobe Lightroom Classic\*``（这个是我自己的安装目录，和其他电脑是不一样的。所以大家根据自己的情况找到安装目录）`

## ✅ 最终验收标准

- 打开 Lightroom 不再弹出正版警告/促销弹窗。
- 任务管理器搜索 `AdobeGC`、`AGSService` 无进程。
- `C:\Program Files (x86)\Common Files\Adobe\AdobeGCClient` 文件夹已清空或不存在。
- 火绒安全日志显示 Lightroom 相关进程的联网请求被持续阻止。

> 目前这种情况，我开着代理软件使用 Adobe，其他系列软件都是没有问题的。等待时间验证吧如果后面还会出现问题我会继续更新我自己的攻略