# Python 虚拟环境创建器

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

本项目提供一个用于在 Windows 系统中快速创建并自动激活 Python 虚拟环境的批处理脚本，适合开发者快速初始化项目环境

---

## 🛠️ 功能简介

- 自动检测系统是否已安装 Python
- 支持用户自定义创建的项目文件夹
- 自动创建虚拟环境（`python -m venv`）
- 成功后默认激活虚拟环境
- 输入为空将提示错误并重新输入
- 激活成功后自动关闭命令窗口

---

## ▶️ 使用方法

1. **确保系统已安装 Python 且已配置环境变量**

2. **下载或复制本项目的 `python-venv-creator.bat` 文件**

3. **双击运行 `python-venv-creator.bat`**

4. 根据提示：
   - 输入要创建的项目目录名称（如 `my_project`）
   - 输入虚拟环境名称（如 `venv`）

5. 如果一切正常：
   - 会自动创建项目目录并进入
   - 自动创建并激活虚拟环境
   - 命令窗口自动关闭
