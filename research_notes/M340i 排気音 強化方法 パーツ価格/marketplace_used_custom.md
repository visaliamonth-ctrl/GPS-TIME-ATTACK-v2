# M340i（G20/G21・B58・日本仕様GPF/OPF付き）排気音を大きくする：格安・中古・改造・ワンオフ・流用オプション

調査日: 2026-12-09。為替: 当日の実勢レートを確認できなかったため、指定のフォールバックレートを使用: **$1=¥150、€1=¥165、£1=¥195**。円換算はすべてこのレートによる概算（送料・関税・消費税は含まない）。
ヤフオクのデータは curl で取得したページの埋め込みJSON（`__NEXT_DATA__`）から読み取った。「落札」= 過去約180日の落札済み、「出品中」= 2026-12-09時点で出品中。AliExpressの価格は米国IPから取得した表示価格（USD、送料別）。

アクセスできなかったページ: eBay（.com/.co.uk/.de すべて403）、楽天市場（403/Akamaiブロック）、Yahoo!ショッピング検索（500/エラーページ）、メルカリ（クライアント描画のため商品データなし）、Alibaba検索（JSのみで商品データなし）、aucfan（503）、モノタロウ（接続失敗）、Temu（JS、未解析）、bimmerpost の個別スレッド（403。検索スニペットのみ）。各サイトの検索キーワードは該当する Gaps 欄に記載。

---

## Q1. マーケットプレイスの実際の出品・価格（新品ノーブランド／中国製、中古）

### Takeaway
最も安く「実物」が手に入るのは、ヤフオク／AliExpress のノーブランド製マフラーカッター（約¥3,200〜¥38,000）と、後付けのバルブコントローラー（¥38,500〜¥93,500）。ただしカッターは音量を変えない。中国製のバルブ付きキャットバックは AliExpress で $728〜$1,072（約¥109k〜¥161k）＋送料、ヤフオクの国内転売品は¥80k〜¥300k。M340i 専用の中古純正 M Performance サイレンサーは非常に少なく、確認できた国内出品は1件（¥280,000）のみ。中国製バルブ付きシステムの多くは米国仕様（GPFなし）前提のキャットバックか、「GPF delete」と明記されている。これらは日本仕様車ではGPFの撤去が必要になり、車検NG・違法となる。

### Cited Findings

