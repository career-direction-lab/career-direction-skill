# Career Direction Skill

面向校招生和职场早期用户的职业方向诊断 Skill。它帮助用户拆清想做、适合长期承担和当前能否进入，形成有证据、有边界、可继续验证的方向判断。

## 适用场景

- 不知道自己想做什么、适合什么；
- 想判断某个具体岗位是否值得继续；
- 因一段实习或工作体验考虑换方向；
- 把高薪、稳定、成长快、喜欢与人打交道等模糊条件直接映射到岗位；
- 需要比较多个职业方向，并说清优先级、主要代价和仍需验证的部分。

本 Skill 负责职业方向诊断，不负责简历修改、实时职位搜索、投递策略或面试诊断。

## 安装

交互式安装：

```bash
npx skills add career-direction-lab/career-direction-skill
```

为 Codex 全局安装：

```bash
npx skills add career-direction-lab/career-direction-skill --skill career-direction -g -a codex -y
```

为 Claude Code 全局安装：

```bash
npx skills add career-direction-lab/career-direction-skill --skill career-direction -g -a claude-code -y
```

## 使用

安装后可以直接说：

```text
调用 career-direction，我想梳理一下职业方向。
```

也可以从具体问题开始：

```text
我有点想做销售，但不确定自己是真的想做，还是只觉得自己擅长和人打交道。
```

## 诊断边界

- 第一层不主动索取学校、学历、专业和实习背景；
- 正式方向结果需要满足工作事实、知情选择、真实经历、职业结果与代价边界四项条件；
- 新增、排除、收窄或重新排序方向时，会先向用户确认；
- 第二层只有在用户明确同意后，才检查企业端的当前进入条件；
- 不输出录用概率，不编造团队氛围、公司情况和岗位事实；
- 公开版不包含课程、陪跑、知识库或其他商业产品路由。

## 隐私

使用 Skill 不会自动把对话内容发送给仓库作者。请勿在职业咨询中提供身份证号、电话、详细住址、账号凭证或公司机密。

## License

MIT
