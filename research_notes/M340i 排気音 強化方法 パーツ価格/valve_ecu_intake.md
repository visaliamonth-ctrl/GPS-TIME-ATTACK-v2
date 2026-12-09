# M340i（G20/G21・B58・日本仕様GPF付き）マフラー交換以外で音量を上げる方法：フラップ制御・ECUバブリング・吸気音・サウンドジェネレーター

調査日: 2026-12-09。ウェブ調査のみ。g20.bimmerpost.com は直接取得すると HTTP 403 が返ったため、Bimmerpost からの引用はすべて検索結果の抜粋（スニペット）に基づき、投稿単位では確認できていない。価格は販売店の掲載価格をその時点で記録したもので、多くの掲載ページに日付がない。

---

## Q0. 為替レートと価格一覧（安い順）

### Takeaway
2026年12月7日の日本銀行17:00時点レートは $1≈¥160.7、€1≈¥174.0（以前の想定値 $150/€165 より円安）。GBP/JPY は見つからなかったため、指示どおり代替値 £1=¥195 を使用（実勢では円換算が実際より低めに出ている可能性が高い）。無料の方法（ヒューズ抜き、LCIのサークリップ外し、コネクター外し）が最も安い。お金をかける場合、最安クラスは BimmerCode（約¥8,000）と BMS インテークマフラーデリート（約¥6,300〜12,900）。

