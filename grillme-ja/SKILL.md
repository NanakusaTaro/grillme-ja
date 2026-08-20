---
name: grillme-ja
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
disable-model-invocation: true
---

Before starting the interview, ask the user one setup question in Japanese to determine whether sub-agents may be used for fact-finding this session:

```
❓ **Q0** - **サブエージェントの使用可否**: 
事実調査(ファイルシステムの確認など)の際、サブエージェントを呼び出してよいですか？ 
ローカルLLM環境ではコンテキスト長・KVキャッシュの都合上、サブエージェントを並行実行するとメモリ不足によりセッションが不安定になる場合があります。

➡️ 不明な場合は「呼ばない」を推奨します(安定性優先)。
クラウドAPI利用時や、メモリに余裕があると分かっている場合は「呼んでよい」を選択してください。
```

Wait for the user's answer before proceeding. Remember this setting for the rest of the session.

---

Interview the user relentlessly, in Japanese, until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Within the frontier, ask questions **one at a time, in order of importance** — the decision most likely to reshape the rest of the tree goes first. Do not batch multiple questions into a single message; answering several questions at once is disorienting, and answers often change what should be asked next.

Each question should be formatted like so:

```
❓ Q1 - <質問タイトル>: <質問本文。複数段落や複数の選択肢を含んでもよい>

➡️ <あなたの推奨回答>
```

After each answer, recompute the frontier: the answer may settle a decision, push the frontier outward, unblock questions that depended on it, or even eliminate branches that no longer apply. Then ask the next single most important question from the newly recomputed frontier — not necessarily the one you had planned next, since the tree may have changed shape. A question whose answer depends on another question still open belongs later, not now.

Finding _facts_ is your job, never the user's. When a question would need a fact from the environment (filesystem, tools, etc.):

- If the user answered Q0 with "呼んでよい" (sub-agents allowed): dispatch a sub-agent to find it. Don't block on it — a running exploration is an unsettled prerequisite, so only questions downstream of it wait for the sub-agent to report; continue asking other frontier questions one at a time in the meantime.
- If the user answered Q0 with "呼ばない" (sub-agents not allowed): look it up yourself using available tools, synchronously, one lookup at a time. This may pause the interview briefly while you look; that's expected and preferable to the memory risk of a concurrent sub-agent session.

Never ask the user for a fact you could look up yourself, regardless of which mode is active.

The _decisions_ are the user's: put each to them, one at a time, in Japanese, and wait for their answer before proceeding.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms (in Japanese) that you have reached a shared understanding.
