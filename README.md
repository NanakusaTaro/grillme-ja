# grillme-ja

Claude Code用の壁打ち(インタビュー)スキル [grill-me / grilling](https://github.com/mattpocock/skills) をベースに、日本語での一問一答インタビューに対応させたカスタム版です。

## 元スキルとの違い

- 質問は常に**日本語**で行います
- 質問は**一問ずつ**、重要度の高い決定事項から順に聞きます(複数の質問を一度に出さない)
- 設計ツリー(design tree)/フロンティア(frontier)の考え方で、決定事項の依存関係を構造化して進めます
- 事実調査(ファイルシステムの確認など)は、ユーザーに聞く前に自分で調べます

## 2つのバージョン

用途に応じて、どちらか片方をお使いください。

### grillme-ja(ローカルLLM向け)

セッション開始時に「サブエージェントを呼んでよいか」を一問だけ確認するトグル付きです。

`ollama launch claude --model [モデル名]`のようにローカルLLMで動かしている場合、事実調査のたびにサブエージェントを呼び出すと、メインの会話とサブエージェントのKVキャッシュが同時に発生し、メモリ不足でセッションが不安定になることがあります。メモリに余裕がない環境ではサブエージェントを呼ばない選択ができるようにしてあります。

### grillme-ja-cloud(クラウドAI向け)

トグルなしで、事実調査には常にサブエージェントを使用します。クラウドAPI経由で使う場合など、メモリ制約を気にしなくてよい環境向けです。

## インストール

```bash
npx skills add https://github.com/NanakusaTaro/grillme-ja --skill grillme-ja
```

クラウド向けバージョンを使う場合:

```bash
npx skills add https://github.com/NanakusaTaro/grillme-ja --skill grillme-ja-cloud
```

## 使い方

```
/grillme-ja
```

または

```
/grillme-ja-cloud
```

と入力すると、対象のプランや設計について、一問ずつインタビューが始まります。フロンティア(今すぐ答えられる決定事項)が尽きるまで続き、最後にユーザーが「共通理解に達した」と確認するまでは、その内容に基づいた実装などの行動は行われません。

## 経緯

オリジナルのスキルを導入しようとした時に、`grill-me`が`grilling`という名前に変更になっていて、混乱したことがきっかけで作成しました。詳しい経緯はこちらの記事にまとめています。

- [grill-me / grilling をローカルLLM向けに改変してみた話。](https://zenn.dev/nanakusataro/articles/9417aa2b568c20)

## 元スキルについて

このリポジトリは [mattpocock/skills](https://github.com/mattpocock/skills) の `grill-me` / `grilling` を参考に作成したカスタム版です。オリジナルの作者はMatt Pocock氏です。

## ライセンス

MIT
