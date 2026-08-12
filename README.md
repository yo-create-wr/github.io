# YO CREATE Portal - Phase 1

ポータルを「Web体験 + 読みもの」の構造へ拡張した第一段階版です。

## 含まれるもの
- ポータルトップ（日本語/英語切替を維持）
- 妖怪12体の解説ページ + 一覧
- 大アルカナ22枚の解説ページ + 一覧
- タロット3枚引き解説
- About / Privacy / Disclaimer
- sitemap.xml / robots.txt
- GA4イベント
- 妖怪診断への統合済みindex候補
- クイックタロット用統合スニペット
- コンテンツ管理CSV

## ディレクトリ
`guides/yokai/` と `guides/tarot/` が読みもの本体です。

## 言語
ポータルの言語設定はこれまで通り `yoCreateLanguage` で保持します。第一段階の記事本文は日本語を正式版とし、英語表示時は Japanese Articles と明示します。


## Guide image update
- 妖怪12体一覧：各妖怪のWebPサムネイルを表示
- 妖怪詳細ページ：対応する妖怪画像を大きく表示
- 大アルカナ22枚一覧：Quick Tarotで使用中の対応カード画像を表示
- 各タロット詳細ページ：対応するカード画像を大きく表示
- タロット画像は `/quick-tarot/` の公開画像を参照するため、カード画像を二重管理しません
- 妖怪画像は `assets/guide-images/yokai/` に同梱
