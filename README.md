# ROS 2 native buffer discussion

`ros2_cuda_ipc` と ROS 2 upstream の native buffer / CUDA backend の接続可能性を議論するための発表資料です。

## 構成

```text
.
├── slides/
│   └── presentation.md                         # Marp の編集元
├── notes/
│   └── ros2_cuda_ipc_upstream_discussion_background.md
│                                                   # 背景・発表準備用の長いメモ
└── dist/
    └── presentation.html                       # Marp から生成した閲覧用HTML
```

発表内容を変更するときは `slides/presentation.md` を編集します。`notes/` はスライドに入れる情報の整理と、議論のための補足資料です。`dist/` は生成物なので、編集せずにソースから再生成してください。

## Marp の使い方

Marp CLI がインストール済みで、`marp` コマンドが使えることを確認します。

```bash
marp --version
```

### プレビュー

ローカルサーバーを起動し、ブラウザで編集結果を確認します。

```bash
marp --server slides/
```

### HTML の生成

```bash
marp slides/presentation.md --html --output dist/presentation.html
```

### PDF / PowerPoint の生成（必要な場合）

```bash
marp slides/presentation.md --pdf --output dist/presentation.pdf
marp slides/presentation.md --pptx --output dist/presentation.pptx
```

Marp CLI がない環境では、Node.js を用意したうえで公式CLIを利用できます。

```bash
npx @marp-team/marp-cli@latest slides/presentation.md --html --output dist/presentation.html
```

生成したHTMLは `dist/presentation.html` をブラウザで開いて確認できます。スライドの変更後は、必要に応じてHTMLも再生成して同じコミットに含めます。

## 編集・確認の流れ

1. `slides/presentation.md` を編集する。
2. `marp --server slides/` でレイアウトと内容を確認する。
3. 配布用HTMLが必要なら `dist/presentation.html` を再生成する。
4. 差分を確認する。

```bash
git diff --check
git status --short
git diff -- slides/presentation.md README.md
```

5. 問題がなければコミットする。

```bash
git add README.md .gitignore slides notes dist
git commit -m "Organize Marp presentation materials"
```

6. GitHubへ反映するときは、リモートとブランチを確認してからpushする。

```bash
git remote -v
git branch --show-current
git push -u origin main
```

## 注意点

- `presentation.md` が発表資料の正本です。生成済みHTMLを直接編集しないでください。
- 背景メモには発表では扱わない詳細や、今後検討する質問も含まれています。
- タイムラインやupstreamの仕様など、外部情報に依存する箇所は発表前に一次情報と照合してください.
