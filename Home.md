## Slidevの出力

docs へ出力
```shell
npx slidev build --out docs
```

---

GitHub Pages へ置く時は、baseをリポジトリ名にする必要がある

```shell
npx slidev build --base /Unity-URP-Kanzen-Rikai-Event-Slide --out docs
```
SlidevをGitHub Pagesで公開
https://zenn.dev/shu1007/articles/c65dee06b29772

---

マークダウンへ出力
```shell
npx slidev export --format md
```