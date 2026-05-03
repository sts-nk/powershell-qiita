# タイトル：Linux勢のためのPowerShell生存戦略：Bashの「あのコマンド」をPSでどう打つか？

## はじめに

インフラエンジニアやエンジニアリング業務でWindowsを触ることになった際、最初につまずくのが「PowerShellのコマンド名が長すぎる」「Bashのあの挙動はどうやるの？」という壁です。

本記事では、日常的に使うBashコマンドをPowerShellで再現するための逆引きリストをまとめました。

---

## 1. ファイル一覧とソート (`ls -lrt`)

PowerShellの `ls`（Get-ChildItem）はデフォルトで詳細表示なので、ソートを繋ぐだけでOKです。

- **更新日時が古い順 (ls -lrt)**
  `ls | sort LastWriteTime`
- **更新日時が新しい順 (ls -lt)**
  `ls | sort LastWriteTime -Descending`
- **隠しファイルを含める (ls -la)**
  `ls -Force`

---

## 2. ファイルの検索と中身の検索 (`find` / `grep`)

PowerShellは `Select-String` (sls) が非常に強力です。

- **特定の名前のファイルを再帰検索 (`find . -name "*.pu"`)**
  `ls -r -fi "*.pu"`
- **ファイルの中身を検索 (`grep -r "hoge"`)**
  `ls -r -file | sls "hoge"`
- **特定の拡張子だけを対象に検索**
  `ls -r -fi "*.txt" | sls "keyword"`

---

## 3. コマンド履歴の活用 (`!11` / `!ls`)

履歴番号を使った実行や検索も可能です。

- **履歴番号を指定して実行 (`!11`)**
  `r 11`
- **直前の「ls」から始まるコマンドを実行 (`!ls`)**
  `r ls`
- **履歴を展開して編集する**
  `#11` と打ってから `Tab` を押すと、コマンドライン上に内容が展開されます。

---

## 4. 【おまけ】さらに快適にするための設定 (`$PROFILE`)

`notepad $PROFILE` を開き、以下を追記しておくとBashに近い操作感になります。

```powershell
# 独自の短いエイリアスを作る例
function lt { ls | sort LastWriteTime }
```

---

## まとめ

PowerShellは「オブジェクト」を渡すという性質上、一度慣れるとテキスト処理がBashよりも楽になる場面が多くあります。まずはエイリアスをフル活用して、ストレスなくWindows環境に馴染んでいきましょう。
