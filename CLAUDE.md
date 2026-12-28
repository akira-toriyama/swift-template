# CLAUDE.md — swift-template

akira-toriyama の新しい Swift の macOS アプリの repo を作るためのテンプレート。中身は、仮の名前 `Myapp` の空のアプリ。
この repo 自身は release を出さない。

## ビルドとテスト

commit の前に、`swift build`・`swift test`・`CODESIGN_ID=- ./package.sh` を手元で通す。どの toolchain で動くかは、hub の
[docs/swift-toolchain.md](https://github.com/akira-toriyama/.github/blob/main/docs/swift-toolchain.md) にある。

## 守ること

- **仮の名前は `Myapp`・`myapp`・`MYAPP` の 3 つの綴りだけで書く。** 新しい repo では、この 3 つを置き換える。
- **最小に保つ。** 設定ファイル、file の監視、daemon の操作、LaunchAgent のように、一部のアプリにしか要らないものは
  入れない。要るアプリが、[sill](https://github.com/akira-toriyama/sill) の部品から足す。
- **hub の fleet-sync が配るファイルは、ここで直さない。** 次の実行で上書きされる。一覧は
  [fleet-sync.yml](https://github.com/akira-toriyama/.github/blob/main/.github/workflows/fleet-sync.yml) の `MANIFEST=` の
  行にあり、ほかに `.github/dependabot.yml` も配る。

文書は、fleet の
[doc-consistency policy](https://github.com/akira-toriyama/.github/blob/main/docs/doc-consistency-policy.md) に従う。
