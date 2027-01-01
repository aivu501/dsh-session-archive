# 贡献指南

[English](CONTRIBUTING.en.md)

感谢你为 dsh-session-archive 做出贡献。

## 开始之前

- 新建 issue 前先搜索是否已有重复问题。
- 不要在 issue、pull request、测试或 fixture 中包含真实会话内容、访问令牌、私钥或未经脱敏的本地路径。
- 较大的行为或公共接口变更请先开 issue 讨论。

## 开发环境

需要 Node.js 22 或更高版本。克隆仓库后直接运行检查即可；本项目没有需要安装的第三方运行时依赖。

```sh
git clone https://github.com/ailawu0409/dsh-session-archive.git
cd dsh-session-archive
npm run check
npm test
```

只改插件的一半时，可在迭代过程中使用 `npm run test:host` 或 `npm run test:client`。提交 pull request 前请运行完整测试套件。

## 进行修改

- 保持 `package.json`、`index.js`、`client.js`、`cordis.patch.yml` 与测试中的包名一致。
- 对每个会更改文件或归档状态的操作，保留 Host 侧校验。
- 不要削弱对运行中、已置顶、使用中或归属不明确的会话的保护。
- 为缺陷修复添加回归测试，并在用户可见变更时同步更新两种语言的文档。
- 使用临时目录和模拟服务。切勿让测试指向真实 DSH Profile 或真实会话日志。
- 保持改动聚焦，并在 pull request 中说明破坏性行为、兼容性与迁移影响。

## Pull request 检查清单

1. `npm run check` 通过。
2. `npm test` 通过。
3. `npm pack --dry-run` 只包含预期的包文件。
4. 文档与变更日志条目与本次改动相符。
5. 不包含任何机密信息、个人数据或真实会话日志。

提交贡献即表示你同意你的贡献按 MIT License 授权。
