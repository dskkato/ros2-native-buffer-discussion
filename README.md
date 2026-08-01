# ROS 2 native buffer discussion

`ros2_cuda_ipc と upstream native buffer`、 ROS Japan Dev会議 · 筑波大学 での発表資料です。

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

生成したHTMLは `dist/presentation.html` をブラウザで開いて確認できます。スライドの変更後は、必要に応じてHTMLも再生成して同じコミットに含めます。
