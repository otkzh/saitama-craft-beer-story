# 埼玉クラフトビール物語

埼玉県のブルワリー、クラフトビールを飲める店・缶や瓶を買える関連店、県外のコラボレーション相手を地図とネットワーク図で紹介する静的サイト。GitHub Pagesで公開し、データは `data/breweries.json`（breweries / places / connections / episodes / glossary / people / person_connections）に分離する。

公開URL: https://otkzh.github.io/saitama-craft-beer-story/ （リポジトリ: https://github.com/otkzh/saitama-craft-beer-story ）

情報源は信頼の置けるメディア、地域メディア、ウィキペディアを優先し、公式サイト・公式SNSは住所、営業、取扱い、最新リリース日付の確認に限って出典種別を明記して使う。みんなの経済新聞ネットワーク（大宮・浦和・川口・川越などkeizai.biz系地域版）を積極活用する。

## 公開リポジトリの構成

- `index.html` … アプリ本体（GitHub Pages用。`data/breweries.json` を相対パスで読む。地図はMapLibre GL JS＋OpenFreeMapベクタータイル、失敗時はOSMラスタへフォールバック）
- `data/breweries.json` … 統合データ（meta / breweries / places / connections / episodes / glossary / people / person_connections）
- `data/breweries.schema.json` … 項目定義
- `README.md` … このファイル
- `LICENSE` … ライセンス（CC BY 4.0と対象外の明記）
- `favicon.svg` / `favicon-32.png` / `apple-touch-icon.png` / `ogp.png` … 自作のファビコンとOGP画像

調査JSON部品、統合スクリプト、検証・監査の記録などは作業用（非公開）であり、このリポジトリには含めない。データ更新は原則として `data/breweries.json` の差し替えで行う。

## ライセンスと引用

- 本サイトのために作成した文章（ブルワリーの物語、エピソードのエッセイ、用語解説と具体例など）、編集・構成、および事実データの編集物は、[クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)で提供する。利用の際は、作成者名「埼玉クラフトビール物語」、ライセンス名とリンクを表示し、変更した場合はその旨を明示すること。詳細は `LICENSE` を参照。
- CC BY 4.0の対象外：写真のリンク先（本サイトでは第三者の写真そのものは表示せず、各詳細の本文後に「元記事で写真を見る」リンクだけを示す。ロゴ画像も表示しない）、引用文、ブルワリー・店・銘柄の名称やロゴ等の商標、地図タイル、オープンデータ、ライブラリ、フォントなど第三者の素材。これらはそれぞれの権利者・提供元の条件に従う。
- 本文は、出典に示した記事・公式情報等で確認した事実を本サイトの言葉で要約・再構成したもの。発言・文章をそのまま引く場合は「」で区別し、必要最小限の範囲にとどめ、出典を併記する。
- 背景地図はOpenFreeMapのベクタータイル（OpenMapTiles、データは © OpenStreetMap contributors、ODbL 1.0）。OpenStreetMap由来の項目（`open_data.osm` の地物・タグ（`opening_hours` 等）、OSM由来の座標、および最寄り駅・距離・徒歩目安などの計算結果（`open_data.nearest_station` 等））はCC BY 4.0の対象外で、ODbL 1.0に従う。WikidataはCC0。国税庁・埼玉県は公共データ利用規約第1.0版、川口市「食品等営業許可・届出一覧」はCC BY（川口市公式ページのバッジはCC BY 2.1 JPにリンク）、越谷市「食品関係営業施設一覧」と埼玉県ポータルの観光データセットはPDL1.0、厚生労働省の食品衛生申請等システムはPDL1.0準拠（本サイトでは照合のみ）に基づき出典を明記して加工・利用する。さいたま市・川越市の食品営業許可はライセンス未確認のため存在確認のみに用い、ちょこたび埼玉・すぽったま！は掲載確認とリンクのみで、詳細・本文・写真を再配布していません。座標は混在する。全122件（ブルワリー拠点・関連店）のうち73件は、出典：「アドレス・ベース・レジストリ」（デジタル庁）（https://www.digital.go.jp/policies/base_registry_address）をもとに作成したもの（59件、公共データ利用規約第1.0版、地番マスターは不使用）と、© OpenStreetMap contributors（ODbL 1.0）のデータを利用したもの（14件）。OSM由来の座標（`open_data.coordinate` で source が osm のもの、およびこれに基づく lat/lng）はCC BY 4.0の対象外でODbL 1.0に従う。残り49件は住所検索由来の旧座標である。住所から座標への変換の一部は、地理院地図の住所検索機能を用いて取得した。地理院地図の住所検索は、東京大学空間情報科学研究センター（CSIS）のシンプルジオコーディング実験を利用する。CSISシンプルジオコーディング実験（街区レベル位置参照情報）による。https://geocode.csis.u-tokyo.ac.jp/ 座標（`open_data.coordinate` で source が csis のもの、およびこれに基づく lat/lng）はCC BY 4.0の対象外である。商用利用・再配布の可否は、CSIS参加規約に明示がないため不明である。座標が概略の件は各詳細に明記する。
- 地図表示ライブラリはLeaflet、MapLibre GL JS等のオープンソースソフトウェア。書体は閲覧環境のシステムフォント指定のみで、フォントファイルは配布していない。
- ブルワリー名・店名・銘柄名等は事実の記述・紹介のために用いるもので、権利者との提携・推奨を示すものではない。人物は、公に報じられた活動の範囲で、氏名・役割・経歴の事実を出典付きで紹介する。

## 申出・連絡先

掲載内容について権利者・関係者からの申出があった場合は、確認のうえ速やかに表示・リンクを取りやめる。連絡先は [GitHub Issues](https://github.com/otkzh/saitama-craft-beer-story/issues) 。
