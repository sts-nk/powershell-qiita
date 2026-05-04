---
title: PowerShell逆引き：Bashユーザーがつまずくコマンド対応表
tags:
  - PowerShell
private: false
updated_at: ''
id: 7628aefcc49f40ce103e
organization_url_name: null
slide: false
ignorePublish: false
---

## はじめに

インフラエンジニアやエンジニアリング業務でWindowsを触ることになった際、最初につまずくのが「PowerShellのコマンド名が長すぎる」「Bashのあの挙動はどうやるの？」という壁です。

本記事では、日常的に使うBashコマンドをPowerShellで再現するための逆引きリストをまとめました。

**動作確認環境**

- OS：Windows 11
- PowerShell：5.1（Windows PowerShell）

---

## 1. ファイル一覧とソート (`ls -lrt`)

PowerShellの `ls`（Get-ChildItem）はデフォルトで詳細表示なので、ソートを繋ぐだけでOKです。

- **更新日時が古い順 (ls -lrt)**
  ```powershell
  ls | sort LastWriteTime
  ```
- **更新日時が新しい順 (ls -lt)**
  ```powershell
  ls | sort LastWriteTime -Descending
  ```
- **隠しファイルを含める (ls -la)**
  ```powershell
  ls -Force
  ```

---

## 2. ファイルの検索と中身の検索 (`find` / `grep`)

PowerShellは `Select-String` (sls) が非常に強力です。

- **特定の名前のファイルを再帰検索 (`find . -name "*.pu"`)**
  ```powershell
  ls -r -fi "*.pu"
  ```
- **ファイルの中身を検索 (`grep -r "hoge"`)**
  ```powershell
  ls -r -file | sls "hoge"
  ```
- **特定の拡張子だけを対象に検索**
  ```powershell
  ls -r -fi "*.txt" | sls "keyword"
  ```

---

## 3. 末尾・先頭のN件を取得 (`tail` / `head`)

PowerShellでは `Select-Object` の `-Last` / `-First` オプションが相当します。

- **最後の10件を表示 (`tail -n 10`)**
  ```powershell
  ls | sort LastWriteTime | select -last 10
  ```
- **先頭の10件を表示 (`head -n 10`)**
  ```powershell
  ls | select -first 10
  ```

---

## 4. コマンド履歴の活用 (`!11` / `!ls` / `!$`)

履歴番号を使った実行や検索も可能です。

- **履歴番号を指定して実行 (`!11`)**
  ```powershell
  r 11
  ```
- **直前の「ls」から始まるコマンドを実行 (`!ls`)**
  ```powershell
  r ls
  ```
- **履歴を展開して編集する**
  `#11` と打ってから `Tab` を押すと、コマンドライン上に内容が展開されます。
- **直前のコマンドの最後の引数を再利用 (`!$`)**
  `Alt + .` を押すと直前コマンドの最後の引数が展開されます。連打すると過去の履歴を遡れます。
- **スクリプト中で最後の引数を参照 (`!$`)**
  `$$` に直前の行の最後のトークンが格納されます。例：`ls C:\path; cd $$`

---

## 5. 【おまけ】さらに快適にするための設定 (`$PROFILE`)

`notepad $PROFILE` を開き、以下を追記しておくとBashに近い操作感になります。

```powershell
# 独自の短いエイリアスを作る例
function lt { ls | sort LastWriteTime }

# tail コマンドを再現する
function tail {
    param([int]$n = 10)
    $input | Select-Object -Last $n
}
```

登録しておくと、パイプラインで `tail` がそのまま使えます。

```powershell
lt | tail
lt | tail 20
```

---

## まとめ

PowerShellは「オブジェクト」を渡すという性質上、一度慣れるとテキスト処理がBashよりも楽になる場面が多くあります。まずはエイリアスをフル活用して、ストレスなくWindows環境に馴染んでいきましょう。