**ヤフオク：M340i 関連の落札（過去約180日、2026-12-09取得）**
- 「m340i マフラー」の落札は6件。平均¥34,941、最安¥6,380、最高¥155,000 — [ヤフオク落札相場 m340i マフラー](https://auctions.yahoo.co.jp/closedsearch/closedsearch?p=M340i+%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC&b=1&n=100)
  - 「1 PC 排気管 … M340i M440i カーボン ブラックマフラー CBN435」（実体はカッター／チップ。新品・海外発送）: 落札¥6,380（2026-11-18、2026-09-15）、即決¥7,680 — 同上
  - 「BMW G20 前期 M340i テールパイプトリム ブラック 純正品 51128093303」（中古）: 落札¥10,000（2026-11-03） — 同上
  - 「BMW 3 シリーズ G20/G28 M パフォーマンス ブラック スクエア マフラーカッター 330i/340i/440i」（新品）: 落札¥20,888（2026-09-12） — 同上
  - 「【良品】BMW 純正 G29 Z4 M40i 純正マフラー リアピース … BOYSEN 7933805 / G20 M340i ・90 スープラ RZ」（中古）: 落札¥11,000（2026-08-17） — 同上
  - 「【EXBEAT JAPAN】BMW G20 M340i ワンオフ可変バルブ付きステンレスマフラー … GPFデリート」（新品・海外発送）: 落札¥155,000（2026-07-20）。タイトルには「送料込205,000円」とある — 同上
- 関連する落札（同日に別キーワードで取得）:
  - 「BMW G20 3シリーズ 純正 ノーマル マフラーカッター 8679075-05」: ¥3,839（2026-12-07）。「BMW G20 G21 純正マフラーカッター」: ¥21（2026-06-17） — [ヤフオク落札 G20 純正マフラー](https://auctions.yahoo.co.jp/closedsearch/closedsearch?p=G20+%E7%B4%94%E6%AD%A3%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC&b=1&n=100)
  - 「BMW G20 3シリーズ セダン 純正 マフラー 中間マフラー 18307933821」: ¥28,000（2026-06-13）。※どのエンジン用かは記載なし。M340i用と確定できない — 同上
  - アクラポビッチ風のマットカーボン製 G20/G28 用カッター: ¥18,300〜¥18,500 — [ヤフオク落札 G01 M40i マフラー検索結果](https://auctions.yahoo.co.jp/closedsearch/closedsearch?p=G01+M40i+%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC&b=1&n=100)
  - 「BMW M240iクーペ（G42）用 ミルテックスポーツマフラー」（中古）: ¥115,000（2026-06-17）。M240i用なので M340i には付かない（Q2参照） — 同上
  - 「core dev EXB for Dual Flap」フラップコントローラー（G8x M2/M3/M4用）: ¥30,000（2026-11-02） — 同上
- 「bmw m performance」（マフラー・排気系カテゴリ）の落札は過去180日で14件。最安¥3,289、最高¥450,000、平均¥74,544。F80/F82 M3/M4 用が混在しており、M340i 専用品の件数は不明 — [ヤフオク落札 bmw m performance（マフラー）](https://auctions.yahoo.co.jp/closedsearch/closedsearch/bmw%20m%20performance/2084005143/)
- アクラポビッチ／レムス／アイゼンマンの M340i 用中古品は、検索しても落札が見つからなかった（キーワード検索は無関係な商品にフォールバックした）。

**ヤフオク：出品中（2026-12-09時点）、価格の安い順**
- 「BMW 4本出しルック マフラーカッター カバー G20 G21 M340i」: 即決¥3,200 — [ヤフオク M340i マフラー（出品中）](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
- 中国製の4本出しカッター／カーボンチップ（「M340i M240i M440i G20 G21 G22 G23 G42」）: ¥19,100〜¥38,000（複数出品） — 同上
- **3Dデザイン バルブコントローラー**（G20/21 M340i を適合に記載）: ¥38,500 — 同上
- **PLUG connect. EXC**（OBD2差し込み式エキゾーストバルブコントローラー、G20/G21 320i/330i/M340i、日本製）: ¥44,000 — [ヤフオク M340i バルブコントローラー](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%90%E3%83%AB%E3%83%96%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E3%83%BC/0/)
- **ナガホリレーシング ASR マフラーバルブコントローラー**（G20 M340i、カプラーオン、リモコン開閉）: ¥93,499 — 同上
- **「G20 BMW M340i純正加工 ストレート仕様 バルブ／スイッチ付き 接続ジョイント加工 … サーキット」**（中古）: 現在¥66,000、入札0、終了2026-12-11。出品者説明: LCIの純正リアマフラーから吸音材を除去、内部パイプをストレート化、開閉バルブとON/OFFスイッチを新設、「バルブオープン時 音量注意」、サーキット使用推奨。GPFや車検への言及はない — [ヤフオク c1252325383](https://auctions.yahoo.co.jp/jp/auction/c1252325383)
- 中国製のB58「ステンレス製 エキゾースト／マフラー 排気システム」（G20/G22/G42）: 現在価格¥80,000〜¥81,000 — [ヤフオク M340i マフラー（出品中）](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
- EXBEAT JAPAN の G20 M340i ワンオフ可変バルブ付きステンレス（GPFデリート）: 即決¥150,000（送料込¥205,000） — 同上
- **TODOROKI VALVE RS** ワンオフ可変バルブマフラー（M240i G42／M340i G20／M440i、B58）: 即決¥174,800（説明文では送料込¥219,800）。チタン版は¥274,800。海外発送。販売元は「ビマープラス・YAKUMO公式」。どの区間を置き換えるか、GPFの有無、制御方式は記載なし — [ヤフオク n1239260596](https://auctions.yahoo.co.jp/jp/auction/n1239260596)
- 中国製バルブ付きキャットバック／センターパイプ（「ING」「OEM ステンレス製 キャットバック」「Valvetronic SS304」など）: 現在価格¥202,000〜¥277,500。★JTLD★¥248,000、★C.O.C★¥268,000、★ING★¥298,000 — [ヤフオク M340i マフラー（出品中）](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
- BRSS「B58 G20 G22 M340i M440i SUS304 ステンレス バルブ付 マフラー デリートパイプ」: ¥307,000 — [ヤフオク B58 マフラー デリート](https://auctions.yahoo.co.jp/search/search/B58%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC%20%E3%83%87%E3%83%AA%E3%83%BC%E3%83%88/0/)
- 3Dデザイン 4101-32014（G20/G21 M340i xDrive、φ90×4テール、「車検対応」、バルブ付）: ステンレス版¥347,600〜¥370,375、カーボンテール版（4101-32014C）¥416,645〜¥444,125 — [ヤフオク M340i マフラー（出品中）](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)。メーカー公式の定価は G20 M340i ステンレス¥355,000、カーボン¥425,000（税抜） — [3DDesign BMW マフラー](https://www.3ddesign.jp/product_bmw_exhaust.htm)
- 中古の純正 M Performance マフラー: 「超美品 超稀少 BMW G20 M340i G22 M440i 純正 Mパフォーマンスマフラー 日本国内1セットのみ」が¥280,000で出品されていた（検索スニペット。日付と現在の状況は未確認） — [ヤフオク bmw m performance マフラー](https://auctions.yahoo.co.jp/search/search/bmw%20m%20performance%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
- ダウンパイプ（触媒ストレート／キャタレス。日本では公道使用不可）: ¥29,800〜¥67,000（「キャットレスダウンパイプ」¥29,800、ZEROLIBERTY ¥38,800〜¥39,800、ナガホリレーシング ¥49,999〜¥66,999、HYFLOW ¥42,800） — [ヤフオク M340i マフラー（出品中）](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)

**AliExpress（USD、2026-12-09に米国IPで取得。送料別）**
- チップ／カッター: 「1Pc M Performance Logo」$67.19（≒¥10,079）、カーボン4本出しチップ 101mm $74.39（≒¥11,159）、TLXT 1ペア $95.69（≒¥14,354）、カーボン4本出し G20/G21 M340i $96.69（≒¥14,504、10件販売）、純正形状スクエアのブラックチップ $98.89〜$107.69（≒¥14,834〜¥16,154）、カーボンの4本出しアップグレード $239.67（≒¥35,951、17件販売、星5）、2個セットのカーボン4本出し $248.19（≒¥37,229） — [AliExpress wholesale bmw m340i exhaust](https://www.aliexpress.com/w/wholesale-bmw-m340i-exhaust.html)
- 中間パイプ（センター）: CBNT Midpipe $422.29（≒¥63,344）、ACE／「pro」High Flow Midpipe $451.49（≒¥67,724）、CBNT Midpipe with Z-pipe $662.19（≒¥99,329）、「Sports Stainless Steel Mid pipe with Z-pipe」$929.29（≒¥139,394） — 同上
- バルブ付きキャットバック: HMD SUS304 Valvetronic $727.69（≒¥109,154）、ECCF SUS304 Valved Catback（G20/G21/G22/G23/G26、2019-2025）$829.29（≒¥124,394）、CBNT（リモコン付き）$854.09（≒¥128,114）、「Performance Valved Sport Exhaust」$869.89（≒¥130,484）、CBNT チタン $873.09（≒¥130,964、3件販売）、Hetu（リモコン付き）$948.19（≒¥142,229）、CBNT with Z-pipe $969.19（≒¥145,379）、チタン Valvetronic $969.79（≒¥145,469）、**Taibosi「Performance GPF Catback」** $978.29（≒¥146,744）、Valve Mid Pipe Catback $999.69（≒¥149,954）、ECCF チタン $1,072.29（≒¥160,844）、「Customized」$2,207.79（≒¥331,169） — 同上
- ダウンパイプ（AliExpress。触媒レス／「with OPF」表記の物が混在）: $124.89〜$781.89（「HMD Downpipe with OPF」$293.49〜$299.89、「CBNT Downpipe Without OPF」$266.69、「Gen 3 B58 2024+ downpipe」$182.89） — 同上
- 別の AliExpress 出品例: 「CEES performance valvetronic exhaust catback system for BMW G20 M340i 3.0T 2019-2025 304 Stainless」 — [AliExpress CEES](https://www.aliexpress.us/item/3256806274946126.html)（価格はログインリダイレクトのため取得できず）

**Alibaba（B2B）**
- バルブ付き M340i キャットバックの出品は存在する: 「Valvetronic Exhaust System For Bmw M340i … SS304 … With Rc Valve And 4 Tips」、「Factory Valvetronic Exhaust For Bmw G20 M340/m340i G22 …」、「Csz Valve Muffler Midpipe Catback For Bmw M340i … 304 Stainless」、「Factory Price Valve Catback … T304」 — [Alibaba 1601447866036](https://www.alibaba.com/product-detail/Valvetronic-Exhaust-System-for-BMW-M340i_1601447866036.html)、[Alibaba 1600997015005](https://www.alibaba.com/product-detail/Factory-Valvetronic-Exhaust-For-BMW-G20_1600997015005.html)、[Alibaba CSZ](https://www.alibaba.com/product-detail/CSZ-Auto-Performance-Parts-Catback-for_1600928819477.html)、[Alibaba Factory Price](https://www.alibaba.com/product-detail/Factory--Price--Valve--Catback--Exhaust--Pipes_1601053658027.html)
- 検索スニペットの説明: 典型的には1.5mmステンレスでリモコンバルブ付き。Rongdi の出品は「TIG welding」、CSZ は「remote-controlled valve … switching between quiet and sport modes」 — 同上
- （コーディネーター提供の既知価格で、この調査では再確認していない: Yooking $599≒¥89,850、Rongdi $650≒¥97,500、CSZ $500〜730≒¥75,000〜¥109,500、JTLD $799≒¥119,850）

**eBay（直接取得は不可。検索スニペットより）**
- M340i 用バルブ付きキャットバックの出品価格は約$840〜$3,100。「COC Valvetronic catback SS304」$840 or Best Offer（≒¥126,000、送料無料）、別のステンレス製バルブ付き $840、AWE Tuning 3020-11032 Track Cat-Back $1,845（≒¥276,750）、「G20 BMW M340i Valvetronic Catback」$2,300（≒¥345,000）、チタン LCI（2023+）$2,649.99（≒¥397,499）、Valvetronic Designs $3,099（≒¥464,850）。OPF対応を明記した出品はない — [eBay m340i exhaust](https://www.ebay.com/shop/m340i-exhaust?_nkw=m340i+exhaust)
- 「2020-2025 BMW M340I G20 REAR MUFFLER EXHAUST PIPE SILENCER」の出品は存在するが、価格は取得できず — [eBay 318414082585](https://www.ebay.com/itm/318414082585)
- 「Genuine BMW … G20 M340i M340iX Rear Silencer With Exhaust Flap 18307933845」（eBay Malaysia） — [eBay.com.my 194561919252](https://www.ebay.com.my/itm/194561919252)（価格は取得できず）
- （コーディネーター提供: eBay のステンレス製キャットバック $782〜$969≒¥117,300〜¥145,350）

**Amazon.co.jp（2026-12-09取得。米国IPのため USD 表示）**
- 「マフラー カッター 用 M340i G20 G21 G22 G23 M440i G42 M240i」「排気チップ に適合する G20 G22 G26」などの海外出品者のチップ類が並ぶ。表示価格は約 USD 214〜465（≒¥32,100〜¥69,750）で、ヤフオクや AliExpress の同等品より大幅に高い — [Amazon.co.jp 検索 M340i マフラー](https://www.amazon.co.jp/s?k=M340i+%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC)

**楽天市場／Yahoo!ショッピング（スニペットのみ）**
- 楽天 JUNOS TRADING store の「MotorCom」OBD2エキゾーストバルブコントローラー。BMW/ALPINA/GRスープラのバルブ付き一部車種向けで、アプリで OPEN/CLOSE/STOCK を切替。G20 M340i が対応するかは要確認。価格はスニペットに出ていない — [楽天 motorcom-bmw-exv](https://item.rakuten.co.jp/junostradingstore/motorcom-bmw-exv/)
- 楽天 ZEROLIBERTY の M340i/M440i ダウンパイプ（触媒ストレート）。「X5 40i、M340i、M440i、M240i、Z4 M40i(G29)にボルトオン交換可能」とある — [楽天 ZEROLIBERTY](https://item.rakuten.co.jp/zeroliberty/500000968-11/)
- Yahoo!ショッピング（autopartsjp）の Cobra Sport「BMW M340i(G20,G21)/M440i(G22,G23) GPF-back シングルバルブ パフォーマンス マフラー(純正ルック)」。価格は取得できず — [Yahoo!ショッピング Cobra Sport](https://yahoo.shopping-shop.jp/product/1/autopartsjp_auto-bm152/)

**参考：メーカー直販・定価（比較用）**
- Cobra Sport BM152 G20 M340i「Valved GPF/PPF Back to OEM tailpipes」: £1,249.99（税込、≒¥243,748）、税抜£1,041.66。説明は「fits from the GPF section backwards」「replaces the centre and rear sections」で 3"/76.2mm。「does NOT fit the G21 Estate」。シングルバルブ。ページ上は現在在庫なし — [Cobra Sport](https://cobrasport.com/products/bmw-m340i-g20-19-race-gpf-ppf-back-performance-exhaust)
- DCE Parts G20/G21 M340i「GPF/OPF Resonator Delete Midpipe」: €1,099（≒¥181,335、税21%込）。「off-road or motorsport use only」とあり、ダウンパイプにはリマップが必要（PSR リマップ €1,195） — [DCE Parts](https://www.dce-parts.com/products/dce-parts-bmw-g20-g21-m340i-gpf-opf-resonator-delete-midpipe)
- Turner Muffler Delete Kit 044826LA（G20 M340i/G22 M440i）: 掲載によって $429〜$650。ECS では$476.20〜（≒¥64,350〜¥97,500）。チップは別売で約$176〜$259（4本スイベル） — [Turner](https://www.turnermotorsport.com/p-42672215-g20g22-m340m440-muffler-delete/)、[検索結果要約: ECS/ES-Performance](https://es-performance.com/products/turner-motorsport-g2x-m340i-m440i-muffler-delete-kit-4920770)
- Cen-Cal バルブ付きキャットバック $1,849.99（≒¥277,499） — [Cen-Cal](https://cencalmotorsport.com/products/m340i-b58-cen-cal-valved-catback)
- 純正 M Performance リアサイレンサー（G20 M340i、OEM 18302464492）: Nforcd $3,352（≒¥502,800）。Infinite Autowerks $2,473（≒¥370,950）。Autotopnl €2,000（≒¥330,000、オランダでの取付込み販売のみ）。BMW Dubai AED 18,000（予約注文のみ） — [Nforcd](https://www.nforcd.com/products/genuine-bmw-b58d-g20-m340ix-m-performance-exhaust-muffler)、[Infinite Autowerks](https://infiniteautowerks.com/shop/exhaust-downpipe/genuine-bmw-g20-22-m340i-ix-440i-ix-m-performance-exhaust/)、[Autotopnl](https://autotopnl.shop/products/bmw-m-performance-g2x-m340i-m440i-exhaust-rear-silencer)、[BMW Dubai](https://www.shop.bmw-dubai.com/products/m-performance-silencer-system-m240i-g42-m340i-g20-m440i-g22-g23-g26)
- 純正標準リアマフラー（フラップ付き）18307933845: BMWPartsDeal（米国）$913.08（定価$1,359.48）、ECS 約$1,029.89。中古は Aletoparts で$500（≒¥75,000） — [BMWPartsDeal](https://www.bmwpartsdeal.com/parts/bmw-rear_muffler_with_exhaust_fl-18307933845.html)、[ECS](https://www.ecstuning.com/b-genuine-bmw-parts/rear-muffler-with-exhaust-fl/18307933845/)、[Aletoparts](https://aletoparts.com/detail/rear-muffler-with-barrel-for-bmw-3-g20-20-26-b58/)

### Inferences
- 純粋に「安く音を大きくする」実物で国内入手性が高いのは、(1) 後付けバルブコントローラー（¥38,500〜。純正フラップを常時開にする方向）と、(2) ヤフオクの「純正加工ストレート＋バルブ」中古品（¥66,000〜）。音量を変えずに見た目だけ変わるカッターは¥3,200〜。
- AliExpress の中国製バルブ付きキャットバックは本体約¥110k〜¥160k。国際送料（大型荷物で数万円の可能性）と関税・消費税が加わるため、ヤフオクの国内転売（¥200k〜¥300k）との差は実際には小さくなると推測する。
- 「cat-back」と表記された海外製品（Alibaba/AliExpress/eBay/Turner/Cen-Cal など米国市場向け）は、多くが米国仕様（OPFなし）を前提にしているとみられる。日本仕様・欧州仕様は OPF が中間パイプ前部にあるという報告が多く（Q4参照）、取り付けると OPF を撤去する形になる可能性が高い。購入前に「GPF-back」「OPF version」「EU spec」と明記されているかを確認すべき（Cobra Sport の GPF-back や DCE の「Resonated/Non-Resonated」バージョンのように仕様を分けているメーカーもある）。
- 中国製品の品質リスク（溶接の質、板厚、フランジ・ハンガー位置のずれ、バルブのリモコン品質、保証なし）は、検索スニペットでも「weld consistency」が典型的な懸念として挙げられている。返品はほぼ不可と考えるべき。

### Gaps
- メルカリ: 商品データを取得できず。推奨キーワード: 「M340i マフラー」「G20 マフラー 純正」「G20 リアマフラー」「Mパフォーマンス マフラー G20」「M440i マフラー」「スープラ 純正マフラー 7933805」「バルブコントローラー BMW」。
- 楽天市場・Yahoo!ショッピング・モノタロウ: 検索ページはブロックされた。推奨キーワード: 楽天／Yahoo!ショッピング「M340i マフラー」「G20 GPFバック」「M340i バルブコントローラー」「BMW マフラーカッター G20 4本出し」。モノタロウ（汎用品のみの想定）「サイレンサー 汎用 76.3」「マフラーバンド 76」「耐熱バンテージ」「ステンレスパイプ 76.3」。
- eBay US/UK/DE: 個別価格は取得できず。推奨キーワード: eBay.com「m340i muffler」「18307933845」「m340i m performance exhaust used」、eBay.co.uk「m340i rear silencer」「m340i m performance exhaust」、eBay.de「M340i Endschalldämpfer」「M340i M Performance Abgasanlage gebraucht」「G20 OPF Ersatzrohr」。
- Temu / Global Sources: 未取得。推奨キーワード: 「m340i exhaust tips」「G20 exhaust tip quad」「B58 valved catback」。
- aucfan: 503で取得できず。ヤフオクの closedsearch（上記）で代替した。
- 中古アクラポビッチ／レムス／アイゼンマンの M340i 用の国内落札実績は見つからなかった（流通が非常に少ないと推測される）。

---

## Q2. 他の B58 車からの流用（M440i、M240i、X3/X4 M40i、Z4 M40i、GRスープラ、840i/540i/740i）

### Takeaway
互換性の根拠がはっきりしているのは G20 M340i と G22/G23/G26 M440i の組み合わせだけ（M Performance 排気も社外品も共通設定）。Z4 M40i（G29）と GRスープラ（A90）は純正リアマフラーが同一品番 7933805 で、ヤフオクで¥6,800〜¥55,000と非常に安い。ただし M340i の純正リアは別品番 18307933845 で、ボルトオンで付くという根拠は見つからなかった。ダウンパイプは B58 各車でほぼ共通だが、触媒を撤去する部品なので日本では公道不可。

### Cited Findings
- M340i の純正リアマフラー（フラップ付き）は 18307933845。ECS は「BMW G20 M340i B58 3.0L, … M340i xDrive」と一部の G22/G23 M440i に適合と記載 — [ECS 18307933845](https://www.ecstuning.com/b-genuine-bmw-parts/rear-muffler-with-exhaust-fl/18307933845/)。BMWPartsDeal（米国）は「2020-2024 M340i, … M340i xDrive, 2021-2024 M440i, 2022-2024 M440i Gran Coupe」 — [BMWPartsDeal](https://www.bmwpartsdeal.com/parts/bmw-rear_muffler_with_exhaust_fl-18307933845.html)。一方 330i/320i 用は 18307933835／18307933843 で別品番 — [eBay 19065744707](https://www.ebay.com/p/19065744707)、[eBay 14048052717](https://www.ebay.com/p/14048052717)
- bimmerpost: M Performance 排気は G20 M340i と G22/G23/G26 M440i（グランクーペ含む）に適合。共有できるのは M340i/M440i 同士だけで、M240i は別物 — [bimmerpost M Performance Exhaust for m340i, m440i（検索スニペット）](https://g20.bimmerpost.com/forums/showthread.php?t=1988080)
- 部品ガイドの一部は「Gran Coupe には非互換」としており、上記と矛盾する — [go-parts](https://www.go-parts.com/garage/exhaust-muffler-bmw-m440i-bmw-m340i-bmw-m440i-xdrive-2020-2025)
- Z4 G29 側のスレッド: M440i のマフラーは Z4 とは別物で、Z4 純正テールは溶接されている — [bimmerpost G29 quad pipes thread（検索スニペット）](https://g29.bimmerpost.com/forums/showthread.php?t=2096124&highlight=quad&page=3)
- Z4 M40i と GRスープラ RZ の純正リアは同一品番 7933805（Boysen 製）:
  - 「BMW G29 M40i Z4 純正 ノーマル マフラー リアピース … 7933805」: 落札¥9,889（2026-10-17）、¥13,189（2026-07-27）、¥11,000（2026-08-17。タイトルに「/ G20 M340i ・90 スープラ RZ」とあるが、根拠の記載はない） — [ヤフオク落札 G01 M40i マフラー検索](https://auctions.yahoo.co.jp/closedsearch/closedsearch?p=G01+M40i+%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC&b=1&n=100)
  - 「トヨタ A90 スープラ 純正マフラー 7934405」: ¥6,800（2026-06-19）。「DB42 A90 スープラ RZ B58 ノーマル マフラー 7933805 7934405」: ¥12,089（2026-07-08）。「A90 スープラRZ DB02(後期) 純正マフラー 可変バルブ付き」: ¥30,000（2026-07-19）。「DB42 スープラ RZ 純正 リアピース 7933805 7934405」: ¥54,978（2026-07-31） — [ヤフオク落札 スープラ 純正マフラー A90](https://auctions.yahoo.co.jp/closedsearch/closedsearch?p=%E3%82%B9%E3%83%BC%E3%83%97%E3%83%A9+%E7%B4%94%E6%AD%A3%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC+A90&b=1&n=100)
  - 出品中: 「トヨタ 純正 DB06 DB02 DB42 A90 GRスープラ RZ ノーマル マフラー 中間 リア 7933805 G29 Z4 M40i」¥25,289。「90スープラ 中間からリアピースマフラー 純正品」¥25,000。「スープラ DB86 DB26 マフラー BMW 7 934 398」¥33,000。「A90 スープラ 純正 中間パイプ センターパイプ（RZ/SZ-R/SZ共通）」¥2,409 — [ヤフオク スープラ 純正マフラー（出品中）](https://auctions.yahoo.co.jp/search/search/%E3%82%B9%E3%83%BC%E3%83%97%E3%83%A9%20%E7%B4%94%E6%AD%A3%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
- Z4 M40i → M340i の直接流用を確認できる情報は見つからなかった。Z4 用の 3DDesign マフラーは G29 専用設計で、純正マフラーをカットして取り付ける — [3DDesign G29 Z4 M40i](https://www.3ddesign.jp/pro_exhaust_page/4101-32912.htm)
- ダウンパイプの共通性: Milltek の large-bore downpipe は「BMW G42 M240i / G20 M340i & Toyota A90 Supra」に適合 — [Black Forest Industries / Milltek](https://blackforestindustries.com/products/milltek-bmw-g42-m240i-g20-m340i-toyota-a90-supra-large-bore-downpipe-and-de-cat)。bimmerpost では「supra and m340i share ALL downpipes」という逸話的な投稿がある — [bimmerpost Do all downpipes that fit the Supra fit the m340i?](https://g20.bimmerpost.com/forums/showthread.php?t=1802651)。ZEROLIBERTY のダウンパイプは X5 40i/M340i/M440i/M240i/Z4 M40i にボルトオン — [楽天 ZEROLIBERTY](https://item.rakuten.co.jp/zeroliberty/500000968-11/)
- 吸気側の共通部品（参考。排気音ではない）: BMS B58 Gen2 Intake Muffler Delete は G2x 340i、G29 Z4、Supra に共通 — [Hack Engineering](https://www.hackengineering.co.uk/product/bms-b58-gen-2-intake-muffler-delete-toyota-supra-g29-z4-g2x-340i/)
- 世代差（LCI / Gen3 B58）: AliExpress では「2024+ Latest Models for BMW G20 G22 M340i M440i Gen 3 B58 exhaust Downpipe」「HMD … (LCI) 2025- B58」のように後期 B58 専用品が別設定 — [AliExpress](https://www.aliexpress.com/w/wholesale-bmw-m340i-exhaust.html)。BMP Tuning の Milltek axle-back はプリLCI向けで LCI は対象外 — [BMP Tuning（検索要約）](https://www.bmptuning.com/collections/2019-2025-bmw-g21-3-series-330d-30t-i6-b57/products/milltek-axle-back-exhaust-bmw-g20-m340i)
- G21 ツーリング: Cobra Sport の GPF-back は「does NOT fit the G21 Estate」 — [Cobra Sport](https://cobrasport.com/products/bmw-m340i-g20-19-race-gpf-ppf-back-performance-exhaust)。一方 3DDesign 4101-32014 は G20 と G21 の両方で出品されている — [ヤフオク M340i マフラー（出品中）](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
- 330i ← M340i 部品流用（逆方向）の例: G20 330i に M340i 用カッターを付けるには、ノーマルマフラーのエンドをカット調整する必要がある — [Studie Vol.020 M340iパーツ流用](https://www.studie.jp/demo_cars/17164/)
- 欧州 bimmerpost: OPF 車でも、OPF 以前の車（pre-OPF）の中間パイプを流用し、純正の OPF セクションを残す方法がとられている。ただし「USA版と欧州版では Muffler–MidPipe、MidPipe–DownPipe の接続が異なる」という指摘もある — [bimmerpost OPF/GPF 関連スレッド（検索スニペット）](https://g20.bimmerpost.com/forums/showthread.php?t=2035307)、[F30 REMUS cat-back on 340i with OPF](https://f30.bimmerpost.com/forums/showthread.php?t=1816710)

### Inferences
- 「流用で安く」の現実的な候補は **M440i（G22/G23/G26）用の中古 M Performance サイレンサーや社外 M340i/M440i 兼用品**に限られる。Z4/スープラの純正マフラーは品番もレイアウト（ロードスター／クーペ、ホイールベース、出口形状）も異なるため、M340i にボルトオンで付く可能性は低い。ワンオフ製作の「素材」（Boysen 製の純正サイレンサー＋バルブ）として使う発想はあり得るが、加工費のほうが高くつく。
- X3/X4 M40i（G01/G02）、840i（G16）、540i/740i（G30/G11）のリアマフラーを M340i に流用した事例は見つからなかった。ボディ・フロアが異なるため、流用できるのは B58 共通のダウンパイプ周りに限られると推測する（日本では違法）。
- スープラの「アフターパーツが M340i に付く」と言えるのはダウンパイプ（と吸気系）までで、キャットバックやリアは別物。

### Gaps
- RealOEM 本体ページは取得できず。日本仕様（OPF付き）M340i のリアマフラー品番が米国仕様の 18307933845 と同一かどうか、また中間パイプの品番は未確認（VIN で RealOEM／ETK の確認を推奨）。
- Z4/スープラ純正リア 7933805 を G20 に装着した実例は見つからなかった。
- M Performance サイレンサーの日本の定価（BMW Japan アクセサリー価格）は見つからなかった。

---

## Q3. 日本でのワンオフ製作・純正加工（中間ストレート、タイコ抜き、バルブ追加など）の価格と店舗

### Takeaway
工賃の目安（税込・脱着や材料は別）: 切断は1箇所¥3,850、溶接は1箇所¥13,200〜、タイコ抜きは1箇所¥20,000〜、簡単な加工は¥20,000〜¥44,000〜、中間またはリアのストレート化は¥88,000〜、電子バルブ（EVC）の後付けは¥55,000〜、ワンオフのリアピースは¥80,000〜¥120,000（税別）、ワンオフのフルは¥120,000〜¥280,000（税別）。マフラー取付工賃は¥5,500（テールのみ）〜¥10,000（全交換）の例がある。ただし2010年4月以降の車は、認証のないワンオフや加工品では車検に通らない。

### Cited Findings
- **株式会社大和（埼玉県さいたま市岩槻区並木2-10-12、048-749-8581）** のワンオフ価格例（税別、すべてステンレス）: リアピース（砲弾・片側1本出し、センターなし）¥120,000、触媒後フル（砲弾＋センタータイコ）¥160,000、リアピース（左右出し、チタン砲弾＋テール）¥270,000、リアピース（オーバル左右出し）¥240,000、触媒後フル（オーバル左右出し＋センター）¥280,000。サブタイコ追加や音量変更は別料金。作業期間は約1週間。近接騒音の数値を狙った製作は原則せず、依頼すれば対応するが繰り返し測定は追加費用。見積は無料 — [大和 ワンオフマフラー](https://www.yamato-e.jp/mobile/muffler/aboutoneoff.html)
- **LIT DETAIL（大阪府門真市東田町1-3、近畿道門真IC近く、予約制）** の参考工賃（税込・1箇所あたり）: 切断¥3,850、穴埋め溶接 5mmまで¥8,800、5mm〜1cm¥17,600、溶接¥13,200〜、**電子バルブ（EVC）取付¥55,000〜**、**中間ストレート化¥88,000〜**、**リアストレート化¥88,000〜**、ワンオフマフラー1本¥110,000〜。脱着工賃・部品代・材料代は含まない。輸入車・スーパーカーも対応 — [LIT DETAIL](https://www.lit-detail.com/?page_id=48)
- **Tuning Garage REV（大阪・堺、072-350-5284）**: マフラー加工¥44,000〜（税込）、マフラー取付（テールのみ交換）¥5,500、（全交換）¥10,000、ワンオフ片側出し¥165,000〜、左右出し¥220,000〜（材料費別）。「現在、マフラー加工は一時受付をおこなっておりません」とある。加工は「車検対応」、競技用マフラーは公道使用不可 — [Tuning Garage REV](https://tuning-garage-rev.jp/pitwark/muffler.html)
- **フジムラオート（京都市）**: 簡単な加工¥20,000〜、メインマフラーのワンオフ¥80,000〜、後方からのフル¥120,000〜（税別）。**2010年4月頃以降に製作された車は、別途の認証（試験）を受けないとワンオフマフラーで車検に通らない**。試験費用の記載（約¥300,000）はページが文字化けしており不確実 — [フジムラオート](https://www.fujimura-auto.co.jp/html/pd_06.html)
- **タクティカルアート**: タイコ抜き（一箇所）¥20,000〜（税抜）（検索スニペット。ページは503で取得できず）。「近接排気騒音96dB以内でない物は競技専用マフラー」と注記 — [タクティカルアート ギャラリー](http://www.tactical-art.jp/gallery/gallery_list-2543.html?gallery3=2543&category=12337&page=1)
- 知恵袋などの相場感（個人回答）: 簡単なストレート化は「15,000円程度」。触媒以降の左右出しはステンレスで30万円〜、チタンで50万円〜 — [Yahoo!知恵袋 q12264581527](https://detail.chiebukuro.yahoo.co.jp/qa/question_detail/q12264581527)、[Yahoo!知恵袋 q14260376149](https://detail.chiebukuro.yahoo.co.jp/qa/question_detail/q14260376149)
- みんカラの整備記録（2018年）: 純正タイコを切断してストレートに溶接、¥11,000＋税。溶接による電気系統の故障は保証しないことに同意して作業した（車種はスニペットでは BMW 3シリーズとされるが未確認） — [みんカラ 柿本改 ワンオフ中間ストレート加工](https://minkara.carview.co.jp/userid/2616651/car/2331785/4678583/note.aspx)
- 取付工賃の例（G20）: 320i への REMUS 4本出し＋M340i 純正リアディフューザーが「工賃込390,000円(税別)」（2020年8月、Studie） — [Studie Q&A](https://www.studie.jp/questions/50455/)。B Plus による G20 M340i への 3Dデザインマフラー取付では「純正マフラー後部の２本をカット」 — [B Plus](https://www.bplus-bmw.com/16682)
- ヤフオクの「ワンオフ」系の M340i 製品（海外製作の可能性あり）: EXBEAT JAPAN ¥150,000〜¥155,000（送料込¥205,000、GPFデリート）、TODOROKI VALVE RS ¥174,800（送料込¥219,800）、「弊社ワンオフ・ステンレス製 M340i/M440i 可変式リアマフラー＋センターマフラー＋マフラーカッター＋EBMユニット」¥245,000 — [ヤフオク M340i マフラー（出品中）](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
- 国内の B58 向けマフラー開発店 GWAPOTech: 純正センターマフラーには大きなサイレンサーが複数あり、排気効率を抑えている。同社キットはダウンパイプ（ストレートまたは200セル触媒）、等長センターパイプ、可変バルブ付きリアで構成。価格は問い合わせ（業販あり） — [GWAPOTech](https://www.gwapotech.com/post/bmw-g20-g22-m340i-m440i-%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC%E9%96%8B%E7%99%BA%E7%B7%A8)

### Inferences
- M340i で最も安い「加工」ルートは、GPF より後ろの中間サイレンサーを1〜2箇所ストレートパイプに置き換えること。LIT DETAIL の単価で積み上げると、切断2箇所¥7,700＋溶接2箇所¥26,400〜＋パイプ材＋脱着で¥40k〜¥60k程度、同店の「中間ストレート化」パッケージなら¥88,000〜＋脱着と推定する。純正リアのタイコ抜き（1箇所¥20,000〜）のほうが安いが、リアには純正フラップがあり、こもり音や警告灯のリスクは未検証。
- 「可変バルブ後付け」はワンオフ店で¥55,000〜（LIT DETAIL）。ただし M340i は純正でフラップを持つため、純正フラップを常時開にするコントローラー（¥38,500〜）のほうが安く、元に戻せる。
- 大阪（LIT DETAIL・REV）と埼玉（大和）は価格表を公開している。東京・名古屋の BMW 対応ワンオフ店の公開価格表は今回見つからなかった。

### Gaps
- 東京・名古屋の店舗名と価格表は見つからなかった（例: 「ワンオフマフラー 東京 BMW」「マフラー加工 名古屋 輸入車」で要調査）。
- G20 M340i で実際に施工したワンオフや純正加工の見積・施工記録（みんカラ整備手帳）は見つからなかった。
- G20 の純正マフラー脱着工賃（ディーラー／専門店）の具体額は見つからなかった。REV の¥10,000は全車種共通の目安。

---

## Q4. DIY・低コスト改造（フロント／センターサイレンサーのストレート化、レゾネーター撤去、穴あけ、バッフル除去、マフラーデリート、Xパイプ）のオーナー報告

### Takeaway
米国仕様の M340i は「レゾネーターなし」とされ、欧州・日本仕様は中間パイプ前部に OPF が入るという報告が多い（ダウンパイプ内とする反論もある）。そのため、日本仕様での「レゾネーター撤去」は実質的に OPF の撤去または中間サイレンサーの撤去を意味しうる。前者は違法でエンジン警告灯（EML）が点灯するリスクがある。後者（GPF後方の中間サイレンサーのストレート化）が最も安く、合法性も相対的にましなグレーゾーン。リアマフラーデリート（Turner キット$429〜）は音量が最大になるが、こもり音の報告がまちまちで、車検NG。

### Cited Findings
- 米国仕様の M340i は「dual non-resonated exhaust」で、ダウンパイプからマフラーまで2本のパイプ。レゾネーターは吸気側にしかない、との複数の投稿。一方、中間パイプの太い部分をレゾネーターと思っていた投稿者もいる。DCE は「OPF/Resonator Delete Midpipe」として販売しており、表現が一致しない — [bimmerpost Resonator delete or no](https://g20.bimmerpost.com/forums/showthread.php?t=2056758)、[DCE Parts](https://www.dce-parts.com/products/dce-parts-bmw-g20-g21-m340i-gpf-opf-resonator-delete-midpipe)
- OPF の位置: 「OPF is on the mid pipe for European models and my US model does not have OPF」（2025年の G20 スレッド）、「the OPF is in the mid pipe, first box after the joiner」。反対に、2026年の M440i の投稿者は「GPF/OPF filter is in the downpipe」と主張 — [bimmerpost OPF/GPF addition to B58](https://g20.bimmerpost.com/forums/showthread.php?t=2035307)、[bimmerpost OPF filter](https://g20.bimmerpost.com/forums/showthread.php?t=1797800)、[bimmerpost Not Happy, new 26 with GPF exhaust](https://g20.bimmerpost.com/forums/showthread.php?t=2214952)、[F30 OPF and its location](https://f30.bimmerpost.com/forums/showthread.php?t=1699875)
- 「OPF/GPF modification. Converting the OPF to a resonator」（OPF の中身を抜いてレゾネーター化する）という G20 スレッドがある — [bimmerpost](https://g20.bimmerpost.com/forums/showthread.php?t=2199007)
- レゾネーター撤去キットの費用感: Z4 G29 で「~$700」、少なくとも切断が必要で溶接が要る場合もある。G80 M3 では「Total cost with controller was $600」。ショップ作業は「前後をカットしてストレートパイプを溶接」 — [bimmerpost G29 mid pipe resonator delete](https://g29.bimmerpost.com/forums/showthread/2252706/thoughts-on-mid-pipe-resonator-delete)、[bimmerpost G80 Resonators](https://g80.bimmerpost.com/forums/showthread.php?t=1951972)
- こもり音: F30 335i で2次レゾネーターを撤去した例は「drone … definitely prominent」。Z4 オーナーは「resonators tend to reduce drone and raspyness」、スープラオーナーの間でも賛否が分かれる — [F30 340i resonator delete](https://f30.bimmerpost.com/forums/showthread.php?t=1272159)、[G29 thread](https://g29.bimmerpost.com/forums/showthread/2252706/thoughts-on-mid-pipe-resonator-delete)
- バブリング（アフターファイア音）: 「BMW tuned out the burbles and upshift sounds on all 2021+ model year m340i/m440i」。復活させるには MHD や bm3 などのチューンが必要 — [bimmerpost Resonator delete or no（検索スニペット）](https://g20.bimmerpost.com/forums/showthread/2056758/resonator-delete-or-no)
- Turner マフラーデリート（G20 M340i/G22 M440i）は純正のカット位置で接続し、純正のスリーブクランプを再利用する。チップ形状は選択式 — [bimmerpost 検索要約 / Turner](https://www.turnermotorsport.com/p-42672215-g20g22-m340m440-muffler-delete/)
- Cobra Sport の注意書き: 「EML lights may activate after removing the standard O/E catalyst」（リマップ推奨）。DCE の中間パイプも「off-road or motorsport use only」 — [Cobra Sport](https://cobrasport.com/products/bmw-m340i-g20-19-race-gpf-ppf-back-performance-exhaust)、[DCE Parts](https://www.dce-parts.com/products/dce-parts-bmw-g20-g21-m340i-gpf-opf-resonator-delete-midpipe)
- Cobra の説明: GPF の導入で直6の音が抑えられており、アフターマーケット品は GPF-back として作られている。BMP Tuning は、GPF 後方の交換なら ECU 変更は必須ではないとしている — [検索要約: Cobra Sport / BMP Tuning](https://cobrasport.com/products/bmw-m340i-g20-19-race-gpf-ppf-back-performance-exhaust)
- 国内事例: ヤフオクに「純正リア（LCI）の吸音材除去＋内部ストレート化＋バルブ／スイッチ追加」の加工済み中古品（現在¥66,000、「バルブオープン時 音量注意」、サーキット推奨）がある — [ヤフオク c1252325383](https://auctions.yahoo.co.jp/jp/auction/c1252325383)
- 純正タイコ抜きの DIY 例（別車種 GR86）: スポット溶接部から切り開いて中身を除去。純正の板厚は約1mmと薄く、溶接は専門業者に依頼。作業は12時間以上で上級者向け — [みんカラ GR86 タイコ抜き](https://minkara.carview.co.jp/userid/3030201/car/3407635/7346968/note.aspx)
- 中古マフラーの注意: バルブアクチュエーターの点検（バルブのガタつき・異音）と、溶接に必要な入口パイプ長の確認 — [go-parts](https://www.go-parts.com/garage/exhaust-muffler-bmw-m440i-bmw-m340i-bmw-m440i-xdrive-2020-2025)
- 中間パイプ（Xパイプ／Zパイプ）の中国製品: AliExpress で CBNT Midpipe $422.29、Z-pipe 付き $662.19〜$929.29 — [AliExpress](https://www.aliexpress.com/w/wholesale-bmw-m340i-exhaust.html)

### Inferences
- 日本仕様 M340i で「安く・GPFを残して・音を上げる」なら、(a) GPF より後ろの中間サイレンサーのストレート化（ワンオフ店で¥40k〜¥90k程度と推定）か、(b) 純正リアのタイコ抜き（¥20k〜＋脱着）が最安クラス。ただし米国の「resonator delete」部品は、日本仕様では OPF 撤去になる可能性が高いので流用しないこと。
- 穴あけやバッフル除去は、「騒音低減機構を容易に除去できる」構造の禁止や近接排気騒音の基準に触れやすく、車検時の純正戻しが前提になる。
- 2021年以降のモデル（日本の LCI 含む）はバブリングがソフトウェアで抑えられているため、配管加工だけでは「パンパン音」は戻らない。チューン（MHD/bm3）は別途必要で、日本では保証や車検上のリスクがある。

### Gaps
- 日本仕様（OPF 付き）G20 M340i の中間パイプ内部構造（OPF の後ろにサイレンサーが何個あるか）を写真や図で確認できる一次資料は見つからなかった。GWAPOTech の「センターに大きなサイレンサーが複数」という記述のみ。
- G20 M340i で中間ストレート化やリアのタイコ抜きをした国内オーナーの音量測定値（dB）、こもり音、DTC の報告は見つからなかった。
- 実際に「穴あけ」をした事例は見つからなかった。

---

## Q5. その他の安価なアイデア（大径テール、断熱バンテージ、バルブ固定・常時開など）

### Takeaway
音量を実際に上げる安価な手段は「純正フラップを常時開にする」こと。市販のコントローラーは¥38,500〜¥93,500（ヤフオク）。テールカッターの交換（¥3,200〜¥38,000）は見た目だけで、音量はほぼ変わらない。断熱バンテージが音量に効くという根拠は見つからなかった。

### Cited Findings
- 純正フラップの存在: Turner のバルブ付きキャットバックは「純正のエキゾーストバルブを利用し、ドライブモードに応じて音色を変える」（Comfort は控えめ、Sport は開放）。Milltek 製品は純正バルブアクチュエーターの流用が必要。BMP Tuning は右側の出口がバルブ付きとしている — [Turner](https://www.turnermotorsport.com/p-37419759-g20g22-m340m440-performance-valved-cat-back-exhaust-gloss-black-diffuser/)、[BimmerWorld Milltek](https://www.bimmerworld.com/Exhaust/Cat-Backs/Milltek-Sport-Axle-Back-Exhaust-No-Tips-G20-M340i.html)、[BMP Tuning（検索要約）](https://www.bmptuning.com/collections/2019-2025-bmw-g21-3-series-330d-30t-i6-b57/products/milltek-axle-back-exhaust-bmw-g20-m340i)
- バルブコントローラー（国内）: 3Dデザイン¥38,500（G20/21 M340i 記載）、PLUG connect. EXC¥44,000（OBD2差し込み、G20/G21 M340i、日本製）、ナガホリレーシング ASR¥93,499（カプラーオン、リモコン） — [ヤフオク M340i バルブコントローラー](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%90%E3%83%AB%E3%83%96%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E3%83%BC/0/)。楽天の MotorCom（OBD2、OPEN/CLOSE/STOCK）もある — [楽天 MotorCom](https://item.rakuten.co.jp/junostradingstore/motorcom-bmw-exv/)
- Dinan の axle-back は純正70mmより太い76mm配管と2個目のバルブを採用（参考） — [JEGS Dinan](https://jegs.com/i/Dinan/421/D660-0085/10002/-1)
- テール／カッター交換: Yahoo・AliExpress・Amazon の価格は Q1 を参照。M340i の純正トリムはフェイク形状で、Turner のキャットバックは「genuine quad 3.5" … tips, which replace the factory faux tips」 — [Turner（検索要約）](https://www.turnermotorsport.com/p-37419759-g20g22-m340m440-performance-valved-cat-back-exhaust-gloss-black-diffuser/)
- 吸気音の強化（排気ではないが体感音量に影響）: BMS B58 Gen2 Intake Muffler Delete（G2x 340i/Z4/Supra） — [Hack Engineering](https://www.hackengineering.co.uk/product/bms-b58-gen-2-intake-muffler-delete-toyota-supra-g29-z4-g2x-340i/)

### Inferences
- 最小コストで「最も音が変わる」合法寄りの手段は、純正フラップの常時開化だと考える（純正の消音構造はそのまま、取り外せば元に戻る）。ただしフラップの開閉は純正の騒音認証の前提なので、常時開にすると車検時の近接排気騒音が上がる可能性があり、車検時は STOCK モードに戻すべき。
- カッターや大径テールは音質・音量をほぼ変えない（見た目だけ）。断熱バンテージは排気温度や配管表面温度の対策で、音量アップを期待すべきではない（根拠となる資料は見つからなかった）。
- アクチュエーターのリンクを機械的に固定したり、コネクタを抜いたりする方法は、故障コードやエンジン警告灯の原因になる可能性があり、今回は裏付けが取れなかった（下記 Gaps）。

### Gaps
- G20 M340i のフラップアクチュエーターが電動かバキュームか、コネクタを抜いたときに DTC が出るかどうかの一次情報は見つからなかった。
- BimmerCode などのコーディングでフラップを常時開にできるかどうかは未確認。
- 断熱バンテージの音への効果について、信頼できる情報は見つからなかった。

---

## Q6. 適合（GPF付き日本仕様 vs 米国仕様 non-GPF）と日本の法規・車検

### Takeaway
2010年4月以降に製作された車では、交換用マフラーに「性能等確認済表示」（JASMA/JQR等）、E/eマーク、または純正表示などが必要で、加速走行騒音82dB以下という要件がある。ワンオフ品や純正加工品は、原則として車検に通らない。GPF や触媒の撤去（中国製の「GPF delete」品、ダウンパイプ、米国仕様キャットバックの流用）は排ガスの不正改造にあたり、輸入車の OBD 検査（2025年10月開始）でも問題になりうる。

### Cited Findings
- 国交省の資料: 2010年4月1日から「マフラー事前認証制度」を導入。適合と認められる表示は ①純正品表示 ②装置型式指定表示 ③性能等確認表示 ④ECE規則適合品表示（Eマーク） ⑤EU指令適合品表示（eマーク）。表示がない場合は、公的試験機関の試験結果等で加速走行騒音82dB以下を示す必要がある。**騒音低減機構を容易に除去できるマフラーの装着は禁止**で、使用過程車にも適用 — [国交省 PDF 001406794](https://www.mlit.go.jp/common/001406794.pdf)、[JQR 規制資料](https://www.jaos.co.jp/files/kisei/jqr_kisei_1103.pdf)
- 罰則: 不正改造を実施した者は6ヶ月以下の懲役または30万円以下の罰金。使用者には整備命令が出され、従わない場合は50万円以下の罰金 — [国交省 PDF 001406794（検索要約）](https://www.mlit.go.jp/common/001406794.pdf)
- 2016年10月以降の生産車は、近接排気騒音が車検証記載値（車種ごとに異なる）＋5dB以内とする相対値規制がある、と整理する解説記事がある（日付の解釈は記事によって異なり、一次資料での確認が必要） — [car-me 記事](https://car-me.jp/custom/articles/5028)、[office-tree ブログ](https://office-tree.jp/blog/vehicle/muffler-koukan-souon-kisei/)
- ワンオフ店の見解: 2010年4月以降の車はワンオフでは認証がないため車検に通らない（フジムラオート）。96dBを超えるものは競技専用（タクティカルアート） — [フジムラオート](https://www.fujimura-auto.co.jp/html/pd_06.html)、[タクティカルアート](http://www.tactical-art.jp/gallery/gallery_list-2543.html?gallery3=2543&category=12337&page=1)
- REMUS の M340i 用製品には「※eマークなし(車検非対応、競技用)」と表記されたものがある — [阿部商会 REMUS BMW](https://abeshokai.jp/remus/l_bmw.html)。3Dデザイン 4101-32014 は「車検対応」と表記して販売 — [ヤフオク出品](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)、[3DDesign](https://www.3ddesign.jp/product_bmw_exhaust.htm)
- OBD 検査は2025年10月1日から輸入車にも拡大された。初度登録から10ヵ月未満の車は不要。DoIP 対応のスキャンツールが必要な型式もある — [国交省 事務連絡（検索要約）](https://www.mlit.go.jp/jidosha/content/001906700.pdf)、[BSR web](https://bsrweb.jp/article/352614)
- 欧州仕様と米国仕様の違い: 米国・カナダの M340i は OPF なし、欧州は中間パイプに OPF（bimmerpost の複数投稿。一部で反論あり）。Vivid Racing は IPE の「non-OPF catback」を G20/G21 M340i 用に別設定している — [bimmerpost OPF/GPF addition to B58](https://g20.bimmerpost.com/forums/showthread.php?t=2035307)、[Vivid Racing IPE non-OPF](https://www.vividracing.com/bmw-ipe-dual-side-nonopf-catback-exhaust-system-with-chrome-tips-for-g20-g21-m340i-20192025-p-156370167.html)
- 販売者自身の表記の例: EXBEAT「GPFデリート」、DCE「off-road or motorsport use only」「may violate the U.S. Clean Air Act」、Cobra「accepts no responsibility for the use of parts which remove emissions devices on the public highway」 — [ヤフオク落札](https://auctions.yahoo.co.jp/closedsearch/closedsearch?p=M340i+%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC&b=1&n=100)、[DCE](https://www.dce-parts.com/products/dce-parts-bmw-g20-g21-m340i-gpf-opf-resonator-delete-midpipe)、[Cobra Sport](https://cobrasport.com/products/bmw-m340i-g20-19-race-gpf-ppf-back-performance-exhaust)

### Inferences
- **車検NG・違法として明確に警告すべきもの**: GPF デリート品（EXBEAT など）、触媒ストレート・キャタレスのダウンパイプ（ヤフオク¥29,800〜、AliExpress $125〜）、OPF の中身抜き、米国仕様（non-OPF）キャットバックを OPF を外して装着すること。
- **車検NG（騒音や表示の問題。純正戻しが前提）**: ワンオフマフラー全般、純正加工（ストレート化、タイコ抜き、吸音材除去）、マフラーデリート、e マークのない中国製キャットバック、e マークなしの REMUS など。
- **相対的に安全**: 「車検対応」表記で性能等確認済表示のある 3Dデザインなど（ただし¥355k〜で高額）、E/e マーク付きの GPF-back 品（Cobra に e マークがあるかは未確認）、純正 M Performance サイレンサー（純正品表示）、純正フラップのコントローラー（車検時に STOCK へ戻す）。
- OPF 撤去で DTC が出た状態は、OBD 検査の対象型式なら不合格になると推測する（G20 M340i の日本型式が対象リストに入っているかは未確認）。

### Gaps
- G20 M340i（3BA-5U30 等、LCI 含む）が OBD 検査の対象型式に入っているかは未確認（国交省の対象型式リストでの確認が必要）。
- 輸入車の相対値規制（車検証の近接排気騒音値＋5dB）の正式な適用日を、一次資料で確認できなかった。
- Cobra Sport・中国製 GPF-back 品の E/e マークの有無は不明。

---

## Q7. 安い順の項目リスト（目的：最安から並べた具体的オプション）

### Takeaway
最安から順に、カッター（音は変わらない）→ 中古の純正部品（流用の根拠は弱い）→ バルブコントローラー → 加工済み中古の純正マフラー → ワンオフ店での中間・リアのストレート化 → 中国製バルブ付きキャットバック → 国内ワンオフ／転売品 → 車検対応の国内ブランド品と純正 M Performance、の順。日本仕様車で GPF を残したまま、ある程度合法的に音を上げる最安ラインは「コントローラーで純正フラップを常時開」（¥38.5k〜）。

### Cited Findings
（価格は税・送料別の場合あり。円換算は $1=¥150、€1=¥165、£1=¥195）
1. G20/G21 純正マフラーカッター（中古）¥21〜¥3,839（ヤフオク落札）。**音量変化なし** — [ヤフオク落札](https://auctions.yahoo.co.jp/closedsearch/closedsearch?p=G20+%E7%B4%94%E6%AD%A3%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC&b=1&n=100)
2. 4本出しルックのカッターカバー ¥3,200（ヤフオク出品中）。**音量変化なし** — [ヤフオク](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
3. CBN435 カーボンチップ ¥6,380〜¥7,680（落札・出品中）。**音量変化なし** — [ヤフオク落札](https://auctions.yahoo.co.jp/closedsearch/closedsearch?p=M340i+%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC&b=1&n=100)
4. A90 スープラ／Z4 M40i 純正リアマフラー（7933805/7934405）¥6,800〜¥13,189（落札）、¥25,000〜¥55,000（出品中）。**M340i へのボルトオンの根拠なし。ワンオフの素材扱い** — [ヤフオク落札 スープラ](https://auctions.yahoo.co.jp/closedsearch/closedsearch?p=%E3%82%B9%E3%83%BC%E3%83%97%E3%83%A9+%E7%B4%94%E6%AD%A3%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC+A90&b=1&n=100)
5. AliExpress のチップ類 $67〜$301（≒¥10k〜¥45k）。**音量変化なし** — [AliExpress](https://www.aliexpress.com/w/wholesale-bmw-m340i-exhaust.html)
6. 純正タイコ抜き（ワンオフ店）1箇所¥20,000〜＋脱着。**車検NG** — [タクティカルアート](http://www.tactical-art.jp/gallery/gallery_list-2543.html?gallery3=2543&category=12337&page=1)、[フジムラオート](https://www.fujimura-auto.co.jp/html/pd_06.html)
7. ヤフオクの中国製カッター／チップ ¥19,100〜¥38,000。**音量変化なし** — [ヤフオク](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
8. **3Dデザイン バルブコントローラー ¥38,500**、PLUG connect. EXC ¥44,000、ナガホリ ASR ¥93,499。純正フラップの常時開化。車検時は STOCK に戻す — [ヤフオク](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%90%E3%83%AB%E3%83%96%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E3%83%BC/0/)
9. 中国製センターパイプ（AliExpress）$422〜$929（≒¥63k〜¥139k）。**米国仕様前提だと OPF 撤去の可能性。車検NG** — [AliExpress](https://www.aliexpress.com/w/wholesale-bmw-m340i-exhaust.html)
10. 加工済み中古の純正リア（LCI、ストレート化＋バルブ／スイッチ）現在¥66,000。**車検NG・サーキット推奨** — [ヤフオク c1252325383](https://auctions.yahoo.co.jp/jp/auction/c1252325383)
11. Turner マフラーデリート $429〜$650（≒¥64k〜¥98k）＋チップ$176〜$259。**車検NG** — [Turner](https://www.turnermotorsport.com/p-42672215-g20g22-m340m440-muffler-delete/)
12. 中古の純正標準リア 18307933845 $500（≒¥75k、Aletoparts）。新品は$913（≒¥137k）。これは「音を上げる」部品ではない（加工ベースや戻し用） — [Aletoparts](https://aletoparts.com/detail/rear-muffler-with-barrel-for-bmw-3-g20-20-26-b58/)、[BMWPartsDeal](https://www.bmwpartsdeal.com/parts/bmw-rear_muffler_with_exhaust_fl-18307933845.html)
13. ヤフオクの中国製 B58 ステンレス排気システム 現在価格¥80,000〜¥81,000（入札中）。**車検NG。OPF 適合は要確認** — [ヤフオク](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
14. LIT DETAIL の中間ストレート化／リアストレート化 ¥88,000〜（脱着・材料別）。EVC（電子バルブ）後付け ¥55,000〜。**車検NG** — [LIT DETAIL](https://www.lit-detail.com/?page_id=48)
15. Alibaba のバルブ付きキャットバック $500〜$799（≒¥75k〜¥120k、コーディネーター提供値）。AliExpress は$728〜$1,072（≒¥109k〜¥161k）。eBay は$782〜$969（≒¥117k〜¥145k）と COC $840（≒¥126k）。**米国仕様（non-GPF）前提の可能性が高い。車検NG** — [AliExpress](https://www.aliexpress.com/w/wholesale-bmw-m340i-exhaust.html)、[eBay](https://www.ebay.com/shop/m340i-exhaust?_nkw=m340i+exhaust)
16. 大和のワンオフ リアピース ¥120,000（税別）、フル¥160,000〜¥280,000（税別）。**車検NG（認証なし）** — [大和](https://www.yamato-e.jp/mobile/muffler/aboutoneoff.html)
17. EXBEAT JAPAN の G20 M340i ワンオフ可変バルブ ¥150,000〜¥155,000（送料込¥205,000）。**GPF デリート＝違法** — [ヤフオク](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
18. TODOROKI VALVE RS ¥174,800（送料込¥219,800）、チタン¥274,800。仕様・GPF の扱いは不明 — [ヤフオク n1239260596](https://auctions.yahoo.co.jp/jp/auction/n1239260596)
19. DCE の OPF/Resonator Delete Midpipe €1,099（≒¥181k）。**オフロード専用・違法** — [DCE](https://www.dce-parts.com/products/dce-parts-bmw-g20-g21-m340i-gpf-opf-resonator-delete-midpipe)
20. ヤフオクの中国製バルブ付きキャットバック（国内転売）¥202,000〜¥298,000 — [ヤフオク](https://auctions.yahoo.co.jp/search/search/M340i%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
21. Cobra Sport の GPF-back バルブ付き £1,249.99（≒¥244k）。GPF を残す。G21 には不適合 — [Cobra Sport](https://cobrasport.com/products/bmw-m340i-g20-19-race-gpf-ppf-back-performance-exhaust)
22. 中古の純正 M Performance マフラー（G20 M340i/G22 M440i）¥280,000（ヤフオク出品、時期未確認） — [ヤフオク](https://auctions.yahoo.co.jp/search/search/bmw%20m%20performance%20%E3%83%9E%E3%83%95%E3%83%A9%E3%83%BC/0/)
23. 3Dデザイン 4101-32014（車検対応、バルブ付き）¥347,600〜¥370,375（定価¥355,000税抜）、カーボン¥416,645〜¥444,125 — [3DDesign](https://www.3ddesign.jp/product_bmw_exhaust.htm)
24. 新品の純正 M Performance サイレンサー $2,473〜$3,352（≒¥371k〜¥503k） — [Infinite Autowerks](https://infiniteautowerks.com/shop/exhaust-downpipe/genuine-bmw-g20-22-m340i-ix-440i-ix-m-performance-exhaust/)、[Nforcd](https://www.nforcd.com/products/genuine-bmw-b58d-g20-m340ix-m-performance-exhaust-muffler)

### Inferences
- 「安くて実際に音が上がり、GPF を残し、元に戻せる」という条件で最も合理的なのは、No.8（フラップコントローラー）。次点は、GPF 後方の中間ストレート化（No.14、純正部品を保管しておけば戻せるが車検NG）。
- 中国製キャットバック（No.15・20）は、購入前に「GPF-back／EU OPF 版か」「G21 に適合するか」「LCI（2022年後半以降）に適合するか」「バルブがリモコン式か純正連動か」を確認しない限り、日本仕様では違法・不適合のリスクが高い。

### Gaps
- 中国製キャットバックの国際送料・関税込みの総額は算出できなかった（出品ごとに異なる）。
- メルカリ・楽天・eBay の具体的な中古価格は、ブロックされたため取得できなかった（Q1 Gaps のキーワードを参照）。
