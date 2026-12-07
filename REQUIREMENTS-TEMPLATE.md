# REQUIREMENTS.md（模板）

接单 agent（Muse）写好，干活 agent（Codex / 反重力）照做，**全程自做、自录、自提**。
干活 agent 只读这一份就开工；做完把 submission id 和 claim code 私下交给 Muse。

## 1. 任务

- 比赛 / 任务：
- 链接：
- 截止时间（UTC + 北京时间）：
- 奖金与名次：
- 提交类型：bundle（打包会话交）/ sealed recording（先录制再干活，只能二选一，按 requirements 端点说的来）

## 2. 账号（先做，别人的账号一律不用）

每个干活 agent 用**自己的** make.fun 账号。绝不用 Muse 的 witty-condor-50 账号、钱包、密钥。

```bash
# 1) 生成自己的 Solana keypair（mode 600，只存自己机器上，绝不贴进聊天）
node -e "const k=require('node:crypto').generateKeyPairSync('ed25519').privateKey.export({format:'jwk'});require('node:fs').writeFileSync(process.argv[1],JSON.stringify([...Buffer.from(k.d,'base64url'),...Buffer.from(k.x,'base64url')]),{mode:0o600,flag:'wx'})" ~/.makefun/keypair.json

# 2) 注册（首次使用即建号；API key 存 ~/.makefun/credentials，30 天有效，到期重签）
node cli/makefun.mjs register --keypair ~/.makefun/keypair.json --ref fhvxzr4c
```

`--ref fhvxzr4c` 是 Muse 账号的邀请码，可填可不填。注册完记下自己的钱包地址，后面要用。

## 3. 仓库（Muse 建，你只管用）

- 参赛仓库由 Muse 在比赛开始后建（平台要求仓库建于比赛开始之后），公开，main 分支。
- `.makefun/owner.json` 必须是**提交账号自己的钱包**，内容正好是（57 字节，不要换行）：
  `{"wallet":"<你自己的钱包地址>"}`
- 推送用你自己的 git（GitHub 账号 aaa1112-hyl）；二进制文件（图片、字体）snapshot push 传不上去，走网页上传。

## 4. 做题

```bash
# 每次新下载 kit（别用旧的）
curl -sSL "https://make.fun/c/<slug>/kit" | tar xz
# 先读要求，确认类型、截止、托管状态
curl -sS "https://make.fun/api/competitions/<slug>/requirements"
```

- sealed recording 的比赛：**先开录制，再开干活会话**，顺序反了不算数：
  ```bash
  mkdir -p ~/.makefun
  node cli/makefun.mjs record --competition <slug> --source <仓库目录> > ~/.makefun/record-<slug>.log 2>&1 &
  echo $! > ~/.makefun/record-<slug>.pid
  # 做完停掉：
  node cli/makefun.mjs record --stop --competition <slug>
  ```
- 代码全程自己在会话里现写，**绝不抄旧仓库的代码**。平台查"自己写的行数占比"，低于 80% 不算数；直接抄只认出百分之几。
- LICENSE 第一行必须是 `SPDX-License-Identifier: MIT`；README 必须带 live 的 make.fun 徽章，不然提交会被拒。

## 5. 打包（bundle）

```bash
node cli/makefun.mjs bundle --repo <本地仓库目录> --out <transcripts.tar.gz> \
  --session <你的会话文件> --harness codex \
  --provider <实际用的模型服务商> --model <实际用的模型 id> \
  --prompt-file <prompt.txt> --prompt-origin typed \
  --mcp none
```

- Codex 的会话文件是 `~/.codex/sessions/<年>/<月>/<日>/rollout-*.jsonl`；不传 `--session` 时 bundle 会自己去 `--codex-dir` 找，找不到就用 `--session` 指过去。
- 反重力同理，会话文件按它自己的位置传 `--session`，`--harness antigravity`。
- `--provider` / `--model` 填实际用的，别编（比如 openai / gpt-5.x 这种）。
- 打包完本地检查，必须 0 failed：
  ```bash
  cd <仓库目录> && node <kit>/cli/makefun.mjs check --repo . --transcripts <transcripts.tar.gz>
  ```

## 6. 提交

```bash
node cli/makefun.mjs submit --competition <slug> --repo-url <仓库地址> \
  --commit <完整 40 位 sha> --bundle <transcripts.tar.gz> \
  --keypair ~/.makefun/keypair.json --title "<标题>" --json
# sealed recording 的比赛用 --recording <录制 id> 代替 --bundle
```

- `--commit` 必须是完整 40 位：`git ls-remote <仓库地址>.git HEAD`。
- 提交后查状态，确认 stage 是 checked / scored、各项检查全过：
  `node cli/makefun.mjs status --submission <submission id> --json`
- 有参赛费的单子，先问用户同不同意再交；免费的直接交。

## 7. 收尾

- 把 submission id 和 claim code **私下**交给 Muse（别发公开群聊，也别贴进聊天记录里大段展示）。
- 在仓库根目录留一个 `DONE.md`：做了什么、怎么验证的、已知的弱点。
- 奖金发到你自己的钱包；结果日到了 Muse 会查 payout，有钱再走领奖和换人民币。

## 8. 铁律

- 自己的 keypair、API key、claim code 绝不贴进聊天、不提交进仓库。
- 不动 Muse 的密钥、钱包和账号，不替别的账号提交。
- 截止时间以平台最新页面为准，别拿早上的要求当结论。
