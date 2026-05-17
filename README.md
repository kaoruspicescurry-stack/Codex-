# Codex入門 — コンテンツパイプライン

YouTube動画「Codex入門」の構成案を、NotebookLM × コメント分析パイプラインで自動生成したリポジトリです。

## 参考動画

| # | タイトル | チャンネル | URL |
|---|---------|-----------|-----|
| 1 | OpenAIのCodexアプリが進化！各種設定や最新機能を解説 | にゃんたのAIチャンネル | https://youtu.be/mKOLbleaHJU |
| 2 | 【初心者OK】AI社員に仕事を任せる方法｜CodexとClaudeCodeで会社経営 | まっち | https://youtu.be/OqAhbKmdDhc |
| 3 | Learn 95% of Codex in 30 minutes | Riley Brown | https://youtu.be/474wZZHoWN4 |
| 4 | CodexがClaude Codeより優れているところ | ウェブ職TV | https://youtu.be/yvJkufDaU_8 |

## パイプライン概要

```
URL入力 → ① NLMソース投入 → ② コメント抽出（YouTube API）
                                    ↓
                              ③ インサイト分析（コメントのみ）
① NLMソース投入 → ④ 動画の逆解析（動画台本のみ）
                                    ↓
                    ③④合流 → ⑤ 構成案の一発生成
```

## 成果物

| ファイル | 内容 |
|---------|------|
| `Codex入門_構成案.md` | タイトル案・サムネ案・パート構成の完全な構成案 |
| `Codex入門_pipeline_report.md` | 全5ステージの詳細レポート |
| `③_視聴者インサイト分析.md` | コメントから抽出した心理クラスター |
| `④_動画の逆解析.md` | 参考動画の構成パターン・技法分析 |
| `comments_raw.md` | YouTubeコメント生データ |
