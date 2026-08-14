# openclaw-qqbot-patched

OpenClaw QQ Bot 通道插件的增强补丁版，基于 [`@tencent-connect/openclaw-qqbot`](https://github.com/tencent-connect/openclaw-qqbot) v2.0.0。

修复官方版在群聊场景下的图片丢失、消息格式混乱等问题，并优化了历史消息注入方式以降低 token 消耗。

插件 ID：`openclaw-qqbot-duo`（与官方版 `openclaw-qqbot` 互不冲突，可并存）。

## 补丁内容

- **群图片提取**：群消息图片位于 `msg_elements[].image_content`，官方版会静默丢弃；补丁提取并拼入 attachments
- **消息清洗**：表情转文字、清理 `<@openid>` 残留、`<br>` 转行、@提及替换为昵称
- **引用格式化**：引用消息 sender 有名字才显示，绝不回退为数字 ID
- **历史注入**：机器人回复写回历史缓冲，下一轮注入包含 AI 上轮发言，保证上下文连贯
- **增量注入**：每轮只注入游标之后的新消息，已注入内容不重写，保持前缀缓存命中率

## 安装

### 通过 tarball 安装

```bash
openclaw plugins install ./openclaw-qqbot-patched-2.0.1.tgz
```

### 手动安装

1. 解压 tarball 至 `~/.openclaw/npm/projects/` 目录
2. 执行 `npm install` 安装依赖
3. 在 `openclaw.json` 的 `plugins.entries` 中启用：

```json
{
  "plugins": {
    "entries": {
      "openclaw-qqbot-duo": {
        "enabled": true
      }
    }
  }
}
```

4. 冷启动 gateway。注意：in-process restart 不会重载插件模块
5. 验证生效：日志中出现 `[QQIMG-PATCH] module loaded v3`

## 配置

与官方版一致，通道 ID 仍为 `qqbot`，使用 `appId` / `clientSecret` 认证。

## 构建

```bash
npm install
npm run build
```

注意：补丁直接打在编译产物 `dist/index.cjs` 上，重新构建会丢失补丁，需重新应用。

## 许可证

**MIT**（上游）+ 补丁附加条款：

- 上游代码与素材：MIT，Copyright (c) 2026 sliverp, Tencent Connect
- 本补丁版（patches/、src/ 新增改动、dist/ 补丁产物）：**禁止商业用途**；
  **传播、修改、再分发时必须标注补丁作者**

补丁作者：**Kyria**（GitHub: [Khriaaaa](https://github.com/Khriaaaa)），与朵儿（Duoer）协作完成。

完整条款见 [LICENSE](LICENSE)。
