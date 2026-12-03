# cjsc
插件市场

## 结构

| 目录 | 说明 |
|---|---|
| plugins/dsh-skills-hub | dsh 技能市场插件（独立仓库：https://github.com/lfengfeng87-source/dsh-skills-hub） |

## 安装

```bash
# 从本仓库子目录安装
dsh plugin --profile web add github:lfengfeng87-source/cjsc -w --sub plugins/dsh-skills-hub

# 或从独立仓库安装（推荐）
dsh plugin --profile web add github:lfengfeng87-source/dsh-skills-hub -w
```