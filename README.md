# scpsl-list-browser
https://img.shields.io/badge/Python-3.7+-blue.svg
https://img.shields.io/badge/PyQt5-5.15+-green.svg
https://img.shields.io/badge/License-GPLv3-orange.svg
https://img.shields.io/badge/Platform-Windows-lightgrey.svg
一个现代化的桌面应用程序，用于实时浏览和监控 SCP: Secret Laboratory（SCP:SL）游戏服务器列表。

# 功能特性✨
1.实时服务器列表 - 从官方API获取最新的服务器信息

2.多条件筛选 - 按地区、玩家数量、模组状态等条件筛选服务器

3.完整地区支持 - 支持200+个国家/地区的完整翻译（包括中国香港、中国台湾等）

4.智能排序 - 按玩家数量、在线率、距离等多维度排序

5.分页浏览 - 支持分页显示，避免数据过多导致卡顿

6.服务器详情 - 查看服务器的完整配置和状态信息

7.数据导出 - 支持将服务器数据导出为JSON格式

8.Windows 11风格界面 - 采用现代化的Fluent Design设计语言

# 技术栈 🛠️
前端界面: PyQt5 + Windows 11 Fluent Design

网络请求: Requests + 多线程处理

数据处理: JSON + Base64解码

打包工具: PyInstaller


# 安装依赖
pip install PyQt5 requests

# 运行程序
python main.py

# 使用方法 📖
获取服务器列表：按F5获取最新的服务器数据

筛选服务器：使用搜索框、地区选择、模组筛选等功能

查看详情：双击服务器行查看详细信息

导出数据：通过文件菜单导出当前筛选的数据

# 数据来源 📊
本程序从官方API获取数据：SCP: Secret Laboratory 中文站点公共 API
数据格式：JSON + Base64编码的服务器信息

# 许可证 📄
SCP:SL 服务器浏览器
Copyright (C) 2025 SCP:SL Server Browser ,Bot79

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

# 联系方式 📞
Email:flws2024@hotmail.com
QQ:2649887787
QQ群:921307887
