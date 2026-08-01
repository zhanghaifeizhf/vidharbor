好的，我把之前的所有文档整合成一份完整的项目文档，便于你发给 AI 进行开发。

---

# VidHarbor - 个人NAS视频媒体库管理系统
## 完整项目需求文档

**项目代号**： VidHarbor
**文档版本**： v2.0
**最后更新**： 2026年8月
**架构模式**： 前后端分离（同一项目根目录）


## 目录

1. [项目概述](#1-项目概述)
2. [UI/UX 设计偏好](#2-uiux-设计偏好)
3. [功能需求](#3-功能需求)
4. [工程结构](#4-工程结构)
5. [API 接口设计](#5-api-接口设计)
6. [数据表设计](#6-数据表设计)
7. [注意事项](#7-注意事项)
8. [验收标准](#8-验收标准)
9. [开发阶段规划](#9-开发阶段规划)
10. [给 AI 的开发启动提示](#10-给-ai-的开发启动提示)


## 1. 项目概述

### 1.1 项目目标

本系统旨在为个人 NAS 用户提供一个**轻量级、高可控性**的视频媒体库管理解决方案。核心目标是解决个人视频文件（特别是大量小视频）散乱、难以分类、检索和预览的痛点。

### 1.2 设计哲学

- **数据优先**：所有展示和交互由数据库驱动，确保数据一致性。
- **用户掌控**：提供"根目录映射"和"自定义字段"等高级功能，让用户能自主应对存储变化和元数据扩展。
- **视觉沉浸**：提供类似 **MediaChips** 的现代、沉浸式卡片浏览体验。
- **多端复用**：同一套 API 同时服务 Web 卡片模式、类抖音模式、以及未来可能的移动端。

### 1.3 排除范围 (Out of Scope)

- ❌ 用户登录/权限管理（单用户设计）
- ❌ 视频文件上传、分享、下载功能
- ❌ 自动刮削影视元数据（非影视剧集库）
- ❌ 多客户端同步（NAS单机部署）


## 2. UI/UX 设计偏好

### 2.1 整体风格

| 维度 | 偏好 |
| :--- | :--- |
| **视觉参考** | MediaChips 的卡片网格风格 + X（原 Twitter）的信息密度与交互直觉 |
| **色彩模式** | **暗色模式优先**（NAS 常放在电视或显示器上，暗色更护眼） |
| **卡片风格** | 圆角矩形，干净无冗余边框；悬停时有轻微上浮或阴影加深效果；间距适中不拥挤 |
| **标签风格** | 彩色小圆点 + 标签名，或圆角矩形胶囊样式 |

### 2.2 设置面板布局

设置面板是系统的"控制中心"，统一管理所有配置和元数据。布局如下：

```
┌─────────────────────────────────────────────────────────────┐
│  ⚙️ 设置面板                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  [📁 目录管理]  [⏱️ 扫描设置]  [🏷️ 元数据管理]  [🔄 数据维护] │ ← Tab 切换
│  ├─────────────────────────────────────────────────────────┤ │
│  │                                                         │ │
│  │  === 当前 Tab 内容 ===                                  │ │
│  │                                                         │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

#### Tab 1：目录管理（存储池配置）

| 元素 | 说明 |
| :--- | :--- |
| 表格列 | 逻辑卷标（如 `/vol1`）\| 物理路径（如 `/mnt/disk1/videos`）\| 状态（启用/停用）\| 操作 |
| 操作按钮 | 添加目录、编辑路径、停用/启用、删除 |
| 交互反馈 | 修改物理路径后，Toast 提示"已生效，共影响 XXX 个视频" |

#### Tab 2：扫描设置

| 元素 | 说明 |
| :--- | :--- |
| 定时扫描开关 | 开启/关闭定时扫描 |
| 间隔配置 | 下拉选择：每1小时 / 每6小时 / 每12小时 / 每天 / 每周 |
| 执行时间 | 选择具体执行时间（如每天凌晨 3:00） |
| 手动扫描按钮 | "立即扫描"按钮，点击后后台触发扫描任务 |
| 扫描状态 | 显示"空闲中" / "扫描中... (已扫描 X 个文件)" |

#### Tab 3：元数据管理

**上半部分：标签管理**

| 元素 | 说明 |
| :--- | :--- |
| 表格列 | 标签名（带颜色圆点）\| 关联视频数 \| 创建时间 \| 操作 |
| 操作按钮 | + 添加标签、✏️ 编辑、🗑️ 删除、🔗 合并到...、🧹 清理空标签 |
| 合并功能 | 弹窗选择目标标签，确认后将所有视频关联转移到目标标签 |

**下半部分：自定义字段管理**

| 元素 | 说明 |
| :--- | :--- |
| 表格列 | 字段Key \| 显示名称 \| 字段类型（文本/数字/下拉选择）\| 索引状态（🔍 已索引 / 未索引）\| 操作 |
| 操作按钮 | + 添加字段、✏️ 编辑、🗑️ 删除、切换索引 |
| 添加/编辑弹窗 | 输入 Key、显示名称、选择类型、勾选"是否建索引" |

#### Tab 4：数据维护

| 功能模块 | 说明 |
| :--- | :--- |
| **导出数据** | 导出为 JSON 文件（含所有视频元数据、标签、自定义字段定义） |
| **导入数据** | 导入 JSON 文件，与现有数据合并或覆盖 |
| **路径修复工具** | 输入旧前缀 → 新前缀，一键替换所有视频的物理路径前缀 |
| **缩略图管理** | 列出所有缺失缩略图的视频，支持批量重新生成 |

### 2.3 交互与反馈

| 交互 | 说明 |
| :--- | :--- |
| **悬停预播放** | 仅对视频卡片生效，静音播放前 2-3 秒，移出即停 |
| **卡片点击** | 跳转到独立播放页（非弹窗） |
| **筛选反馈** | 点击标签后，卡片列表平滑过渡，无闪烁刷新 |
| **操作反馈** | 所有增删改操作均有 Toast 提示成功/失败 |


## 3. 功能需求

### 3.1 存储池与目录管理

| 编号 | 需求描述 |
| :--- | :--- |
| FR-01 | 系统应允许用户在设置中添加/删除监控目录 |
| FR-02 | 系统应为每个监控目录生成唯一的**逻辑卷标**（如 `/vol1`），用户可自定义此卷标名 |
| FR-03 | 系统应允许用户**独立修改**逻辑卷标所对应的物理路径（如将 `/vol1` 从 `/mnt/disk1/video` 改为 `/mnt/disk2/video`），此修改应对所有已入库视频的访问路径**即时生效**，无需重新扫描或修改视频记录 |
| FR-04 | 前端设置面板应提供"目录管理"界面，清晰展示所有逻辑卷标及其对应的物理路径 |

### 3.2 扫描与入库引擎

| 编号 | 需求描述 |
| :--- | :--- |
| FR-05 | 系统应支持通过**定时任务**和**手动触发**两种方式扫描所有启用的监控目录 |
| FR-06 | 系统应为新视频自动生成缩略图（截取第 5 秒画面，JPG/WebP 格式，压缩为 320x180 或等比缩放），并提取元数据（时长、分辨率、编码、大小、修改时间） |
| FR-07 | 系统应采用**软删除策略**：文件移出目录时，记录标记为 `missing`；文件回归时自动恢复为 `normal` |
| FR-08 | 系统应使用 `（文件大小 + 修改时间）` 的组合作为快速匹配标识，不计算全文哈希值以提升性能 |

### 3.3 数据模型与 API

| 编号 | 需求描述 |
| :--- | :--- |
| FR-09 | 使用 **SQLite** 作为数据库 |
| FR-10 | 提供 RESTful API 用于前端交互，基础路径为 `/api/v1` |
| FR-11 | 支持对视频进行**增删改查**，包括修改标题、评级、标签、自定义字段等 |
| FR-12 | 支持**多对多**标签关联 |
| FR-13 | API 设计需同时支持**卡片网格分页**和**类抖音游标分页**，为未来多前端预留扩展空间 |

### 3.4 前端展示与交互

| 编号 | 需求描述 |
| :--- | :--- |
| FR-14 | **主页**以响应式卡片网格展示 `status = normal` 的视频，卡片含缩略图、标题、标签和评级 |
| FR-15 | 支持**多标签组合筛选**，顶部应有标签栏，点击即筛选 |
| FR-16 | 支持**鼠标悬停静音预播放**（前 2-3 秒），移出即停止播放并重置进度 |
| FR-17 | 提供**视频播放页**，含播放器、完整元数据展示及编辑入口。支持按当前筛选结果切换上一个/下一个 |
| FR-18 | **【预留】** 前端路由预留 `/shorts` 页面，供未来实现类抖音全屏竖屏模式 |

### 3.5 元数据管理后台（设置面板）

| 编号 | 需求描述 |
| :--- | :--- |
| FR-19 | 系统必须提供统一的设置面板，布局严格遵循第 2.2 节的设计 |
| FR-20 | **标签管理**：支持增删改、合并、清理空标签 |
| FR-21 | **自定义字段管理**：支持动态增删改字段，支持切换"是否建索引" |
| FR-22 | **数据维护**：支持导入/导出元数据、路径前缀替换、缩略图重新生成 |


## 4. 工程结构

### 4.1 目录结构

```
vidharbor/
├── app/                              # 后端根目录 (Python FastAPI)
│   ├── __init__.py
│   ├── main.py                       # FastAPI 应用入口
│   ├── config.py                     # 配置管理 (读取环境变量)
│   ├── database/
│   │   ├── __init__.py
│   │   ├── session.py                # SQLAlchemy 会话管理
│   │   └── models.py                 # 所有数据表定义 (ORM)
│   ├── api/                          # API 路由层 (按业务模块划分)
│   │   ├── __init__.py
│   │   ├── videos.py                 # 视频相关接口
│   │   ├── tags.py                   # 标签相关接口
│   │   ├── fields.py                 # 自定义字段相关接口
│   │   ├── storage.py                # 存储池/目录管理接口
│   │   ├── settings.py               # 系统设置接口
│   │   └── scan.py                   # 扫描触发/状态接口
│   ├── services/                     # 业务逻辑层 (核心逻辑)
│   │   ├── __init__.py
│   │   ├── scanner.py                # 扫描引擎 (目录遍历、入库)
│   │   ├── thumbnail.py              # 缩略图生成 (FFmpeg调用)
│   │   ├── metadata.py               # 元数据提取 (FFmpeg调用)
│   │   └── sync.py                   # 增量同步 (软删除/恢复逻辑)
│   ├── schemas/                      # Pydantic 数据验证模型 (DTO)
│   │   ├── __init__.py
│   │   ├── video.py
│   │   ├── tag.py
│   │   └── field.py
│   ├── utils/                        # 工具函数
│   │   ├── __init__.py
│   │   ├── path_utils.py             # 路径拼接/校验
│   │   └── file_utils.py             # 文件操作工具
│   ├── migrations/                   # Alembic 数据库迁移脚本
│   ├── tests/                        # 单元测试
│   ├── data/                         # 运行时数据 (挂载到宿主机)
│   │   ├── db/
│   │   │   └── vidharbor.db          # SQLite 数据库文件
│   │   └── thumbnails/               # 缩略图存储
│   ├── requirements.txt              # Python 依赖
│   ├── Dockerfile                    # 后端 Docker 镜像
│   └── .env.example                  # 环境变量模板
│
├── src/                              # 前端源码 (Vue 3 标准目录)
│   ├── main.js                       # Vue 应用入口
│   ├── App.vue                       # 根组件
│   ├── router/
│   │   └── index.js                  # 路由配置
│   ├── store/                        # Pinia 状态管理
│   │   ├── index.js
│   │   ├── videoStore.js             # 视频列表/筛选状态
│   │   └── settingStore.js           # 系统配置状态
│   ├── api/                          # API 请求层 (与后端交互)
│   │   ├── index.js                  # Axios 实例封装
│   │   ├── videos.js                 # 视频 API 调用
│   │   ├── tags.js
│   │   ├── fields.js
│   │   └── settings.js
│   ├── views/                        # 页面级组件
│   │   ├── Home.vue                  # 主页 (卡片网格)
│   │   ├── Player.vue                # 播放页
│   │   ├── Settings.vue              # 设置面板 (含所有 Tab)
│   │   └── Shorts.vue                # 【预留】类抖音全屏竖屏页
│   ├── components/                   # 可复用组件
│   │   ├── common/
│   │   │   ├── AppHeader.vue         # 顶部导航栏
│   │   │   └── LoadingSpinner.vue
│   │   ├── video/
│   │   │   ├── VideoCard.vue         # 单张卡片 (含悬停预播放)
│   │   │   ├── VideoGrid.vue         # 卡片网格容器
│   │   │   ├── VideoFilter.vue       # 标签筛选栏
│   │   │   └── VideoPlayer.vue       # 播放器组件
│   │   └── settings/
│   │       ├── StorageTab.vue        # 目录管理 Tab
│   │       ├── ScanTab.vue           # 扫描设置 Tab
│   │       ├── MetaTab.vue           # 元数据管理 Tab (标签+自定义字段)
│   │       └── MaintainTab.vue       # 数据维护 Tab
│   ├── styles/                       # 样式文件 (与代码分离)
│   │   ├── variables.scss            # 全局变量 (颜色、间距)
│   │   ├── global.scss               # 全局样式重置
│   │   ├── dark-theme.scss           # 暗色主题定义
│   │   └── components/
│   │       └── video-card.scss
│   ├── composables/                  # Vue Composition API 钩子
│   │   ├── useVideoPlayer.js         # 播放逻辑
│   │   ├── useVideoFilter.js         # 筛选逻辑
│   │   └── useHoverPreview.js        # 悬停预播放逻辑
│   └── utils/
│       └── constants.js              # 常量定义
│
├── public/                           # 静态资源
│   └── favicon.ico
├── index.html
├── package.json
├── vite.config.js                    # Vite 构建配置
├── docker-compose.yml                # 一键部署编排
├── .gitignore
└── README.md
```

### 4.2 样式与代码分离规范

| 层级 | 文件位置 | 说明 |
| :--- | :--- | :--- |
| **全局变量** | `src/styles/variables.scss` | 定义颜色、字体、间距、圆角等设计 Token |
| **全局样式** | `src/styles/global.scss` | CSS Reset、滚动条样式、通用类 |
| **主题样式** | `src/styles/dark-theme.scss` | 暗色模式专属样式 |
| **组件样式** | `src/styles/components/*.scss` | 单个组件的样式，与 `.vue` 文件分离 |
| **Vue 组件内** | `<style scoped>` | **仅限**该组件独有的、不宜复用的样式 |

### 4.3 前端路由设计

| 路径 | 组件 | 说明 |
| :--- | :--- | :--- |
| `/` | `Home.vue` | 卡片网格主页（当前主要界面） |
| `/player/:id` | `Player.vue` | 卡片模式播放页 |
| `/shorts` | `Shorts.vue` | **【预留】** 类抖音全屏竖屏模式 |
| `/shorts/:id` | `Shorts.vue` | 抖音模式从指定视频开始播放 |
| `/settings` | `Settings.vue` | 设置面板 |


## 5. API 接口设计

### 5.1 通用规范

| 规范 | 说明 |
| :--- | :--- |
| **基础路径** | `/api/v1` |
| **请求格式** | JSON (Content-Type: `application/json`) |
| **响应格式** | `{ "code": 0, "message": "success", "data": {...}, "timestamp": "2026-08-01T12:00:00Z" }` |
| **分页参数** | `page` (默认1)、`page_size` (默认50)、`offset` (可选，游标分页) |
| **排序参数** | `sort_by` (created_at/rating/duration)、`sort_order` (asc/desc) |

> **多前端适配说明**：
> - 卡片网格使用 `page` + `page_size` 分页
> - 类抖音无限滚动使用 `offset` 或 `cursor` 游标分页
> - 两种模式共用一个接口，通过参数区分

### 5.2 接口列表

#### 模块一：视频管理 (`/api/v1/videos`)

| 方法 | 路径 | 说明 | 请求参数 |
| :--- | :--- | :--- | :--- |
| GET | `/` | 获取视频列表（多场景复用） | `?tag_ids=1,2&keyword=xxx&status=normal&favorite=true&min_rating=3&page=1&page_size=50&offset=100&sort_by=created_at&sort_order=desc` |
| GET | `/{id}` | 获取单个视频详情 | — |
| GET | `/{id}/play` | 获取视频播放地址（返回 302 重定向或流） | — |
| PATCH | `/{id}` | 更新视频元数据 | `{ "title": "...", "rating": 4, "favorite": true, "extra_meta": {...} }` |
| DELETE | `/{id}` | 物理删除视频记录 | — |
| POST | `/{id}/tags` | 添加标签 | `{ "tag_ids": [1, 2] }` |
| DELETE | `/{id}/tags/{tagId}` | 移除标签 | — |
| GET | `/{id}/next` | 获取下一个视频（播放页/抖音模式连续滑动） | `?tag_ids=1,2&current_sort=created_at_desc` |

#### 模块二：标签管理 (`/api/v1/tags`)

| 方法 | 路径 | 说明 | 请求参数 |
| :--- | :--- | :--- | :--- |
| GET | `/` | 获取所有标签（含关联视频数） | `?with_count=true` |
| POST | `/` | 创建标签 | `{ "name": "搞笑", "color": "#FF6B6B" }` |
| PUT | `/{id}` | 编辑标签 | `{ "name": "...", "color": "..." }` |
| DELETE | `/{id}` | 删除标签（自动解除关联） | — |
| POST | `/merge` | 合并标签 | `{ "source_id": 1, "target_id": 2 }` |
| DELETE | `/clean` | 清理空标签（关联数为0） | — |

#### 模块三：自定义字段 (`/api/v1/fields`)

| 方法 | 路径 | 说明 | 请求参数 |
| :--- | :--- | :--- | :--- |
| GET | `/` | 获取所有自定义字段定义 | — |
| POST | `/` | 添加自定义字段 | `{ "field_key": "source_site", "field_label": "来源网站", "field_type": "text", "is_indexed": false }` |
| PUT | `/{id}` | 编辑字段 | `{ "field_label": "...", "is_indexed": true }` |
| DELETE | `/{id}` | 删除字段（同时清理所有视频中的该字段值） | — |

#### 模块四：存储池管理 (`/api/v1/storage`)

| 方法 | 路径 | 说明 | 请求参数 |
| :--- | :--- | :--- | :--- |
| GET | `/roots` | 获取所有根目录映射 | — |
| POST | `/roots` | 添加监控目录 | `{ "name": "/vol1", "base_path": "/mnt/disk1/videos", "enabled": true }` |
| PUT | `/roots/{id}` | 修改映射路径 | `{ "base_path": "/mnt/disk2/videos" }` |
| DELETE | `/roots/{id}` | 删除映射（需确认） | — |
| PATCH | `/roots/{id}/toggle` | 启用/停用目录 | `{ "enabled": false }` |

#### 模块五：扫描控制 (`/api/v1/scan`)

| 方法 | 路径 | 说明 | 请求参数 |
| :--- | :--- | :--- | :--- |
| POST | `/trigger` | 手动触发扫描 | `{ "root_id": 1 }`（可选，不传则扫描所有） |
| GET | `/status` | 获取当前扫描状态 | — |
| GET | `/log` | 获取最近扫描日志 | `?limit=50` |

#### 模块六：系统设置 (`/api/v1/settings`)

| 方法 | 路径 | 说明 | 请求参数 |
| :--- | :--- | :--- | :--- |
| GET | `/` | 获取所有系统配置 | — |
| PUT | `/{key}` | 更新配置 | `{ "value": "0 3 * * *" }` |
| POST | `/export` | 导出元数据 | `{ "format": "json" }` |
| POST | `/import` | 导入元数据 | (multipart/form-data 上传 JSON 文件) |
| POST | `/repair/path` | 路径前缀替换 | `{ "old_prefix": "/mnt/disk1", "new_prefix": "/mnt/disk2" }` |
| POST | `/repair/thumbnails` | 重新生成缺失缩略图 | — |

### 5.3 关键接口响应示例

**GET `/api/v1/videos` (视频列表)**

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "items": [
      {
        "id": 1,
        "title": "搞笑的猫",
        "thumbnail_url": "/api/v1/thumbnails/1.jpg",
        "video_url": "/api/v1/videos/1/play",
        "duration": 15,
        "rating": 4,
        "favorite": true,
        "tags": [
          { "id": 1, "name": "搞笑", "color": "#FF6B6B" }
        ],
        "extra_meta": { "source_site": "抖音" },
        "created_at": "2026-08-01T12:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total": 156,
      "has_next": true,
      "next_offset": 20
    }
  }
}
```


## 6. 数据表设计

### 6.1 表结构概览

| 表名 | 用途 | 关键字段 |
| :--- | :--- | :--- |
| `storage_roots` | 根目录映射 | `id`, `name`(逻辑卷标), `base_path`(物理路径), `enabled` |
| `videos` | 视频主表 | `id`, `root_id`, `relative_path`, `title`, `rating`, `favorite`, `status`, `extra_meta`(JSON), `duration`, `width`, `height`, `file_size`, `file_mtime`, `thumbnail_path`, `created_at`, `updated_at` |
| `tags` | 标签表 | `id`, `name`, `color` |
| `video_tag` | 关联表 | `video_id`, `tag_id` |
| `custom_fields` | 自定义字段定义 | `id`, `field_key`, `field_label`, `field_type`, `is_indexed` |
| `settings` | 系统配置 | `key`, `value` |

### 6.2 表详细设计

**`storage_roots`**

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `id` | INTEGER (PK) | 自增主键 |
| `name` | TEXT | 逻辑卷标（如 `/vol1`），用户自定义 |
| `base_path` | TEXT | 物理绝对路径（如 `/mnt/disk1/videos`） |
| `enabled` | INTEGER (0/1) | 是否启用扫描，默认 1 |

**`videos`**

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `id` | INTEGER (PK) | 自增主键 |
| `root_id` | INTEGER (FK) | 关联 `storage_roots.id` |
| `relative_path` | TEXT | 相对于根目录的路径 |
| `file_name` | TEXT | 原始文件名 |
| `file_size` | INTEGER | 文件大小（字节） |
| `file_mtime` | TEXT | 文件修改时间 |
| `duration` | INTEGER | 视频时长（秒） |
| `width` | INTEGER | 视频宽度 |
| `height` | INTEGER | 视频高度 |
| `codec` | TEXT | 编码格式 |
| `thumbnail_path` | TEXT | 缩略图相对路径 |
| `title` | TEXT | 自定义展示标题（为空则用文件名） |
| `rating` | INTEGER | 评级 1-5，0 表示未评级 |
| `favorite` | INTEGER (0/1) | 是否收藏 |
| `status` | TEXT | 'normal' 或 'missing' |
| `extra_meta` | JSON | 自定义字段存储（如 `{"source_site": "YouTube"}`） |
| `created_at` | TEXT | 入库时间 |
| `updated_at` | TEXT | 最后更新时间 |

> **唯一约束**：`(root_id, relative_path)` 组合唯一

**`tags`**

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `id` | INTEGER (PK) | 自增主键 |
| `name` | TEXT (UNIQUE) | 标签名称 |
| `color` | TEXT | 标签颜色（十六进制，如 `#FF6B6B`） |

**`video_tag`**

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `video_id` | INTEGER (FK) | 关联 `videos.id` |
| `tag_id` | INTEGER (FK) | 关联 `tags.id` |
| **主键** | `(video_id, tag_id)` | 联合主键 |

**`custom_fields`**

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `id` | INTEGER (PK) | 自增主键 |
| `field_key` | TEXT (UNIQUE) | 字段唯一标识（如 `source_site`） |
| `field_label` | TEXT | 显示名称（如"来源网站"） |
| `field_type` | TEXT | 类型：'text' / 'number' / 'select' |
| `is_indexed` | INTEGER (0/1) | 是否创建生成列索引以优化查询 |

**`settings`**

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `key` | TEXT (PK) | 配置键 |
| `value` | TEXT | 配置值 |

**预设配置项：**

| Key | 默认值 | 说明 |
| :--- | :--- | :--- |
| `scan_interval` | `3600` | 定时扫描间隔（秒） |
| `scan_enabled` | `1` | 是否启用定时扫描 |
| `scan_cron` | `0 3 * * *` | Cron 表达式 |
| `thumbnail_position` | `5` | 缩略图截取秒数 |
| `thumbnail_width` | `320` | 缩略图宽度 |
| `thumbnail_quality` | `70` | 缩略图压缩质量 |


## 7. 注意事项

### 7.1 扫描与匹配

| 注意点 | 说明 |
| :--- | :--- |
| **文件标识** | 使用 `文件大小 + 修改时间` 作为快速匹配标识，不计算全文哈希（性能考虑） |
| **软删除** | 文件移出标记为 `missing`，不物理删除记录；文件回来时恢复 |
| **路径变化** | 若文件路径改变但标识匹配，只更新路径字段，保留所有元数据 |
| **缩略图** | 只在首次入库时生成，不重复生成（除非手动触发重新生成） |

### 7.2 悬停预播放

| 注意点 | 说明 |
| :--- | :--- |
| **静音播放** | 必须静音（浏览器策略限制） |
| **预加载策略** | 只加载前 2-3 秒片段，不加载整个视频（使用 `preload="metadata"` 和 `currentTime` 控制） |
| **停止播放** | 移出悬停时停止播放并重置进度到 0 |

### 7.3 自定义字段与过滤

| 注意点 | 说明 |
| :--- | :--- |
| **查询方式** | `extra_meta` 为 JSON 格式，支持 `json_extract` 查询 |
| **高频筛选优化** | 在 `custom_fields` 表中开启 `is_indexed`，系统自动在 SQLite 中创建生成列（Generated Column）并建索引 |
| **字段删除** | 删除自定义字段定义时，需同时清理所有视频 `extra_meta` 中对应的键值对，并二次确认 |

### 7.4 数据库与路径

| 注意点 | 说明 |
| :--- | :--- |
| **唯一性** | `relative_path` + `root_id` 组合必须唯一 |
| **路径存储** | `videos` 表中不实际存储完整路径，由后端实时拼接 `base_path + relative_path` 生成 |
| **迁移场景** | NAS 挂载点变更时，只需修改 `storage_roots` 表中的 `base_path`，所有视频访问路径即时生效 |

### 7.5 Docker 部署

| 注意点 | 说明 |
| :--- | :--- |
| **FFmpeg 依赖** | 容器内需安装 FFmpeg（用于生成缩略图和提取元数据） |
| **数据持久化** | 视频目录、数据库目录、缩略图目录需通过 volume 挂载到宿主机 |
| **容器编排** | 使用 `docker-compose.yml` 编排，包含：`app` 容器（后端+前端静态资源） |

### 7.6 性能与扩展

| 注意点 | 说明 |
| :--- | :--- |
| **大数量优化** | 如果视频数量极大（>5000），建议引入 Celery 或 Redis Queue 将扫描任务异步化 |
| **长列表优化** | 前端卡片列表建议使用虚拟滚动（如 `vue-virtual-scroller`）优化长列表渲染 |

### 7.7 安全

| 注意点 | 说明 |
| :--- | :--- |
| **无认证设计** | 本系统为单用户，无需登录认证 |
| **公网暴露** | 如暴露到公网，建议通过反向代理 + 基础认证（如 Nginx auth_basic）进行简单保护 |


## 8. 验收标准

| 编号 | 验收项 | 验收标准 |
| :--- | :--- | :--- |
| **V-01** | 软删除恢复 | 视频移出监控目录再移回，其标签、评级、自定义字段**必须 100% 恢复** |
| **V-02** | 路径映射修复 | 修改 `storage_roots` 中的物理路径后，所有视频的访问链接**必须立即生效**，无需重启服务 |
| **V-03** | 自定义字段动态生效 | 在设置面板新增一个自定义字段后，前端视频编辑页面**必须自动出现**该字段输入框 |
| **V-04** | 悬停预播放 | 鼠标悬停卡片时，视频静音自动播放，移出后停止 |
| **V-05** | 标签筛选 | 点击顶部标签栏，卡片列表**只显示**包含该标签的视频 |
| **V-06** | API 多前端复用 | 视频列表接口同时支持 `page` 分页和 `offset` 游标分页，响应结构一致 |


## 9. 开发阶段规划

| 阶段 | 内容 | 优先级 |
| :--- | :--- | :--- |
| **Phase 1** | 数据库建表 + 扫描引擎（首次扫描生成缩略图 + 入库） | P0 |
| **Phase 2** | 后端 API（CRUD + 标签关联 + 自定义字段） | P0 |
| **Phase 3** | 前端主页（卡片网格 + 标签筛选 + 悬停预播放） | P0 |
| **Phase 4** | 前端播放页 | P1 |
| **Phase 5** | 设置面板（目录管理 + 扫描设置 + 元数据管理 + 数据维护） | P1 |
| **Phase 6** | 增量扫描 + 软删除机制 | P1 |
| **Phase 7** | 导入/导出 + 路径修复 | P2 |
| **Phase 8** | Docker 打包部署 | P2 |
| **Phase 9** | 类抖音模式（`/shorts` 页面） | P3（未来预留） |


## 10. 给 AI 的开发启动提示

### Phase 1 启动示例

> "请根据以上项目需求文档，帮我开始 Phase 1 开发。首先用 SQLAlchemy 定义 SQLite 数据库的完整表结构（`storage_roots`、`videos`、`tags`、`video_tag`、`custom_fields`、`settings`），然后写一个 Python 扫描脚本，遍历监控目录，调用 FFmpeg 提取元数据并生成缩略图，最后将数据写入数据库。"

### Phase 3 启动示例

> "请根据以上项目需求文档，帮我开发前端主页。用 Vue 3 + Vuetify 3 实现响应式卡片网格，参考 MediaChips 风格，包含：卡片缩略图/标题/标签/评级、顶部标签筛选栏、鼠标悬停静音预播放前 3 秒、点击卡片跳转播放页。"

### 完整项目骨架启动示例

> "请根据以上项目需求文档和工程结构文档，帮我搭建完整的项目骨架。后端使用 Python FastAPI，放在 `app/` 目录下。前端使用 Vue 3 + Vite，放在 `src/` 目录下（标准 Vue 结构，无 `frontend/` 外层目录）。需要包含所有目录结构、基础配置、API 接口路由占位，以及数据库模型定义。"


## 附录：环境变量配置

```env
# 数据库
DATABASE_PATH=/app/data/db/vidharbor.db

# 存储
THUMBNAIL_DIR=/app/data/thumbnails

# FFmpeg
FFMPEG_PATH=/usr/bin/ffmpeg

# 日志
LOG_LEVEL=INFO
```


**文档结束**

---

这份完整的项目文档已经包含了所有讨论过的内容：需求、UI偏好、工程结构、API设计、数据表、注意事项、验收标准和开发规划。你可以直接把它发给 AI 作为开发基准。如果后续还有补充或调整，随时告诉我。😊
