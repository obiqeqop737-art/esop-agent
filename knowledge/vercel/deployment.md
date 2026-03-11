# Vercel 部署指南

> 来源：https://vercel.com/docs/deployments

## 什么是部署

部署是项目成功构建的结果。每次部署都会生成唯一的 URL，可以在实时环境中预览更改。

## 部署方式

### 1. Git（最常用）
连接到 Git 仓库后，每次推送代码或 PR 会自动触发部署。

支持的 Git 提供商：
- GitHub
- GitLab
- Bitbucket
- Azure DevOps

### 2. Vercel CLI
```bash
vercel --prod
```

### 3. Deploy Hooks
通过 HTTP 请求触发部署

### 4. REST API
通过 API 创建部署

## 部署环境

- **Local**：本地开发
- **Preview**：预览部署
- **Production**：生产部署

## 常见问题排查

### 构建失败
- 检查 buildCommand 是否正确
- 检查 outputDirectory 路径
- 查看 Vercel 构建日志

### 404 错误
- 确认 outputDirectory 包含正确的 index.html
- 确认路径配置正确