### Cited Findings
- **為替（2026-12-07、日銀17:00 JST）:** USD/JPY 160.65–67（中心相場 160.77）、EUR/JPY 173.97–174.01、EUR/USD 1.0829–30。 — [Bank of Japan Foreign Exchange Rates 2026-12-07](https://www.boj.or.jp/en/statistics/market/forex/fxdaily/fxlist/fx261207.pdf)
- 12月2日には USD/JPY が一時 161.47 まで上昇。 — [MUFG Research JPY weekly 7 Dec 2026](https://mufgresearch.com/fx/jpy-weekly-7-december-2026/)
- **本ノートの換算レート:** $1=¥160.7、€1=¥174.0（日銀）、£1=¥195（**代替値。2026年12月の GBP/JPY は見つからず**）。AUD と CAD は換算していない（レート未入手）。

**価格一覧（安い順。¥ は上記レートでの換算。対象外と明記したものはマフラー交換が必要）**

| # | 方法 / 製品 | 掲載価格（原通貨） | 円換算 | 備考 |
|---|---|---|---|---|
| 1 | 後席側ヒューズ抜き（F203/F205、7.5A） | 0 | ¥0 | フォーラム報告。故障コード（DTC）が残る可能性あり |
| 2 | LCI車のバルブ用サークリップを外す / アクチュエーターのコネクター外し | 0 | ¥0 | フォーラム報告 |
| 3 | ENET 有線ケーブル（汎用、eBay） | £12.50（約$16.82） | 約¥2,400–2,700 | BimmerCode/E-Sys 用 |
| 4 | BMS Intake Muffler Delete（B58） | $39（セール）– $79.99 | ¥6,300–12,900 | 吸気音 |
| 5 | BimmerCode フル版 | $49.99 | 約¥8,000 | 依頼者の既知情報。今回は再確認していない |
| 6 | bm3 ワイヤレス OBD アダプター（ECS） | $99 | 約¥15,900 | |
| 7 | BMS BOV アダプター（**Gen3 B58 のみ**） | 約$99 | 約¥15,900 | 2025年以降の G20 Gen3 用 |
| 8 | 汎用 WiFi ENET アダプター（Newegg） | $117.28–144.99 | ¥18,800–23,300 | |
| 9 | 純正交換用フラップアクチュエーター（BimmerWorld） | $132.32 | 約¥21,300 | |
| 10 | MG Flasher B58 ライセンス | $285–299（$315.99 表示もあり） | ¥45,800–48,000 | OTS マップは別売。アンロックは別料金 |
| 11 | Kufatec Sound Booster Pro モジュール（F系 BMW 向け） | €386.10–390.64 | ¥67,200–68,000 | G20 適合は未確認 |
| 12 | bootmod3 B58 ライセンス（英国） | £359.99 | 約¥70,200（£ 代替レート） | 米国 $595–694 = ¥95,600–111,500 |
| 13 | MST インテーク / ARMA Speed アルミベース / Dinan PEX | $518.99 / $520 / $539.99 | ¥83,400–86,800 | |
| 14 | 3Tech Racing 電動可変バルブ（51mm、汎用） | ¥84,800 | ¥84,800 | 排気管の切断・溶接が必要 = 排気系の改造 |
| 15 | MHD Super License（B58） | $542.95–595 | ¥87,300–95,600 | 単品購入：Flasher $249 + マップパック $99 |
| 16 | Akrapovič Sound Kit P-HF1351 | €466.93 / $536.76–667.81 | ¥81,200–107,300 | **Akrapovič Evolution 排気システム（受信ユニット付き）が必要。単体では効果なし** |
| 17 | Dinan カーボンインテーク | $584.99–633.99 | ¥94,000–101,900 | 密閉型で静か |
| 18 | BMS Elite チャージパイプ + BOV キット（B58TU Gen2） | $629 | 約¥101,100 | |
| 19 | JB4 Gen3（2025年以降） | $699（定価 $778） | ¥112,300（¥125,000） | バブリング（バブル音）制御は確認できず |
| 20 | mbFAST Tuning「バブリングのみ」G20 M40i（B58） | ¥154,000（税込）+ 工賃 ¥11,000 | ¥165,000 | 2021年式まで。2022年以降は個別見積もり |
| 21 | Thor 電子排気音スピーカー 1基 | $1,049.85（税抜）– $1,400 | ¥168,700–225,000 | 汎用品 |
| 22 | PSR Parts 外付け ECU | €1,012.76 / $1,096 | 約¥176,200 | 書き換えではなく外付け機器 |
| 23 | Kufatec Sound Booster PRO フルキット | €1,134.49 | 約¥197,400 | |
| 24 | mbFAST ECU チューン（バブリング無料）G20 M40i | ¥198,000 + ¥11,000（必要時はアンロック +¥33,000） | ¥209,000–242,000 | |
| 25 | ARMA Speed フルカーボン / Eventuri | $1,208 / $1,495 | ¥194,100 / ¥240,200 | |
| 26 | digi-tec M340i ECU チューン | ¥253,000（税込） | ¥253,000 | バブリングのオプション記載なし |
| 27 | MANHART ECU マッピング G20 M340i | €1,540 | 約¥268,000 | |
| 28 | DME ベンチアンロック（2020年6月以降の DME） | AUD 1,499.99（MODE/FEMTO）/ $1,800（Kies） | Kies 分で約¥289,300 | MHD/bm3/MGF を使う前に必要な場合あり |
| 対象外 | Valvetronic Designs バルブ付きキャットバック（コントローラー付属） | $2,999–3,999 | ¥482,000–643,000 | マフラー交換 |

出典は以下の各セクションに記載。

### Inferences
- 実際に音量が上がって安いのは、(a) 純正フラップを開いたままにする（¥0–約¥30,000）、(b) BMS インテークマフラーデリート、(c) 書き換えツールまたは国内ショップでのバブリング追加（約¥46,000〜¥209,000超。2022年以降の LCI はアンロック費用が加わる可能性あり）。
- サウンドブースター（Kufatec/Thor）は高額（¥67,000〜¥280,000）。実際の排気音ではなく合成音で、G20 への適合も確認できていない。

### Gaps
- 円建ての国内販売価格は、mbFAST、digi-tec、楽天、Yahoo!ショッピングでしか見つからなかった。Akrapovič Sound Kit、BimmerCode、MHD などの国内価格は未確認。
- 2026年12月時点の GBP/JPY、AUD/JPY、CAD/JPY は見つからなかった。

---

## Q1. 排気フラップ（可変バルブ）の純正挙動とコーディング（BimmerCode / BimmerLink / E-Sys / Bimmerutility / Carly）、アプリとアダプターの価格

### Takeaway
M340i のフラップはリアマフラー内部にあるステッピングモーター駆動の電動フラップ。ドライブモードに応じて開閉し、LCI では Sport/Sport+ でのみ開くという報告がある。BimmerCode で iDrive の「エンジンサウンド」メニューを有効にして「Sporty」を選ぶと、Comfort でも Sport と同じ制御になるという報告が多い。ただし「常時開」にはならない（P/N では開、D では閉）という BimmerCode サポートの回答もあり、LCI では効かないという報告も複数ある。BimmerLink の「Exhaust Flap Remote Control」は、純正フラップ装着車ならアプリから開閉できる。

### Cited Findings
- 純正アクチュエーターは「リアマフラー内の可変フラップを制御する BMW 純正ステッピングモーター」。BimmerWorld 価格 $132.32、適合 G42/G20/G22/F9x/G05/G07。 — [BimmerWorld Actuator Drive for Exhaust Flap](https://www.bimmerworld.com/Exhaust/Actuator-Drive-for-Exhaust-Flap-G42-G20-G22-F90-F91-F92-F93-G05-G07.html)
- 純正部品番号 18308686640（G20 330e、M340i などに記載）。 — [search result summary citing Turner/ECS OEM listings](https://www.turnermotorsport.com/p-210162-18308632154-GENUINE-BMW-PART)（注: このリンク先の番号は 18308632154 で、18308686640 との対応は未確認）
- LCI オーナーの報告「排気バルブが開くのは Sport と Sport+ のみ」。「LCI では BimmerCode がうまく効かない」「LCI では IconicSounds がバルブ開閉を制御しているようだ」という投稿もある。 — [Bimmerpost: LCI M340i BimmerCode Keep Exhaust Valve Open](https://g20.bimmerpost.com/forums/showthread/1969756/lci-m340i-bimmercode-keep-exhaust-value-open)
- BimmerCode サポートの回答とされる内容: コーディング後はバルブが「P/N で開、D で閉」。別のオーナーは、COMFORT/ADAPTIVE が SPORT/SPORT+ と同じ挙動になると報告。 — [Bimmerpost: LCI M340i BimmerCode thread](https://g20.bimmerpost.com/forums/showthread/1969756/lci-m340i-bimmercode-keep-exhaust-value-open); [Bimmerpost: M340i – controlling the exhaust valve](https://g20.bimmerpost.com/forums/showthread.php?t=1898952)
- 手順（フォーラム）: BimmerCode のエキスパートモードで HU_MGU を開き「sound」で検索、該当する2項目を有効化。iDrive で「Sporty」を選ぶとバルブが常時開になり、ASD は無効にして実際の排気音を聞くよう推奨されている。CEL（エンジン警告灯）は出なかったという報告がある一方、LCI M340i ではバルブが閉じたままだったという報告もある。 — [Bimmerpost: M340i – controlling the exhaust valve](https://g20.bimmerpost.com/forums/showthread/1898952/m340i-controlling-the-exhaust-valve); [page 2](https://g20.bimmerpost.com/forums/showthread.php?t=1898952&page=2)
- BimmerCode の G20 対応項目には **排気フラップの項目はない**。サウンド関連は「Engine sound menu」（HU_MGU 必須）と「Active Sound Design」の有効/無効（RAM 必須）。「Active Sound Design Plus」（Burbles、Downshift sound、Load sound、Startup sound、Upshift sound）は「M3/M4 only」と表示されている。 — [bimmercode.app/cars/g20](https://bimmercode.app/cars/g20)
- BMW のソフトウェアアップデートでコーディングがリセットされ、再コーディングが必要になったという報告。 — [Bimmerpost G20 post (search snippet)](https://g20.bimmerpost.com/forums/showthread.php?p=29949359)
- BimmerLink: 「Exhaust Flap Remote Control」で純正フラップの開閉を選べる（純正フラップ装着車のみ）。3シリーズは2005年以降が対象。公式ページに価格の記載はない。 — [bimmerlink.app](https://bimmerlink.app/)
- フォーラムでは「ボタン1つで常時開にできる」として BimmerCode より BimmerLink を勧める声がある一方、「開けても音の違いはほとんど分からなかった」という声もある。 — [Bimmerpost: Do you use Bimmerlink to open exhaust valve?](https://g20.bimmerpost.com/forums/showthread/2027053/do-you-use-bimmerlink-to-open-exhaust-valve); [Bimmerpost G20 post](https://g20.bimmerpost.com/forums/showthread.php?p=28417367)
- bmwcoding.guide には DME パラメータ（例: EXHAUST_FLAP_SPORT）や、BimmerCode の「open in all modes」という記述があったが、**未確認**。ページは現在 404。 — [bmwcoding.guide exhaust burble（404）](https://bmwcoding.guide/docs/mods/exhaust-burble/)
- **G シリーズ対応アダプター（BimmerCode 公式ページ）:** OBDLink CX（「Made for BimmerCode」）/ MX+ / LX / SX / EX、vLinker BM/BM+/MC/MC+（Bluetooth）、vLinker BM/MC Wi-Fi、UniCarScan UCSI-2100（BT）/ UCSI-3000 ENET Wi-Fi、MHD ENET Wi-Fi、bm3 ENET Wi-Fi、KIES ENET Wi-Fi、BMDiag、Exctool、DITUPA、MHD Universal Wi-Fi、xA Ultra Wi-Fi、ENET ケーブル + Ethernet アダプター。**Veepeak OBDCheck BLE/BLE+、MHD Wi-Fi（旧型）、THOR Wi-Fi、DCAN USB は G シリーズ非対応。** 公式ページに価格の記載はない。 — [bimmercode.app/adapters](https://bimmercode.app/adapters)
- アダプター価格: WiFi ENET（Newegg）$117.28–144.99。G7 ENET ケーブルの eBay 落札例 £12.50（約$16.82）。bm3 ワイヤレス OBD アダプター $99（ECS）。MHD WiFi アダプターは B58/BimmerCode 対応と記載。 — [Newegg WiFi ENET](https://www.newegg.com/p/0X6-0FA5-00ZT1); [ECS MHD wireless adapter](https://www.ecstuning.com/b-mhd-tuning-parts/mhd-wireless-obdii-wifi-flash-adapter/mhdwireless~bum/); [ECS G20 M340i software page（bm3 adapter $99）](https://www.ecstuning.com/BMW-G20-M340i-B58_3.0L/Performance/Engine_-or-_Drivetrain/Software/sms:+13303316811)

### Inferences
- 日本仕様（Veepeak が多い）のオーナーは注意。BimmerCode 公式では Veepeak BLE は G シリーズ非対応なので、OBDLink CX/MX+、vLinker、ENET ケーブルを選ぶ必要がある。
- 前期型（2019–2022）ではコーディング（Engine sound → Sporty）で Comfort でもフラップが開くようになる可能性が高い。LCI（2022年以降）では効かない報告が多く、BimmerLink の都度操作か物理的な方法の方が確実そう。
- 静的なコーディングでは「常時開」は保証されない（D レンジでは閉じるとの報告あり）。

### Gaps
- BimmerLink の価格（日本の App Store 価格を含む）は見つからなかった。
- Carly、E-Sys（ENET）、Bimmerutility で使う具体的なコーディング項目名（DME/HU パラメータ）は、一次情報で確認できなかった。
- 日本の BMW コーディング専門店の「フラップ制御コーディング」の円建て料金は見つからなかった。
- 純正フラップの開/閉で何 dB 変わるかの実測値は見つからなかった。

---

## Q2. ハードウェアでの方法（ヒューズ抜き、LCI のサークリップ外し、コネクター外し、ダミーアクチュエーター、アクチュエーター交換）

### Takeaway
最もよく報告されているのは、暖機後に Sport モードでフラップが開いた状態にしてから、トランク内ヒューズボックスの **F203（7.5A。F205 とする投稿もある）** を抜く方法。フラップは開いたまま固定される。ダッシュに警告は出ないという報告もあるが、DME に「シャドーコード」（警告灯が点かない記録のみの故障コード）が残ると考えるべき。LCI ではリア下側のサークリップを外す方法も報告されている。

### Cited Findings
- 「トランク後部ヒューズボックスの F203（7.5A）を抜いてバルブを常時開にした」。最初に 205 と書いた投稿者が「203 で 7.5A の間違い」と訂正。このヒューズはフラップアクチュエーター専用という投稿もある。 — [Bimmerpost G20 post](https://g20.bimmerpost.com/forums/showthread.php?p=31433079); [Bimmerpost G20 post](https://g20.bimmerpost.com/forums/showthread.php?p=28417367)
- G21 オーナー: 「暖機後、Sport モードでトランク内の fuse 205 を抜けばフラップは完全に無効化されて開いたままになる。BimmerCode も手作業でのコネクター外しも不要」。 — [Bimmerpost G20 post](https://g20.bimmerpost.com/forums/showthread.php?p=29949359)
- 故障コードについては意見が分かれる。「ダッシュには何も出ない」という報告がある一方、「バルブのコネクターを抜いた場合と同じくシャドーコードが残るはず」「前の 540i ではヒューズを抜いたら記録が残った」という報告もある。 — [Bimmerpost G20 post](https://g20.bimmerpost.com/forums/showthread.php?p=31433079)
- LCI: 「リア運転席側の排気管の下に大きなサークリップがある。Sport/Sport+ でバルブを開いてからサークリップを外せば、コーディングなしで常時開。元に戻すのも簡単」。 — [Bimmerpost G20 post (search snippet)](https://g20.bimmerpost.com/forums/showthread.php?p=31354762)（注: 英国の右ハンドル車なら「運転席側」は右側、米国なら左側。別の投稿では「左側のフラップを抜いた」とある）
- 「LCI M340i でバルブを外して 100% 常時開にした」。スプリング式コネクターを外して開放する方法の報告もある。 — [Bimmerpost: LCI M340i BimmerCode thread](https://g20.bimmerpost.com/forums/showthread/1969756/lci-m340i-bimmercode-keep-exhaust-value-open)
- 「Sport モードにしてから左側のフラップのコネクターを抜くと、開いたままになってバブル音が少し増える」（G20 オーナー）。 — [Bimmerpost G20 post (search snippet)](https://g20.bimmerpost.com/forums/showthread.php?p=26056490)
- ダミーアクチュエーター: 「フラップのケーブルにつなぐダミーアクチュエーターが届いた。中にコンデンサーが入っているので、たぶんエラーコード対策」（投稿者の推測で、検証されていない）。 — [Bimmerpost G20 post (search snippet)](https://g20.bimmerpost.com/forums/showthread.php?p=29761450)
- Supra（同じ B58）の報告: 外しても目に見える症状はなく、BMW 対応スキャナーでしか読めない「見えないエラー」が DME に残るだけ。ただし Sport モードの切り替えに影響が出る可能性あり。アクチュエーターのコネクターは4ピンで、市販のデリートプラグ（例: Grimmspeed）は3ピンなので合わない。 — [SupraMKV: aftermarket exhaust that deletes valves](https://www.supramkv.com/threads/aftermarket-exhaust-that-deletes-valves.14381/latest); [SupraMKV post](https://www.supramkv.com/goto/post?id=348450)
- フラップのコネクターは水がかかると「ひどく腐食する」。コネクターを外したまま放置するのはリスク。 — [Bimmerpost G20 post](https://g20.bimmerpost.com/forums/showthread.php?p=28417367)
- 「フラップを常時開にすると GPF が壊れる」という懸念がフォーラムで出たが、結論は出ていない。 — [Bimmerpost: LCI M340i BimmerCode thread](https://g20.bimmerpost.com/forums/showthread/1969756/lci-m340i-bimmercode-keep-exhaust-value-open)
- 交換用純正アクチュエーター $132.32。 — [BimmerWorld](https://www.bimmerworld.com/Exhaust/Actuator-Drive-for-Exhaust-Flap-G42-G20-G22-F90-F91-F92-F93-G05-G07.html)

### Inferences
- フラップはリアマフラー内部（GPF より下流）にあるので、開きっぱなしにしても GPF への影響は小さいと考えられる。ただしこれは推論で、出典による裏付けはない。
- ヒューズを抜くとフラップは電源が切れた位置で止まるので、「開いた状態で」抜くのが必須。電源が切れるので、DME/ボディ側にフラップ回路の DTC が残る可能性は高い。
- 日本の OBD 検査（Q8 参照）の対象車なら、残った DTC が「特定DTC」に該当すると車検に不合格になるリスクがある。該当するかどうかは不明。

### Gaps
- G20/G21 の日本仕様（右ハンドル）でのヒューズ番号とヒューズ配置図を、公式資料で確認できなかった。
- フラップ回路の具体的な DTC 番号（ISTA での表示）は見つからなかった。
- G20 用ダミーアクチュエーターやバルブシミュレーターの製品名と価格は見つからなかった。

---

## Q3. 社外バルブコントローラー（Akrapovič Sound Kit、Valvetronic Designs、iPE、Armytrix、Fi、汎用中華リモコン）

### Takeaway
G20 用として売られている専用コントローラーは、**ほぼすべて各社のバルブ付きマフラーに付属または専用**で、純正マフラーの純正電動フラップを単体で操作する製品は確認できなかった。Akrapovič Sound Kit（P-HF1351）も、受信ユニット付きの Akrapovič Evolution 排気システムが前提。

### Cited Findings
- Akrapovič Sound Kit P-HF1351 の価格: Modded Euros $536.76、Vivid Racing $579.70、BMP Tuning $610.15、Leebmann24 €466.93、カナダ CAD 842.04、オーストラリア（Revzone）AUD 1,059。$667.81 という表示も検索結果に出たが、販売店は特定できなかった。 — [Modded Euros](https://www.moddedeuros.com/products/akrapovic-sound-kit-20-g2x-m340i-m440i); [Vivid Racing](https://www.vividracing.com/akrapovic-sound-kit-bmw-m340i-g20-g21-20202024-p-153681137.html); [BMP Tuning](https://www.bmptuning.com/products/akrapovic-sound-kit-bmw-g20-g22-m340i-m440i); [Leebmann24](https://www.leebmann24.com/gr/en/product/akrapovic-sound-kit-10006762); [Foreign Automotive (CA)](https://foreignautomotive.ca/collections/vendors/products/akrapovic-2020-bmw-m340i-g20-2021-bmw-m440i-g22-sound-kit); [Revzone (AU)](https://shop.revzone.com.au/products/akrapovic-sound-kit-bmw-m340i-g20-g21)
- 適合は販売店によって異なる: G20/G21 2020–2025（OPF/GPF 付きを含む）、2020–2024、2021–2023（「GPF の有無を問わず全車」）など。 — [Vivid Racing](https://www.vividracing.com/akrapovic-sound-kit-bmw-m340i-g20-g21-20202024-p-153681137.html); [WRS Auto](https://www.wrsauto.it/en/sound-kit/69780-akrapovic-sound-kit-bmw-m340i-g20-2021-2023.html)
- **Akrapovič の排気システムが必要**: 「対応する Akrapovič システムと連携する」「Akrapovič 排気システムと組み合わせて装着するオプション」「受信ユニット付きの Akrapovič Evolution 排気システムで動作する」と説明されている。純正排気で動くという記載は見当たらなかった。 — [Vivid Racing](https://www.vividracing.com/akrapovic-sound-kit-bmw-m340i-g20-g21-20202024-p-153681137.html); [MODE Auto Concepts](https://modeautoconcepts.com/ar/products/akrapovic-bmw-g20-g21-g22-sound-kit-m340i-m440i); [City Performance Centre](https://cityperformancecentre.com/products/akrapovic-sound-kit-bmw-m340i-m440i-g20-g22)
- 「オプションの Akrapovič Sound Kit を使うと ECE 型式認証が無効になる」と複数の販売店が明記。 — [USP Motorsports](https://www.uspmotorsports.com/product/akrapovic-sound-kit-for-g20-bmw-m340i-g22-bmw-m440i-75552483); [Revzone](https://shop.revzone.com.au/products/akrapovic-sound-kit-bmw-m340i-g20-g21)
- Valvetronic Designs: G20 M340i/M440i（2020–2025）用バルブ付きキャットバックにバルブコントローラーキットが付属。バルブは負圧駆動（バキューム式）。価格は T304 ステンレスで $2,999、チタンで $3,999。Turner は「バルブを閉じると25dB以上静かになる」としている（メーカー/販売店の主張）。 — [Vivid Racing VD T304](https://www.vividracing.com/valvetronic-designs-bmw-g20-m340i-m440i-30l-t304-stainless-catback-exhaust-system-p-157077713.html); [Vivid Racing VD Titanium](https://www.vividracing.com/valvetronic-designs-bmw-g20-m340i-catback-exhaust-30l-grade-titanium-burnt-tips-p-157077758.html)
- Valvetronic Designs の単体「Electronic Exhaust Valve Control Kit」は「BMW の純正または社外の排気バルブを制御できる」と説明されているが、適合表は旧 F シャシーで、G20 への適合は確認できなかった。 — [Turner: VD Electronic Exhaust Valve Control Kit](https://www.turnermotorsport.com/p-53114628-electronic-exhaust-valve-control-kit-1-valve-actuator-1-valve-to-controller-wire/)
- 汎用の電動可変バルブ: 3Tech Racing（Yahoo!ショッピング）は差込口 51mm で ¥84,800（送料無料、電動スイッチとリモコン式）。63mm の汎用 E-cutout キットは eBay で $884.39（販売終了）。どちらも排気管に割り込ませて取り付ける方式。 — [Yahoo!ショッピング 3Tech-008](https://store.shopping.yahoo.co.jp/tk141/3tech-008.html); [eBay](https://ebay.com/itm/256733880652)

### Inferences
- 「マフラーは交換しない」という前提だと、社外コントローラーで現実的に使えるものはない。純正フラップの制御はコーディング、BimmerLink、ECU（MHD/bm3/MGF のフラップオプション、Q4 参照）、物理的な方法のいずれかになる。
- 汎用の電動カットアウトを付けるには排気管の切断・溶接が必要。実質的な排気系の改造で、日本では騒音規制・車検で問題になる可能性が高い（Q8 参照）。

### Gaps
- iPE、Armytrix、Fi Exhaust の G20 用コントローラーの単体価格と、純正電動アクチュエーターで使えるかどうかは見つからなかった（各社とも自社のバルブ付き排気とセットで販売されているようだが未確認）。
- 純正の電動ステッピングモーター（4ピン）をリモコンで直接操作できる中華製汎用キットは見つからなかった。

---

## Q4. ECU チューンによるバブリング（ポップ＆バング）: MHD / bootmod3 / MG Flasher / JB4 / xHP / 国内ショップ / LCI のロック

### Takeaway
MHD、bootmod3、MG Flasher はいずれもバブル音の長さ・強さの調整と「Sport でフラップ常時開」のオプションを持ち、ECU 書き換えで音量を上げる主な手段になっている。2020年6月以降の DME（実質的に LCI を含む多くの車両）はロックされており、FEMTO/MODE などでのベンチアンロック（AUD 1,500 / US$1,800 程度。国内では +¥33,000 の例）が必要になる場合がある。国内では mbFAST が G20 M40i（B58）の「バブリングのみ」を ¥154,000（税込、2021年式まで。2022年以降は見積もり）で提供している。JB4 はバブル音を直接制御できないという見方が多い。

### Cited Findings
**MHD**
- Super License（Flasher + Monitor + マップパック3種）: Manji $595、Reach.dog $555 / $570、ORT $542.95（在庫切れ）。MHD のライセンスは「返品不可」。 — [Manji](https://manjiusa.com/products/mhd-super-license-for-b58); [Reach.dog/Mashimarho](https://reach.dog/shop/mashimarho/products/mhd-tuning-super-license-for-f-g-series-b58); [Reach.dog/Speed Logic](https://reach.dog/shop/speed-logic/products/mhd-super-license-for-b58); [ORT Motorsport](https://ortmotorsport.com/products/mhd-tuning-super-license-for-bmw-g-series-b58)
- 単品購入の場合: Flasher $249（必須）+ マップパック $99（2種あり、必須は1種）+ Monitor $99（任意）、合計 $546（2020年3月公開、2024年9月更新の記事）。 — [bmwtuning.co B58 MHD guide](https://bmwtuning.co/bmw-b58-mhd-tuning-guide-info-hp-gains/)
- MHD Flash Options: バブル音の長さを「Efficient モード」と「Sport/Sport+（DSC オフ）」で別々に設定でき、0 にすればオフ。マルチマップではスロットごとに長さと強さを設定可能。ほかに「Exhaust Flap Open In Sport」（Sport でフラップ常時開）と「Startup Roar」（始動時の空ぶかし音）がある。 — [MHD Flash Options wiki](https://mhd-tuning.atlassian.net/wiki/spaces/MFS2/pages/10813500)

**bootmod3**
- B58 ライセンス: ML Performance £359.99（税込、ENET ケーブル無料と記載のある掲載も）。OTS マップバンドル £68.99（ライセンスが必要）。Pumaspeed £493（G20 M340i 2019年以降を明記）。米国 $595（Trucrane、在庫切れ）、$694（Graveyard、在庫切れ）。ライセンスには有料 OTS マップ1つ分が含まれる。 — [ML Performance license](https://www.mlperformance.co.uk/products/bootmod3-bmw-f20-f30-f32-g01-g02-g30-b58-m140i-m240i-340i-440i-540i-640i-740i-x3-m40i); [ML Performance OTS bundle](https://www.mlperformance.co.uk/products/bootmod3-bmw-b58-f20-f30-g01-g30-ots-maps-bundle-inc-m140i-340i-540i-x3-m40i); [Pumaspeed](https://pumaspeed.co.uk/product-Pro-Tuning-Freaks-BOOTMOD3-BMW-Tuning-License-BM3-for-B58-A90-Supra_19792.jsp&pic=2); [Trucrane](https://trucranemotorsports.com/products/bootmod3-b58-bmw-fxx-gxx-140i-240i-340i-440i-540i-640i-740i-840i-z4m40i-m140i-m340i-x3-m40i-x7-tune); [Graveyard Performance](https://graveyardperformance.com/products/bm3-bootmod3-licensing-b58-cars-bmw-f-g-chassis-a90-supra)
- 機能: どのマップ（OTS/カスタム）でもバブル音の調整が可能、GTS 風の始動時の空ぶかし音、Sport モード時のフラップ調整。 — [bootmod3 wiki](https://bootmod3.atlassian.net/wiki/x/AoC_mQ); [Kies Motorsports bm3](https://kiesmotorsports.com/products/bootmod3-b58-bmw-fxx-gxx-140i-240i-340i-440i-540i-740i-m240i-m140i-x3-40i-m40i)
- bootmod3 公式（bootmod3.net）の定価は見つからなかった。

**MG Flasher**
- 公式: Flashing License $299（OTS の書き込みに必須。VIN 固定、MG1 ECU）。BimmerNetwork $299（定価 $315.99）、IPOS Motorsport $285。ライセンスで Custom Flash のオプションがすべて追加料金なしで使える。ベンチアンロックが必要な場合は別料金（第三者の費用）。対象は「Gen1/2 の B48、B58、S58」。 — [mgflasher.com](https://mgflasher.com); [BimmerNetwork](https://www.bimmernetwork.com/products/flasher-license-b58-f-and-g-series); [IPOS via x-ph](https://x-ph.com/iposmotosport-mg-flasher-flasher-license)
- Custom Options: バブル音の RPM 範囲と速度範囲のスライダー、強さのスライダー、Sport と Sport+ で別々に設定できる長さ、「Extra Aggressive Burbles」、ドライブモードに関係なくフラップを常時開にするオプション、「Burble OFF Mode」（Sport+ で MSA ボタンを 2.5 秒以内に2回押す）。走行中の切り替え（ドライブモードスイッチ + MSA ボタンで4段階）は OTS 対応だが、Gen2 は「開発中」との記載。 — [MG Flasher Custom Options](https://mgflasher.atlassian.net/wiki/spaces/MGFLASHER/pages/616235052); [MG Flasher Custom Options – Burbles](https://mgflasher.atlassian.net/wiki/spaces/MGFLASHER/pages/1147371528/Custom+Options+-+Burbles); [SpoolStreet](https://spoolstreet.com/threads/burble-on-the-fly-via-mg-flasher-for-b48-b58.5268)

**JB4 / xHP**
- JB4 Gen3（2025年以降の G20/G21 M340i）: Burger Tuning でセール $699（定価 $778）。 — [Burger Tuning JB4 Gen3](https://burgertuning.com/products/bmw-b58-gen3-jb4-tuner)
- Supra（B58）オーナーの間では「JB4 はフラップ以外ではバブル音に影響しない」「JB4 はタイミングなどバブル音に関わる部分を直接調整できない」という意見が多い。JB4 を付けたら Sport ボタンでフラップを制御できなくなったという報告もある（対処法は JB4 側でフラップモードを設定してから再始動）。 — [SupraMKV: I hear no burbles on JB4](https://www.supramkv.com/threads/i-hear-no-burbles-on-jb4.18870/latest)
- JB4 + MHD を併用する場合（MHD Flasher のバックエンドとして使う）は、JB4 を買えばフラッシュマップは無料。 — [bmwtuning.co](https://bmwtuning.co/bmw-b58-mhd-tuning-guide-info-hp-gains/)
- 純正のバブル音は年式で違うという報告: 「MY2020 はシフトダウンで大きなポップ音が出たが、2021年式はほとんど出ない」（G20 オーナー）。 — [Bimmerpost G20 (search snippet)](https://g20.bimmerpost.com/forums/showthread.php?p=26488494)

**2020年6月以降の DME ロックとアンロック費用**
- 「2020年6月以降の DME は FEMTO に送るしかない」「Autotuner でのアンロックも可」。MHD/BM3 のアプリが、必要なアンロックの種類を教えてくれる。 — [Bimmerpost G20 post](https://g20.bimmerpost.com/forums/showthread.php?p=31373528); [Bimmerpost G20 post](https://g20.bimmerpost.com/forums/showthread.php?p=30372656)
- MHD Unlocker は「2020年6月より前」の DME 用。 — [Turner: MHD DME Unlocker (Pre-06/20)](https://www.turnermotorsport.com/p-54852023-mhd-unlocker-pre-0620-b48-b58-s58-s63/)
- FEMTO ベンチアンロック（2020年6月以降の Bosch MDG1）AUD 1,499.99。MODE/AutoTuner アンロック AUD 1,499.99（bm3 ライセンスは含まない）。Kies USA の DME アンロック（B46/B48/B58）$1,800。ディーラーで DME が再ロックされた場合は、アンロックを買い直す必要がある。 — [MODE FEMTO unlock](https://modeautoconcepts.com/collections/x4m/products/femto-bmw-dme-bench-unlock-service-for-s55-s58-b46-b48-b58-f-g-series); [MODE bench unlock](https://modeautoconcepts.com/products/mode-pro-tuning-bmw-dme-bench-unlock-service-for-bosch-locked-06-2020-current-s58-s63tu-b46-b48-b58-n63tu-f-g-series); [Kies USA DME](https://www.kiesmotorsports.com/products/wholesale-kies-usa-dme)
- Cedar Performance（M340i $500）は「ECU はロックされており、現時点では FEMTO に直接送らないとアンロックできない」と明記。CarBahn の Stage1/2 も DME のベンチアンロックが必要。 — [Cedar Performance M340i](https://cedar-performance.com/tunes/bmw/m340i); [CarBahn Stage 1](https://carbahn.com/products/stage-1-software-bmw-m240i-m340i-m440i-z4-m40i)

**国内ショップ（円、税込）**
- **mbFAST Tuning**（全国18店舗、「2026年最新」と表記）: 3シリーズ(G20) M40i/B58 は「バブリングのみ」¥154,000、ECU チューン（バブリング無料）¥198,000、脱着工賃など +¥11,000、Stage1 は +46ps。G2x M40i も同額。Stage1/ECU チューンでは「Pops&Bangs」オプションを無料で選べる。BMW のバブリング施工は200台以上。表は「2021年式まで」で、2022年式以降は個別見積もり。新しい ECU でベンチアンロックが必要な場合は +¥33,000 の行がある。M340i/G21 という表記の行はない。 — [mbFAST Tuning BMW 料金表](https://mbfasttuning.com/price/germany/bmw/)
- **digi-tec**: M340i G20/G21（B58B30）は ¥253,000（税込）の2行（374ps+30ps / 384ps+20ps）。バブリングのオプション記載なし。高年式車も対応（一部 MHEV 車を除く）。 — [digi-tec BMW](https://digi-tec.jp/products/bmw)
- 楽天市場: TDI Tuning のサブコン（チューニングボックス）、M340i 5U30 B58 対応で ¥88,000（税込かどうかは不明）。サブコンなのでバブル音機能はないと考えられる。 — [楽天市場 TDI Tuning 検索結果](https://search.rakuten.co.jp/search/mall/g20/563707/tg1010999-tg1036891/)

**海外の参考価格（バブル音とは限らない）**
- MANHART €1,540（400ps/580Nm）、PSR 外付け ECU €1,012.76 / $1,096、Fabspeed XperTune $1,425.95（ECU 送付）、Stage 4 Tuning $1,599、Dinan のソフトウェアは $275.95 から保証付きパッケージ $2,099.95 まで。 — [MANHART](https://manhart-performance.de/en/tuning-parts/product/ecu-software-mapping-for-bmw-g20-m340i/); [PSR Parts](https://www.psr-parts.com/en-us/products/psr-parts-external-ecu-remap-tuning-bmw-g20-g21-m340i); [Fabspeed](https://www.fabspeed.com/fabspeed-bmw-g20-m340i-xpertune-performance-software-2019/); [Stage 4 Tuning](https://stage4tuning.com/products/bmw-m340i-2020); [Dinan](https://www.dinancars.com/platform/bmw/m340i/products/software-tuning/)

### Inferences
- 日本仕様の M340i は大半が 2020年6月以降の生産なので、前期型の後半と LCI は「ロック DME」の可能性が高い。DIY（MGF/MHD/bm3）の総額は、ライセンス（約¥48,000〜¥111,000）+ アンロック（約¥33,000〜¥290,000）+ アダプターになる。国内ショップ（mbFAST の ¥165,000〜¥242,000）と大差ないか、むしろ高くなることもある。
- バブル音は排気フラップが開いている方がよく聞こえるので、ECU チューンの「Sport でフラップ開」オプションと組み合わせるのが音量面では効果的。
- 日本の BMW 正規ディーラーでの保証: 書き換えが分かればエンジン・駆動系の保証が拒否される可能性が高い（一般論で、BMW Japan の明文規定は見つからなかった）。ディーラーでのソフトウェア更新で DME が再ロックされ、チューンが上書きされるリスクもある（Kies/MODE の再ロック注意書きより）。

### Gaps
- BMW Japan の保証規定でソフトウェア改変がどう扱われるかは、公式文書を見つけられなかった。
- xHP（変速機 TCU の書き換え）に排気音への効果があるかどうかの情報は見つからなかった。
- 日本の他の BMW 専門店（例: スタディ、各地のコーディング店）の M340i バブリング料金は見つからなかった。
- 「純正 ECU のバブル音が MY2021 以降で弱くなった」件は、単一のフォーラム報告のみ。

---

## Q5. Active Sound Design（ASD、車内スピーカーによる合成音）

### Takeaway
ASD は車内オーディオ（RAM: Receiver Audio Module）から合成エンジン音を流す仕組みで、**車外の音量は変わらない**。BimmerCode でできるのは有効/無効の切り替えと iDrive の「Engine sound」メニュー表示まで。M3/M4 用の「ASD Plus」（バブル音、シフトダウン音など）は G20 では「M3/M4 only」とされ、ASD の音量を上げる方法は確認できなかった。

### Cited Findings
- BimmerCode G20: 「Active Sound Design」の有効/無効（RAM 必須、工場装着車のみ）。コーディングが効かない場合は RAM の FSC「01B4 - Active Sound Design」を無効化する。「Engine sound menu」は HU_MGU 必須。「Active Sound Design Plus」（Burbles、Downshift、Load、Startup、Upshift の各音）は「for M3/M4 only」。 — [bimmercode.app/cars/g20](https://bimmercode.app/cars/g20)
- 「BimmerCode で ASD を恒久的に無効にできるが、純正排気だと車内がとても静かになる」。 — [Bimmerpost G20 post](https://g20.bimmerpost.com/forums/showthread.php?p=29807925)
- G20 オーナーの「車内の合成エンジン音の音量を上げる方法はあるか」という質問に、回答はなかった。 — [Bimmerpost G20 post](https://g20.bimmerpost.com/forums/showthread.php?p=26049731)
- BMW の技術資料: 「ASD の機能を保証できるのは BMW 純正の交換部品だけ」。 — [BMW ST1204 Active Sound Design](https://bmwtechinfo.bmwgroup.com/tech_training_manual/ST1204%20Active%20Sound%20Design.pdf)
- フォーラムの手順では、フラップのコーディング時に ASD をオフにして「本物の排気音」を聞くよう推奨。 — [Bimmerpost: controlling the exhaust valve](https://g20.bimmerpost.com/forums/showthread/1898952/m340i-controlling-the-exhaust-valve)

### Inferences
- 車外の音量を上げたいなら ASD は関係ない。車内の体感を上げたい場合は、ASD を残してフラップを開けるのが現実的と思われる。

### Gaps
- G20 で ASD の音量を上げるコーディング項目（RAM のパラメータ）や、M3/M4 用 ASD Plus を移植できた例は確認できなかった。

---

## Q6. 吸気音（BMS インテークマフラーデリート、BOV、エアインテーク）

### Takeaway
最安で効果が分かりやすいのは BMS Intake Muffler Delete（$39〜79.99）で、純正の吸気レゾネーターを外してターボの吸気音を大きくする。BOV の音は、Gen2（2019〜2024年頃）なら BMS Elite のチャージパイプ + BOV キット（$629）、Gen3（2025年以降）なら BMS の BOV アダプター（約$99）で出せる。インテークでは Eventuri、ARMA Speed、aFe、Dinan PEX のような開放型・二次吸気口付きが「うるさい」系で、Dinan のカーボン（密閉型）は静か。dB の実測値は見つからなかった。

### Cited Findings
- BMS Intake Muffler Delete: 純正の吸気レゾネーター（インテークマフラー）を外して「よりシャープな吸気音とターボ音」にする。ビレットアルミ製で、T20 トルクスネジ2本を外してひねって付けるだけ。BMS の G20 用オイルキャッチ缶のスペースも確保できる。価格は $39（Burger Tuning/UroTuning のセール）〜$79.99。適合は Gen2 B58 のみとする販売店と、Gen2/Gen3 対応とする Burger 公式とで食い違いあり。 — [Burger Tuning](https://www.burgertuning.com/products/intake-muffler-delete-for-2019-bmw-m340i-and-m340ix); [UroTuning open box](https://www.urotuning.com/products/bms-b58-intake-muffler-delete-open-box); [USP Motorsports](https://www.uspmotorsports.com/product/bms-intake-muffler-delete-for-g2x-bmw-b58-gen2-75767929)
- BMS Elite チャージパイプ + BOV キット（B58TU）: 2019–2024 の G20/G21 M340i 対応、AT/MT 両対応、純正チューン・JB4・フラッシュチューン対応。価格 $629（販売店掲載）。 — [Burger Tuning BMS Elite](https://burgertuning.com/products/bms-elite-bmw-b58tu-charge-pipe-blow-off-valve-bov-kit); [Vivid Racing](https://www.vividracing.com/burger-motorsports-charge-pipe-blowoff-valve-bov-kit-bms-bmwsupra-b58tu-gen2-p-156734777.html)
- BMS BOV アダプター（Gen3 B58TU2、約$99）: 純正ダイバーターバルブに取り付けて、ブースト中にアクセルを戻したときの「ブローオフ音」を強調する。適合は 2025年以降の G20/G21 Gen3 M340i。Gen2 用とは互換性がない。 — [Burger Tuning BOV Adapter Gen3](https://burgertuning.com/products/bms-blow-off-valve-bov-adapter-for-bmw-gen3-b58tu2)
- Turbosmart Kompact EM Plumb Back（VR58、Gen3）は「大気開放のブローオフ音なし」で、むしろ静かな方向の製品。 — [Turner: Turbosmart VR58](https://www.turnermotorsport.com/p-60324121-turbosmart-kompact-em-plumb-back-vr58-bmw-b58-gen-3/)
- Eventuri カーボン: 約$1,495（Turner）。吸気音の大きさを売りにしている（ModBargains）。2018年11月以降の生産車用、返品不可。 — [Turner Eventuri](https://www.turnermotorsport.com/p-2929025-eventuri-bmw-g20-m340i-carbon-intake); [ModBargains Eventuri](https://modbargains.com/eventuri-black-carbon-intake-system-for-2019-bmw-g20-m340i-eve-g20b58-v2-int); [BimmerWorld Eventuri](https://www.bimmerworld.com/Intake-Fuel/Intake-Systems/Eventuri-BMW-G20-B58-Carbon-Fiber-Intake-System-V2-IAT.html)
- Dinan カーボン CAI（D760-0058）: Turner $584.99、ECS $633.99。密閉型で、Eventuri/aFe より「吸気音がかなり控えめ」。Dinan PEX（D760-0069）$539.99 は二次吸気口付きで、ターボのスプール音とブローオフ音がよく聞こえる。 — [Turner Dinan CAI](https://www.turnermotorsport.com/p-640625-carbon-fiber-cold-air-intake/); [Turner G20 intakes](https://www.turnermotorsport.com/BMW-G20/c-297-bmw-performance-air-intake-kits)
- aFe Momentum GT: 「アグレッシブなターボスプール音」、+9〜13HP（メーカーの主張）。価格は確認できなかった。MST $518.99。CTS は純正エアボックスを置き換える 6インチのフィルター付き。 — [ECS G20 M340i intake systems](https://www.ecstuning.com/BMW-G20-M340i-B58_3.0L/Performance/Engine_-or-_Drivetrain/Intake_Systems/)
- ARMA Speed: アルミベース + カーボン蓋 $520（Vivid）、フルカーボン $1,208（Island Racewerks/Trucrane）、Manji では $715〜1,208、オーストラリア AUD 2,419.95。「純正では聞こえなかったターボ音」「スプール、ベント、フラッターが聞こえる」（販売店の宣伝文句）。 — [Vivid ARMA](https://www.vividracing.com/armaspeed-aluminium-base-cold-air-intake-with-carbon-fiber-lid-bmw-g20-340i-2019-p-156052166.html); [Island Racewerks](https://islandracewerks.com/products/armaspeed-carbon-fiber-intake-g20-m340i-b58); [Manji ARMA](https://manjiusa.com/products/arma-speed-bmw-g20-m340i-b58-carbon-fiber-cold-air-intake); [Royal Body Kits](https://www.royalbodykits.com/products/armaspeed-air-intake-bmw-340i-g20-b58)
- G シリーズの M340i/M440i は「工場出荷状態ではとても静かなことで知られる」（Active Autowerke の製品説明）。 — [Turner: Active Autowerke M340i valved rear exhaust](https://www.turnermotorsport.com/p-51110155-m340i-valved-rear-exhaust-w-black-tips/)

### Inferences
- 吸気音は主に車内とボンネット周りで聞こえる音で、外への排気音量にはほとんど影響しない。それでも「音が大きくなった」体感はコストのわりに大きく、BMS デリートの費用対効果が最も高い。
- 日本仕様の年式によって Gen2/Gen3 が違うので、BOV 系は VIN と生産月で確認が必要（2025年以降は Gen3 の可能性）。

### Gaps
- Turner、BMS ビレットインテーク、Mishimoto の G20 用インテーク価格、国産メーカー（日本ブランド）の G20 M340i 用インテークは見つからなかった。
- 吸気系部品の dB 実測値は見つからなかった。
- B58 Gen2 純正のダイバーターバルブの有無と構造は、一次資料で確認できなかった。

---

## Q7. 排気サウンドブースター / 車外スピーカー（Kufatec、Maxhaust、Thor、中華製電子マフラー）

### Takeaway
G20 専用キットとしての価格・適合は確認できず、汎用品か F シリーズ用の掲載しかなかった。Kufatec のモジュール単体が約€386〜391、フルキットが約€1,134、Thor の1基タイプが約$1,050〜1,400（地域によっては €1,384 / AUD 2,295）。いずれもエンジン CAN バスが必要で、車体下に取り付けスペースが必要。

### Cited Findings
- Kufatec Sound Booster PRO CANBUS フルキット（車外取り付け）: eBay.de で €1,134.49（税込）。「ほぼ全モデル対応」とうたう。 — [eBay.de Kufatec Komplettset](https://www.ebay.de/p/621102515)
- bmw-syndikat.de: 「Für BMW F-Serie」の Sound Booster Pro が 390.64 EUR / 386.10 EUR。G20 のページにも Kufatec Soundbooster は載っているが価格の記載はない。 — [bmw-syndikat.de active sound](https://www.bmw-syndikat.de/bmw-teile_active-sound_357_627.html)
- Cars-Equipment の BMW 3シリーズ F 系向け: 「現在は F31 で検証済み」、購入前に取付説明書をダウンロードして車体下のスペースを確認するよう案内。エンジン CAN バスが必要。 — [Cars-Equipment BMW 3 F-series](https://www.cars-equipment.com/en/shop/bmw-3/41010-bmw-3-series-f-series/)
- Thor（汎用）: eBay $1,400（1基）。英国 Longlife ではツイン + エコーが $1,749.76（VAT 抜き）、1基（Topgear 版）が $1,049.85（VAT 抜き）。チェコ €1,383.80（税込）、オーストラリア AUD 2,295。オランダ 1,348.99（通貨表記なし）で、CAN バスが必要と記載。 — [eBay Thor](https://ebay.com/itm/166886248514); [Longlife Thor twin](https://longlife.co.uk/thor-twin-active-sound-booster-with-echo); [races-shop Thor](https://races-shop.com/thor-electronic-exhaust-systems/317349-universal-thor-electronic-exhaust-system-1-speaker.html); [Eurocarupgrades AU](https://eurocarupgrades.com.au/electronic-exhaust-1-loudspeaker-thor.html); [Extreme Carstyling NL](https://www.extreme-carstyling.nl/en/product/thor-electronic-exhaust-system-1-loudspeaker-or-powerful-v8-sound-for-any-car-2005/p1243654)

### Inferences
- 実際の排気音ではなくスピーカーによる合成音で、G20 で効果があったというオーナー報告は見つからなかった。費用対効果は低い。
- 日本では車外へ音を出す装置の扱いがはっきりしない（Q8 参照）。

### Gaps
- Maxhaust の価格、G20 専用キットの有無は見つからなかった。
- 中華製の「電子マフラー / 排気音スピーカー」（AliExpress/Amazon.co.jp）の G20 向け価格は見つからなかった。
- G20 にサウンドブースターを付けたオーナーの報告や dB の実測値は見つからなかった。

---

## Q8. 日本の法規（保安基準・車検）: フラップ常時開、ヒューズ抜き、ECU 書き換え、サウンドブースター

### Takeaway
日本の近接排気騒音は「車検証記載の新車時の値 + 5dB 以下」（相対値規制）などで判定され、検査時だけ静かにするような操作で通すことは国交省が問題視している。純正マフラーのままフラップを開けるだけなら交換用マフラーの規制には当たらないが、常時開の状態で基準内に収まるかどうかは個別に測るしかない。ECU 書き換えそのものを直接禁じる規定は見当たらないが、排ガスなどが基準を外れれば不正改造になる。輸入車の OBD 検査は2025年10月に始まっており、対象車（車検証の備考欄に「OBD検査対象」と記載）で特定 DTC が残っていると車検に不合格となる。

### Cited Findings
- 相対値規制（2018年11月30日の国交省発表）: 新車時の近接排気騒音が車種ごとの一定値を超える車に交換用マフラーを付ける場合、新車時より悪化しないことを確認する相対値規制。一定値は乗用車（後部エンジン以外）で 91dB。例として、新車時 92dB の車は交換マフラー装着時の規制値が 97dB。 — [国交省 報道発表 jidosha10_hh_000203](https://www.mlit.go.jp/report/press/jidosha10_hh_000203.html)
- 近畿運輸局の資料: 車検証に記載された近接排気騒音値 + 5dB 以下。測定回転数は検査証の備考欄に従う。 — [近畿運輸局 資料](https://wwwtb.mlit.go.jp/kinki/content/000272829.pdf)
- 2010年の改正: 新しい規制は施行日以降に製作された自動車（輸入車を含む）に適用。使用過程車や並行輸入車などの非認証車に付けるマフラーは「加速走行騒音を有効に防止し、その性能を損なうおそれのないもの」（案の段階の資料）。 — [国交省 資料](https://www.mlit.go.jp/common/000017843.pdf)
- 騒音を一時的に下げるレバーなどの操作で検査をすり抜けることが問題視されており、どの操作状態でも基準に適合することを求める方向で検討された（2006年の国交省資料、検索の要約による）。 — [国交省 資料 kisha06](https://www.mlit.go.jp/kisha/kisha06/09/090627_3/02.pdf)
- 平成22年（2010年）4月1日以降に製作された車では、取り外し式インナーサイレンサーは認められない。 — [Motor-Fan](https://motor-fan.jp/article/155912/)
- 不正改造とは、保安基準に適合しなくなる改造や装置の取り付け・取り外し。行った者は6か月以下の懲役または30万円以下の罰金、使用者には整備命令などが出る。 — [国交省 不正改造](https://www.mlit.go.jp/jidosha/jidosha/tenkenseibi/huseikaizou/h1/h1-2/)
- ECU 書き換え: 「車検に特にルールはない」が「排気ガスが規定値より有害な成分を出すようなら違法」（業界系の記事）。 — [Response.jp 2023-06-17](https://response.jp/article/2023/06/17/372219.html)
- **OBD 検査**: 輸入車は令和7年（2025年）10月1日に開始（国産車は2024年10月）。対象は令和4年（2022年）10月1日以降に型式指定を受けた輸入車の新型車で、車検証の備考欄に「OBD検査対象」と記載されたもの。特定 DTC が検出されると不合格。 — [国交省 OBD 検査（整備事業者向け）](https://www.mlit.go.jp/jidosha/jidosha_OBD_company.html); [国交省 資料 001910986](https://www.mlit.go.jp/jidosha/content/001910986.pdf)
- 警音器（ホーン）の基準: 音が連続し、大きさと音色が一定であること。自動で断続・変化する音は不適合。 — [くるまのニュース](https://kuruma-news.jp/post/230579)
- Akrapovič Sound Kit を使うと ECE 型式認証が無効になる（販売店の明記）。 — [USP Motorsports](https://www.uspmotorsports.com/product/akrapovic-sound-kit-for-g20-bmw-m340i-g22-bmw-m440i-75552483)

### Inferences（項目ごとの法的リスク判定。推論を含む）
- **純正フラップの開閉コーディング / BimmerLink**: 純正マフラーのまま、制御ロジックを変えるだけ。新車時にも Sport ではフラップが開く状態があるので、近接排気騒音の測定では新車時の値と大差ない可能性がある。ただし実測データはなく、「グレー〜おおむね適合の可能性」。車検時は純正の設定に戻すのが無難。
- **ヒューズ抜き / コネクター外し / サークリップ外し**: 音量面は上と同じ。ただし DTC が残る。OBD 検査対象車で、その DTC が特定 DTC（排ガス関連など）に該当すれば**車検 NG のリスク**。前期型 M340i（2019年に型式指定）は対象外の可能性が高いが、LCI の型式指定日によっては対象になりうるので、**車検証の備考欄を要確認**。
- **ECU 書き換え（バブリング）**: 書き換えそのものの直接規制は確認できなかった。ただし排ガス基準を外れれば不正改造。アフターファイアや過度なバブル音は、近接排気騒音や警察の取り締まり（道路交通法の騒音運転など）の対象になりうる。グレー〜リスクあり。
- **Akrapovič Sound Kit（Evolution 排気でバルブ常時開）**: ECE 認証が無効になる以上、日本でも交換マフラーの認証（性能等確認）から外れると考えられる。**車検 NG / 不正改造の可能性が高い**。
- **汎用の電動カットアウト（排気管の切断・溶接）**: 加速走行騒音などの認証がない交換マフラー相当とみなされる可能性が高く、**車検 NG**。
- **サウンドブースター（車外スピーカー）**: 日本で明文の可否規定は見つからなかった。警音器の基準（音色が一定）とは別の装置だが、「騒音を著しく発しない」こと（保安基準第30条）の観点で問題視されうる。**グレー（要確認）**。
- **吸気系（BMS デリート、BOV、インテーク）**: 騒音規制の主な対象は排気だが、吸気系の改造が排ガスや保安基準に影響しないかは確認が必要。BOV の大気開放は燃調への影響がありうる。一般にはおおむね車検可とされることが多いが、出典は確認できていない。

### Gaps
- 可変バルブ付き純正マフラーで車検時にどのバルブ状態で測るか、陸運局の運用を示す公式資料は見つからなかった。
- 日本仕様 G20/G21 M340i（前期型・LCI）の型式指定日と、「OBD検査対象」かどうかの記載は確認できなかった。
- フラップ回路の DTC が「特定 DTC」に入るかどうかは確認できなかった。
- 車外スピーカー（サウンドジェネレーター）に関する保安基準の明文規定と、車検での扱いは見つからなかった。
- 吸気系改造の車検での扱いを示す公式資料は見つからなかった。
