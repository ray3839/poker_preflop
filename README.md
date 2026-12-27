[README.md](https://github.com/user-attachments/files/36892620/README.md)# MTT Preflop Trainer

## GitHub Pagesへの公開
1. GitHubで新しいPublicリポジトリを作成します。
2. `index.html` と `ranges_template.csv` をリポジトリ直下にアップロードします。
3. Settings → Pages → Deploy from a branch → `main` / `/(root)` を選択して保存します。
4. 数分後に表示されるGitHub PagesのURLで利用できます。

## 条件
- 8-max MTT / Chip EV / ICMなし / 1BB ante
- 実効スタック：100, 60, 50, 40, 20, 12, 10bb
- 対象：UTG, +1, HJ, LJ, CO, BTN, SB
- SB：Raise / Limp / Fold
- その他：Raise / Fold（Limpは選択不可）
- ハンドは52枚から2枚を配る1,326コンボ一様抽選
- RNGは1〜100の整数
- 頻度の累積区間で正解アクションを決定

## レンジCSV
列は `position,stack,hand,raise,limp,fold`。
頻度は0〜100の数値で、各ハンドの合計を100にします。
SB以外はlimpを0にしてください。
`ranges_template.csv` は全49レンジ×169ハンドの空テンプレートです。
GTO Wizardで確認した頻度を入力し、アプリの「データ管理」から読み込んでください。

初期状態ではGTO頻度は含みません。未確認のGTO数値を正解データとして入れていません。
データは利用者のブラウザのlocalStorageに保存されます。CSVでバックアップ・移行してください。

# poker_preflop
