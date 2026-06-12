# thiel-lens

A Claude Code skill that analyzes any business through Peter Thiel's worldview and investment theses — verbatim-verified against primary sources.

**入力**：事業（企業名・事業構想・ピッチ資料・業界名、雑談の断片でも可）
**出力**：「この事業は、停滞しゼロサム化する世界のどこに刺さっていて、堀は何で作られ、前例はなぜ死に、今回は何が違い、残る賭けは一点何か」を答える構造分析。

## 特徴

- **逐語検証済みのナレッジベース**：収録した定石はすべて一次資料（『Zero to One』、寄稿エッセイ1995–2015、スタンフォードCS183講義録、対談・ポッドキャスト、SEC 13F、規制当局発表）と逐語照合済み。3巡の deep research（多数の独立エージェントによる3票敵対的検証）を通している
- **偽定石の排除**：流布しているが原典に存在しない定式（例：「競争はvalidationと誤認される」）を検証の上で排除。CS183講義ノートは Blake Masters のエッセイ版であるため「Thiel-via-Masters」帰属を義務化し、『Zero to One』再録分のみ本人承認とみなす採録規約を敷いている
- **不変と可変の分離**：原理原則（thiel-canon.md・不変）と現在のポジション（thiel-current-bets.md・as-of日付つき）を分離。鮮度が12ヶ月を超えると出力に警告が出る
- **前例の死因分析**：同型事業の先行者の死因を特定し、その壁が制度変化で崩れたかを検証する工程を必須化
- **HITL＝情報注入**：人間しか持たない内部観測（人物評・業界の空気・非公開の意図）を構造分析に変換して織り込む。承認作業ではなく情報注入として設計
- **反証の独立性**：red-team は judge の結論を見ずに同じ材料から独立に反証を書く

## アーキテクチャ

```
対話層（HITL）     人間の内部観測を注入する3つのチェックポイント
可変層（リサーチ）  web検索：企業事実・金流・制度変化・前例の生死
不変層（KB）       thiel-canon.md（原理・不変）＋ thiel-current-bets.md（現在形・日付つき）
```

ワークフロー：トリアージ（入力タイプ4分岐）→ 並列リサーチ（fact-scout / regime-scanner / precedent-coroner）→ 不明リストドリブンのヒアリング → 定石適用 ∥ 反証（独立並列）→ 反論機会 → 統合。出力後も新情報で差分再実行して版を上げる（更新モード）。

## インストール（Claude Code）

```bash
git clone https://github.com/Mitachi-H/thiel-lens.git
ln -s "$(pwd)/thiel-lens" ~/.claude/skills/thiel-lens
```

新しいセッションで「〇〇をティール分析して」「この事業ティール的にどう思う？」と言うか、`/thiel-lens 〇〇` で起動。

claude.ai（Web/デスクトップ）の場合は、このフォルダを zip にして Settings → Capabilities → Skills にアップロードでも動くが、subagent の並列実行は Claude Code 固有のため逐次実行に縮退する。

## オプション

- `--depth quick|standard|deep` — 検索量とエージェント数
- `--lang ja|en`
- `--persona dokuichigyo` — 本編の後に一行の毒に圧縮した別バージョンを付ける

## メンテナンス方針

- `references/thiel-current-bets.md` のみ年2回更新（13F開示サイクルに合わせ2月・8月）。`as-of` が12ヶ月を超えると分析出力に警告が載る
- `references/thiel-canon.md` は不変層（長期一貫した発言のみ）。原則更新不要
- ケース固有情報（事例企業名・個別法令・事故名）はスキルにコミットしない方針（コンテキスト汚染防止）

## ディレクトリ構成

```
thiel-lens/
├── SKILL.md                    # オーケストレーター（ワークフロー・HITL・出力の掟）
├── references/
│   ├── thiel-canon.md          # 不変層：定石集（Tier S/A/B の使い方マップつき）
│   ├── thiel-current-bets.md   # 半固定層：現在のポジション（as-of日付つき）
│   └── output-template.md      # 出力フォーマット＋品質基準（DoD）
└── agents/
    ├── fact-scout.md           # 事実収集＋金流分析
    ├── regime-scanner.md       # 制度・構造変化スキャン
    ├── precedent-coroner.md    # 前例の死因分析
    ├── thiel-judge.md          # 定石適用
    └── red-team.md             # 反証（独立実行）
```

## 免責

- 本スキルの出力は**構造分析であり、投資助言ではない**。投資・経営判断は自己責任で行うこと
- 本プロジェクトは Peter Thiel 本人・Founders Fund・Palantir 等と**一切関係のない非公式プロジェクト**である
- 引用はすべて出典を明記した論評・研究目的の引用である

## License

MIT
