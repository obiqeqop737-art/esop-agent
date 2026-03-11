# Vercel 构建配置

> 来源：https://vercel.com/docs/builds/configure-a-build

## 概述

Vercel 自动为许多前端框架配置构建设置，但您也可以根据需求自定义构建。

## vercel.json 配置

### 基础字段

| 字段 | 说明 |
|------|------|
| buildCommand | 构建命令 |
| installCommand | 安装命令 |
| outputDirectory | 输出目录（相对于项目根目录） |

### 重要说明

- **outputDirectory 是相对于项目根目录的**，不是 buildCommand 执行目录
- buildCommand 会进入指定目录执行，但 outputDirectory 仍需用完整路径

### 正确示例

```json
{
  "buildCommand": "cd frontend && npm run build",
  "installCommand": "cd frontend && npm install",
  "outputDirectory": "frontend/.next"
}
```

### 错误示例

```json
// 错误：outputDirectory 是相对路径
{
  "buildCommand": "cd frontend && npm run build",
  "outputDirectory": ".next"
}

// 错误：缺少 cd
{
  "buildCommand": "npm run build",
  "outputDirectory": "frontend/.next"
}
```

## 构建过程

1. Vercel 对仓库执行 shallow clone: `git clone --depth=10`
2. 只拉取最近10个提交
3. 执行 installCommand
4. 执行 buildCommand
5. 输出到 outputDirectory
