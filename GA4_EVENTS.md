# GA4 第一段階イベント

| event | 発生場所 | 主なパラメータ |
|---|---|---|
| `portal_select` | ポータル→各Web体験 | `service_name` |
| `guide_select` | ポータル→読みもの | `guide_topic` |
| `article_view` | 各記事表示 | `page_path` |
| `guide_article_click` | 一覧→個別記事 | `content_id` |
| `article_related_click` | 記事→関連記事 | `content_id` |
| `article_cta_click` | 記事→タロット/妖怪診断 | `content_id`, `destination` |
| `yokai_article_click` | 妖怪診断結果→妖怪記事 | `yokai_type` |
| `tarot_card_article_click` | タロット結果→カード記事 | `card_name`, `article_slug` |

最初はイベント数より、`記事に入る → 体験へ戻る` の往復率を見ることを優先します。
