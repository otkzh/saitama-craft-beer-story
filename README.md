# 埼玉クラフトビール物語

埼玉県のブルワリー、クラフトビールを飲める店・缶や瓶を買える関連店、県外のコラボレーション相手を地図とネットワーク図で紹介する静的サイト。GitHub Pages公開を前提とし、データは data/breweries.json（breweries / places / connections / episodes）に分離する。

情報源は信頼の置けるメディア、地域メディア、ウィキペディアを優先し、公式サイト・公式SNSは住所、営業、取扱い、最新リリース日付の確認に限って出典種別を明記して使う。

公開予定URL: https://otkzh.github.io/saitama-craft-beer-story/ （リポジトリ名 saitama-craft-beer-story、2026-12-16決定。公開はスペース確認後）

情報源方針の補足: みんなの経済新聞ネットワーク（大宮・浦和・川口・川越などkeizai.biz系地域版）を積極活用する（2026-12-16本人指示）。

## 構成と更新手順

- `index.html` … アプリ本体（GitHub Pages用。`data/breweries.json` を相対パスで読む。地図はLeaflet＋OpenStreetMap）
- `data/breweries.json` … 統合データ（meta / breweries / places / connections / episodes / glossary / people / person_connections）
- `data/breweries.schema.json` … 項目定義
- `index-embedded.html` … JSON埋め込み版（スペース確認・file://用）
- `build_data.py` … 調査JSON部品（data/part-*.json 等）から統合JSONと埋め込み版を再生成する。実行：`python3 build_data.py`
- `data/validation-report.md` … 統合時の件数・参照切れ・除外・訂正の記録

データ更新は原則として調査JSON部品を直して `build_data.py` を再実行するか、`data/breweries.json` を直接差し替える。

## ライセンスと引用

- 本サイトのために作成した文章（ブルワリーの物語、エピソードのエッセイ、用語解説と具体例など）、編集・構成、および事実データの編集物は、[クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)で提供する。利用の際は、作成者名「埼玉クラフトビール物語」、ライセンス名とリンクを表示し、変更した場合はその旨を明示すること。
- CC BY 4.0の対象外：写真（「写真引用：媒体名・出典ページ」を明示し、出典元のURLを参照して表示する引用の形。複製・再配布はしない）、引用文、ブルワリー・店・銘柄の名称やロゴ等の商標、地図タイル、オープンデータ、ライブラリなど第三者の素材。これらはそれぞれの権利者・提供元の条件に従う。
- 本文は、出典に示した記事・公式情報等で確認した事実を本サイトの言葉で要約・再構成したもの。発言・文章をそのまま引く場合は「」で区別し、必要最小限の範囲にとどめ、出典を併記する。
- 背景地図はOpenFreeMapのベクタータイル（OpenMapTiles、データは © OpenStreetMap contributors、ODbL 1.0）。最寄り駅などの位置情報の一部はOpenStreetMapデータから計算。WikidataはCC0、国税庁・埼玉県・川口市等の公共データは各提供元の利用規約（公共データ利用規約第1.0版・CC BY等）に基づき出典明記のうえ加工・利用。ライセンス未確認の提供元（厚生労働省・さいたま市・越谷市・川越市の食品営業許可、観光データの一部）は存在・掲載の確認のみに用い、詳細を再配布していない。
- 地図表示ライブラリはLeaflet、MapLibre GL JS等のオープンソースソフトウェア。書体は閲覧環境のシステムフォント指定のみで、フォントファイルは配布していない。
- ブルワリー名・店名・銘柄名等は事実の記述・紹介のために用いるもので、権利者との提携・推奨を示すものではない。
- 著作権監査の記録：`data/copyright-audit.md`
