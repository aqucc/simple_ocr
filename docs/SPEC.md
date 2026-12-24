<div align="center">

# 技術仕様

`index.html` の内部仕様（エンジン・アルゴリズム・依存）。ユーザー向けの機能説明は [`FEATURES-DETAIL.md`](./FEATURES-DETAIL.md)、操作は [`MANUAL.md`](./MANUAL.md)、経緯は [`CHANGELOG.md`](./CHANGELOG.md)。

</div>

---

単一の `index.html`（Vue 3 ランタイム限定・`h()` render 関数のみ・テンプレート不使用）で完結。OCR は **PaddleOCR + ONNX Runtime Web** に一本化（Tesseract.js は廃止）。画像はサーバーへ送らず、保存は IndexedDB。

セクション: 画面構成 / エンジン構成 / 文字検出 / 前処理 / ノイズ除去 / セキュリティ(CSP) / 依存 / 検証 / 既知の制限（右上の目次アイコンからも辿れます）。

## 画面構成と遷移

メインタブは **撮影** と **カレンダー** の2つ（`view: 'capture' | 'list'`）。**認識機能**（範囲選択→認識→結果）はメインタブを持たない**独立モーダル（ダイアログ）**として全画面に重ねる（`ocrActive` で開閉、`ocrOrigin: 'capture' | 'list'`）。モーダル右上の **✕** はキャンセル。

- **撮影 → 認識モーダル**（`ocrOrigin='capture'`）: 撮影／画像選択／貼り付けで画像を得ると必ずモーダルを開く。キャンセル（やり直す／破棄／✕）で画像を破棄して撮影へ戻り、**保存すると新規レコード**を登録。
- **一覧 → 再認識**（`ocrOrigin='list'`, `ocrTargetRec` に対象を保持）: 記録の「再読み取り」でモーダルを開く。キャンセルで一覧へ戻る。**上書き保存すると対象レコードを更新**（`id` / `createdAt` / `dateKey` / 元画像は保持し `text` のみ差し替え）＝カレンダーに新規エントリを増やさない。保存後はその記録の日ビューへ着地。
- **認識モードの選択**（英数字／日本語／縦書き）は撮影前ではなくモーダル内（切り抜き画面）に置く。読み取り直前に選べ、同じ画像の読み比べが容易。選択は `localStorage`（`label_ocr_lang_mode`）に保持。
- **ボタン配置**: **キャンセルは必ず行の左端**。切り抜き画面は横1列 **キャンセル / 指定範囲読取 / 全体読取**（読取アクションは有色。指定範囲読取＝実線 accent、全体読取＝accent 枠線 `.btn.line`）。結果画面は、撮影の新規は横1列 **キャンセル / 再読取 / 保存する**、一覧からの再認識は2段（上段 **キャンセル / 再読取**、下段 **上書き保存 / 新規保存**）。`saveRecord(asNew)` の `asNew=true` が「新規保存」（元を上書きせず新規レコード追加）。
- **タブとナビ**: メインタブは **撮影** と **カレンダー**（`view: 'capture' | 'list'`。以前の「一覧」を改称。タブ自体がカレンダーへ戻るので画面内の戻るボタンは廃止）。月・日の移動はナビゲーション機能なので主要ボタンではなく小さなリンク調（`.navrow .navbtn`）にする。
- **一覧の表示モード**（`listView: 'calendar' | 'month' | 'day'`）: リスト上部に常設の切替 ［カレンダー／月単位／日単位］（`viewToggle`, `.segctl.full`）で3モードを相互遷移（`setListMode`）。
  - **calendar**: 月グリッド（内部に月移動ナビ）。日セルタップで day（`filterDate` を設定）。
  - **month**: 表示中の月（`calY`/`calM`）の記録を日毎（`monthGroups`）。月移動ナビ「← 前の月／次の月 →」。日付見出し（`.datehdr-link`）タップで `openDayFromKey` → day。
  - **day**: 1日分（`filterDate`）。「← 前の日／日付／次の日 →」で `recordDays`（記録のある日の昇順）を行き来（`gotoAdjacentDay`。移動先の月へ `calY`/`calM` を同期、端で無効化）。日単位へ切替時に有効な選択日が無ければ、表示中の月→全体の順で最新の記録日を選ぶ。
- **記録項目のグループ化**: 操作対象ごとに束ねる。写真カラム（`.photo`＝サムネイル＋その画像の再読取）／本文（`.body`＝テキスト＋「テキストコピー」と「編集」を縦積み。テキストコピーと編集は別種の操作なので横並びの対にしない）／削除は項目自体の操作として右上に ✕（`.del-x`）で独立。
- **テキスト編集はフルスクリーンのモーダル**（`renderEditModal`, `.ocr-modal.editmodal`）: 1件だけが対象なのでテキスト欄を画面いっぱいに広げる（`.ocrscreen` の flex 伸縮を流用）。左が「キャンセル」、右が「保存」。編集は `editingId`（対象レコードid）で制御。

### 省スペースレイアウト（iPhone SE2 no-scroll / no-bounce）

撮影・認識（切り抜き／結果）・カレンダーは SE2 相当（375×553 CSS px）でも**縦スクロール不要**、かつ iOS のラバーバンド（ふよふよ）も出さない。

- **アプリシェル**: `.shell` を `height:100svh; overflow:hidden` の固定高に。`html,body` に `overscroll-behavior:none`。スクロールするのは記録リストを持つ `<main>`（`overflow-y:auto; overscroll-behavior:contain`）と認識モーダルの `.modalbody` のみ。他は固定高で一切スクロールしない。
- **認識モーダル**: `position:fixed; inset:0`。上部バー（タイトル＋✕）＋ `.modalbody`（`flex:1; min-height:0`）。撮影/一覧タブは含めない。
- **切り抜き画像**: オーバーレイの %座標が画像に 1:1 対応する必要があるため、ステージ自体に画像の表示ボックス（px）を与えて実寸化（`cropDisplay`）。表示ボックスは「カード幅」と「ビューポート高の約42%」の小さい方に合わせて縦横比を保って縮小。縦長画像でも収まる。
- **結果画面**: カードを flex 縦積みにし、テキスト欄が余白を吸収（`min-height:64px` から伸縮）。プレビューは `max-height:22svh`。
- **一覧**: カレンダー画面は常に1画面（**スクロールさせない**）。`.cal` を flex 縦積みにし、曜日行は固定・日グリッド（`.calgrid`, `grid-auto-rows:minmax(0,1fr)`）が残り高さを分け合ってセルが縮むため、ビューポート高が多少低くても収まる（`checkSE2` は 553 と 375×470 の両方で `main` no-scroll を検証）。セルは正方形固定（`aspect-ratio`）をやめ、`min-height:34px` でタップ性は確保。**月単位・日単位は上部ナビ（切替トグル＋月/日移動）を固定し、記録リストだけをスクロール**する。`<main>` を flex 縦積み（`display:flex; flex-direction:column`）にし、その中で `.listcol`（`flex:1; min-height:0`）を満たす。`.listhead`（`flex:none`）を固定、`.listbody`（`flex:1; overflow-y:auto; overscroll-behavior:none`）だけがスクロールするため `<main>` 自体はスクロールせず、リスト自身のラバーバンド（ふわふわ）も出さない。`height:100%` ではなく flex で高さを確定させるのは、Safari でも確実に効かせるため。

## エンジン構成

| モード × 経路 | エンジン |
| --- | --- |
| 英数字(型番向け) × 範囲指定 | PaddleOCR PP-OCRv4（認識モデル、rec のみ） |
| 英数字(型番向け) × 全体 | PaddleOCR PP-OCRv4（DBNet 文字検出 → 認識） |
| 日本語+英数字 × 範囲指定 | PaddleOCR PP-OCRv3 japan（認識モデル、rec のみ） |
| 日本語+英数字 × 全体 | PaddleOCR（DBNet 文字検出 → PP-OCRv3 japan 認識） |
| 縦書き × 範囲指定 | Tesseract.js 5.1.1（`jpn_vert`、PSM 5＝縦書き1ブロック） |
| 縦書き × 全体 | Tesseract.js 5.1.1（`jpn_vert`、PSM 3＝自動レイアウト） |
| QR・バーコード | ZXing（`@zxing/library`、純JS。画像全体から1つデコード） |

- **縦書きモード**は PaddleOCR（横書き専用の認識モデル）ではなく Tesseract.js を使う。`jpn_vert`（縦書き専用 LSTM、best_int 約2.0MB gz）を `models/jpn_vert.traineddata.gz` に自己ホストし、`langPath` はページ基準で解決（Pages のサブパス対応）。Tesseract.js 本体・ワーカー・WASM コアは jsdelivr から初回のみ遅延ロード（`<script>`→blob ワーカー→`importScripts`。既存の `script-src cdn.jsdelivr.net` / `worker-src blob:` / `'wasm-unsafe-eval'` / `connect-src 'self'` の範囲内で、CSP 追加なし）。合成した縦書き（IPAゴシック）で PSM を比較し、PSM 5/3 は全列を右→左で正読、PSM 6 は崩壊したため、範囲指定は PSM 5、全体は PSM 3。範囲指定は長辺約800pxまで最大2倍に拡大（3倍では「電」→「雷」の誤読が出たため上限を設定）、全体は長辺2400pxに縮小。自動傾き補正は横書き前提のため縦書きでは行わない（台形補正は有効）。CJK 間の空白は除去。単語フィルタは日本語と同じ扱い。モード離脱時にワーカーを `terminate`、縦書き中は PaddleOCR の認識セッションを解放（メモリ対策）。
- **QR・バーコード読取**は文字認識とは別経路。切り抜き画面の下段ボタンで、画像全体を最長1600pxへ縮小したキャンバスから輝度を作り（`RGBLuminanceSource`→`HybridBinarizer`→`BinaryBitmap`）、`MultiFormatReader`（`TRY_HARDER`・formats 無指定＝QR＋全1D＋Data Matrix/Aztec/PDF417）で1つデコードする。※ZXing の `BrowserMultiFormatReader.decode(canvas)` は `<canvas>` を `naturalWidth` で測って 0 になるため、低レベルの輝度ソースを直接構築して回避している。結果は認識テキストと同じ扱い（保存・編集可。コードでは単語フィルタ非表示）。ZXing は純JS（WASM 不使用）で、初回利用時のみ jsdelivr から `<script>` で遅延ロード（既存の `script-src cdn.jsdelivr.net` で許可済み。新たな CSP ディレクティブ不要）。
- **範囲指定（切り抜き）経路**は「人間の範囲指定＝文字検出」とみなし、検出モデル（DBNet）を省いて認識モデルのみを実行。範囲内が複数行なら水平射影プロファイルで行分割して1行ずつ認識。
- **「全体を読み取る」経路**は、まず DBNet で各テキスト行の枠を求め、各枠を切り出して同じ認識パイプラインへ通し、読み順（上→下、行内は左→右）に連結。検出0件のときは画像全体を1つの切り抜きとして扱うフォールバックあり。
- 認識セッションはモードごとにキャッシュし、モード切替時に非アクティブなモードの認識モデルを解放（iPhone のメモリ対策）。検出モデルは両モードで共有。
- ORT／モデルの読み込み失敗時は明確な日本語エラーを表示（Tesseract フォールバックは廃止済み）。
- ONNX Runtime は**シングルスレッド**設定（GitHub Pages は COOP/COEP を送らず `SharedArrayBuffer` 不可）、SIMD 有効・プロキシワーカー無効。
- 結果画面に使用エンジン名（例: `PaddleOCR (PP-OCRv4)` / `PaddleOCR (PP-OCRv3 · japan)`）を表示。

## 文字検出（DBNet / PP-OCRv4 det、OpenCV なし）

「全体を読み取る」で使う検出:

1. 画像の長辺を960px以下（各辺を32の倍数に丸め）へ縮小。
2. ImageNet の平均/標準偏差（RGB `(0.485,0.456,0.406)`/`(0.229,0.224,0.225)`）で正規化して det モデルへ入力。
3. 出力の確率マップを**しきい値0.3**で二値化。
4. 二値マスクをフラッドフィル（4連結）で連結成分に分解し、平均確率 ≥ 0.5・面積 ≥ 9 の成分だけ残す。
5. 各成分の軸並行バウンディングボックスを取り、`距離 = 面積 × 1.6 ÷ 周長` で外側へ拡張（unclip）してから元画像座標へ戻す。

ラベルはほぼ水平（微小な傾きは上流の自動傾き補正が処理）なので軸並行の枠で十分。

## 前処理（canvas）

PaddleOCR はカラー入力（PP-OCR 系は非二値化入力が前提）なので、認識モデルには切り抜き（傾き補正・台形補正済み）をそのまま渡す。

- 認識前の正規化: `(x/255 − 0.5)/0.5`・BGR チャンネル順・高さ48px固定（japan モデルは内部 reshape が高さ48を要求）。
- 行分割・単語分割・左右余白詰めはすべて純粋な canvas 処理。Tesseract 時代の二値化（局所適応しきい値・デスペックル）は不要になり削除済み。
- **自動デスキュー**（±12°）と**台形補正**（4点ホモグラフィ）は純JS実装。

### 傾き補正・台形補正

- **自動デスキュー**: 矩形モードの読み取り前に、±12°の範囲で候補角を走査し、行射影プロファイルの分散（シャープさ）が最大になる角度を推定して回転補正。|角度| < 1°なら省略。解析ラスタは約600pxに制限して高速化。
- **台形補正**: 切り抜きに「台形補正」モードを用意し、4つの角を独立にドラッグして輪郭に合わせると、射影変換（ホモグラフィ、8元 DLT をガウス消去で解く）で真正面の長方形へ逆写像（バイリニア）。モード切替時にラベルらしい領域を検出して角の初期位置を自動サジェスト（外れても手で調整可、検出失敗時は矩形の角にフォールバック）。出力サイズは `W = round(mean(上辺, 下辺))`, `H = round(mean(左辺, 右辺))` を `[16, 2000]` にクランプ。

### 単語レベルの自動分割

各行を列方向のインク・プロファイル（グレースケール＋大津の二値化）で走査し、単語間の空白を検出して単語ごとに個別の枠で切り出す。

- 分割しきい値: **英数字はギャップ長 ≥ 行高の45%**（最低3px）。文字間カーニングはこれを超えないため分割されない。
- 各単語は自身のインク行に応じて上下も詰め直し（余白15%を残してクランプ）、48px高さ正規化後に文字が大きく写るようにしてから個別認識・信頼度判定。**スコア0.5未満、または英数字モードで非ASCIIストリップ後に空の単語は破棄**し、行内の他の単語は生かす。
- 分割数が多すぎる場合（24個超、バーコード・模様の可能性）は分割せず行全体を一括認識。
- **日本語モード**は語間スペースが無いため、しきい値を行高の110%まで緩め、「定格 / 100V / 50Hz / 1.5A」のように明確に離れたフィールドだけを分割。連続する漢字かな（例: `東京都千代田区1-2-3`）は分割しない。
- 分割せず行全体を認識する場合は、まず左右の余白列を詰めて（`trimLineToInk`）から48px高さ正規化。余白の多い横長切り抜きをそのまま横に潰すと文字が欠ける（例: `50Hz` の `z` 落ち）ため、インク範囲だけを縮小対象にする。

効果: (a) 単語間スペースをCTCが安定出力しないケース（`MADE IN JAPAN`→`MADEINJAPAN`）を回避、(b) バーコード縞に隣接する数字だけを個別に救出。

### バーコードに強い行検出

行分割（水平射影プロファイル）のしきい値は、緩い絶対フロアで見つけた「候補ブロック」ごとのピーク値のうち**最も弱いブロックのピーク**を基準にする。バーコードのような単一の密なブロックが基準を釣り上げるのを防ぎ、候補が1つしかない通常の複数行ラベルでは従来と同じ挙動。

## ノイズ除去

### 信頼度による棄却（ハルシネーション対策）

行ごとの CTC 貪欲デコードで採用した各文字の確信度（非空白・非重複ステップの argmax 確率の平均。モデル出力は既に softmax 済み）が**0.5 未満の単語/行を破棄**。全行破棄なら結果は空文字列。

- 英数字モード: 辞書が中国語+ASCII のため、残った行からさらに非ASCII文字を除去（連続空白は1つに畳み込み、空行は破棄）。
- 日本語モード: 非ASCIIストリップは行わず（かな・漢字を残す）、全角→半角正規化のみ適用。

### 全角→半角の正規化（日本語モード）

保存対象が型番・住所であるため、日本語モードの認識結果は単語フィルタの前に全角ASCII（０-９Ａ-Ｚａ-ｚ）・全角ハイフン `－`・各種ダッシュ／マイナス・全角スペースを半角へ折り畳む（カタカナ長音符 `ー`（U+30FC）は保持）。これにより `1-2-3` や `KX-1234` が素の ASCII で保存され、数字トークンが単語フィルタの型番ルールに合致する。

### 単語フィルタ（ハイブリッド・トークン分類器）

信頼度の足切りをすり抜けるノイズ（認証マーク・ロゴの中の文字が孤立記号・単独CJK・無意味な短トークンとして残る）への対策。

**なぜ「辞書に載っている単語だけ残す」にしなかったか**: 型番・製造番号（`KX-1234AB` 等）は英単語ではないため、純粋な辞書フィルタはアプリの存在意義を消してしまう。そこで次のいずれかに該当するトークンだけ残す:

1. **英単語**: 小文字化して辞書に載っている（2文字以上、末尾句読点は除いて判定）。
2. **型番らしい文字列**: `/^[A-Za-z0-9][A-Za-z0-9\-\/.:#+]*$/` に一致し、数字を1文字以上含み、2文字以上（`KX-1234AB` / `5X-98765` / `100-240V` 等）。
3. **単位付きの数値**: `/^\d+(\.\d+)?(V|W|A|VA|Hz|kHz|mA|Ah|kg|g|L|mm|cm|°C)\.?$/i`。
4. **ラベル定型の略語ホワイトリスト**: `MODEL`, `MODELE`, `TYPE`, `SN`, `S/N`, `P/N`, `NO`, `NO.`, `LOT`, `REF`, `AC`, `DC`, `PSE`, `CE`, `FCC`, `MADE`, `IN`。

いずれにも該当しない（句読点のみ・無意味な短い記号列等）トークンは削除。

- **記号ノイズの除去**: 丸囲み英数字（U+2460–24FF）、丸囲み/角囲みCJK（U+3200–32FF、U+3300–33FF）、Letterlike Symbols（U+2100–214F）、Geometric Shapes（U+25A0–25FF）、Misc Symbols/Dingbats（U+2600–27BF）、および ®©™§※ を行ごとに一括除去してから判定。
- **CJK の扱い**: CJK文字どうしの間の空白は詰める。CJKの連続（ラン）を1単位とし、**ラン長2文字以上なら保持**（孤立した単独の漢字・かなは囲み文字誤読の典型として削除）。ラベル語彙の埋め込み辞書（型番・品番・型式・製造番号・定格・電圧・株式会社・日本製・取扱説明書・注意・警告など約80語）に含まれる／を含むランも保持。
- **EAN先頭1桁の例外**: 単独英数字トークンは通常2文字未満だと破棄するが、その行に数字が合計6桁以上ある場合に限り単独数字1文字を残す（例: `4 901234 567894` の `4`）。
- **UI**: 結果画面のテキストエリア上部に「単語フィルタ」トグル（既定 ON、`localStorage` 記憶）。タップでフィルタ後/フィルタ前（生の認識結果）を切替。全行が消えた場合は自動的に生テキストへフォールバックしトグルは OFF 表示。トグルはテキストエリア内容を丸ごと置換する（手動編集後に押すと編集は失われる）。

### 英単語リスト（辞書）

npm パッケージ [`word-list`](https://github.com/sindresorhus/word-list)（Sindre Sorhus 作、MIT）の `words.txt` を使用。

- 単語フィルタ初回使用時に `fetch()` → `split("\n")` → 小文字化して `Set` にキャッシュ（遅延ロード）。取得中は「辞書を読み込み中…」を表示。
- 取得失敗時は `console.warn` のみで、辞書チェックが常に `false` を返す「パターンのみモード」で継続（型番・単位・略語ホワイトリストは機能）。
- **JS の `Set`（WASMではない）を使う理由**: 27万語の完全一致ルックアップは `Set.has()` で O(1)・数MBメモリで十分高速で、WASM化のメリットが要求される規模ではない。

## セキュリティ（CSP）

`index.html` は厳格な CSP を `<meta http-equiv="Content-Security-Policy">` で指定。`'unsafe-inline'` / `'unsafe-eval'` は使わず、インラインの `<script>` と `<style>` は sha256 ハッシュで許可（WASM のため `'wasm-unsafe-eval'` のみ許可）。

```
default-src 'none';
script-src 'sha256-…(inline script)…' https://cdn.jsdelivr.net 'wasm-unsafe-eval';
style-src 'sha256-…(inline style)…';
img-src 'self' blob: data:;
connect-src 'self' https://cdn.jsdelivr.net data:;
worker-src 'self' blob:;
manifest-src 'self';
base-uri 'none';
form-action 'none'
```

- `script-src`: インライン script（ハッシュ）、Vue 本体、onnxruntime-web の遅延ロード（`<script>` 挿入）と内部の動的 `import()`（いずれも jsdelivr）、WASM 実行（`wasm-unsafe-eval`）。
- `worker-src 'self' blob:`: onnxruntime-web の Blob URL Worker、および同一オリジンの Service Worker（`sw.js`）登録用。
- `manifest-src 'self'`: PWA の Web App Manifest（`manifest.webmanifest`）取得用。
- `connect-src`: `'self'` は自己ホストの日本語モデル・辞書（`models/japan_rec.onnx` / `models/japan_dict.txt`、`fetch` 取得）用。`https://cdn.jsdelivr.net` は ONNX Runtime の `.wasm` / PP-OCRv4 検出・認識モデル・辞書、単語フィルタの `word-list` 取得用。`data:` は WASM の `data:` URI 取得用。
- `img-src`: 保存画像・プレビュー（`data:` / `blob:`）。

### CSP ハッシュの再生成

`index.html` のインライン `<script>` か `<style>` を編集したら必ず実行:

```
node tools/update_csp_hash.mjs
```

依存なしの素の Node が、インライン `<script>` と `<style>` の sha256 を計算して CSP メタタグの該当トークンを書き換える。

> デプロイ時、Pages ワークフローは `<title>` の直前に `<meta name="app-version" content="<コミットSHA7桁>">` を挿入する（インライン script/style の中身は変えないため CSP ハッシュに影響しない）。アプリはこれをヘッダに小さく表示し、ブラウザキャッシュに旧版が残っていないかを可視化する。

## PWA（ホーム画面に追加）

インストール可能な PWA。ホーム画面から全画面（standalone）で起動できる。

- **Web App Manifest**（`manifest.webmanifest`）: `display:standalone`、`start_url:index.html`、`scope:.`（プロジェクトページ `/simple_ocr/` のサブパスに合わせて相対指定）、`theme_color`/`background_color`、192/512 の PNG アイコン（`any`＋`maskable`）。iOS 向けに `apple-touch-icon`（180）と `apple-mobile-web-app-*` メタも指定。`theme-color` は `prefers-color-scheme` で明暗2つ。
- **Service Worker**（`sw.js`, スコープ `/simple_ocr/`）: シェル（`index.html` ＋ manifest ＋アイコン）を precache し、ナビゲーションは network-first（オンライン時は常に最新、オフライン時のみキャッシュのシェル）。同一オリジン資産（`models/` など）は cache-first で実行時キャッシュ。OCR エンジン/モデル（数十MB, CDN）は precache せずネットワーク/ブラウザキャッシュに委ねる。**登録は HTTPS のみ**（HTTP のテストサーバでは登録しない）。
- アイコンは `tools/make_icons.mjs`（Chromium で SVG→PNG）で生成。Pages ワークフローが manifest / `sw.js` / `icons/` を `_site` へ配置する。
- 検証（`verify.mjs`）は manifest がロードでき（name/icons/`display:standalone`）、アイコンが 200、`apple-touch-icon` と web-app-capable メタが在ることを確認（CSP 違反ゼロも継続確認）。

## 依存（固定バージョン）

日本語の認識モデル・辞書（`models/japan_rec.onnx` / `models/japan_dict.txt`）はリポジトリ同梱・同一オリジン配信。それ以外は `cdn.jsdelivr.net`（npm ミラー）から取得。

| 依存 | バージョン | URL / 出所 |
| --- | --- | --- |
| Vue 3（ランタイム限定・prod、render 関数のみ） | 3.4.38 | `https://cdn.jsdelivr.net/npm/vue@3.4.38/dist/vue.runtime.global.prod.js` |
| onnxruntime-web（WASM 実行、遅延ロード） | 1.19.2 | `https://cdn.jsdelivr.net/npm/onnxruntime-web@1.19.2/dist/ort.wasm.min.js`（`wasmPaths` も同 dist、`ort-wasm-simd-threaded.wasm` 約11.0MB） |
| PP-OCRv4 文字検出モデル（DBNet） | @gutenye/ocr-models 1.4.2 | `.../assets/ch_PP-OCRv4_det_infer.onnx`（4,745,517 bytes ≈ 4.7MB） |
| PP-OCRv4 認識モデル（中国語+ASCII）+ 辞書 | @gutenye/ocr-models 1.4.2 | `.../assets/ch_PP-OCRv4_rec_infer.onnx`（約10.8MB）/ `.../assets/ppocr_keys_v1.txt` |
| PP-OCRv3 japan 認識モデル（自己ホスト） | PaddleOCR（Apache-2.0） | `models/japan_rec.onnx`（10,093,083 bytes ≈ 10.0MB）。出所: npm `multilingual-purejs-ocr@1.0.1` の `japan_PP-OCRv3_rec_infer.onnx`（md5 `defd7772…`） |
| japan 辞書（自己ホスト） | PaddleOCR（Apache-2.0） | `models/japan_dict.txt`（4,399字、17,332 bytes）。出所: `raw.githubusercontent.com/PaddlePaddle/PaddleOCR/main/ppocr/utils/dict/japan_dict.txt` |
| word-list（単語フィルタ辞書、遅延ロード） | 4.1.0 | `https://cdn.jsdelivr.net/npm/word-list@4.1.0/words.txt`（274,136語、生 約2.68MB / gzip 約697KB） |
| tesseract.js（縦書き、遅延ロード） | 5.1.1 | `https://cdn.jsdelivr.net/npm/tesseract.js@5.1.1/dist/tesseract.min.js`（＋`worker.min.js`）、コア `tesseract.js-core@5.1.1`（`tesseract-core-simd-lstm.wasm.js` 約3.8MB） |
| jpn_vert 縦書きモデル（自己ホスト） | @tesseract.js-data/jpn_vert 1.0.0（4.0.0_best_int） | `models/jpn_vert.traineddata.gz`（2,022,755 bytes） |
| @zxing/library（QR・バーコード、純JS・UMD global `ZXing`、遅延ロード） | 0.21.3 | `https://cdn.jsdelivr.net/npm/@zxing/library@0.21.3/umd/index.min.js`（約336KB） |

- Vue はランタイム限定ビルド（テンプレートコンパイラ＝`new Function` は CSP 抵触のため不使用）。UI は `h()` の render 関数のみ。
- **japan モデルの検証**: 統合前に onnxruntime（Python）でロードし、`型番 KX-1234` / `東京都千代田区1-2-3` / `定格 100V 50Hz 1.5A` / `とりせつ ABC-123` / `製造番号` などを合成レンダリングして推論・デコードを確認。出力次元 `C = 4401 = 辞書4,399字＋末尾スペース1＋blank1` を確認済み（CTC デコードは中国語 rec と同じ「index 0=blank、1..N=文字リスト、文字リスト=辞書行＋末尾スペース」規則）。入力高さは48固定。
- **ライセンス**: PaddleOCR のモデル・辞書は Apache-2.0。

## 検証（自動テスト）

```
node tools/verify.mjs
```

Playwright + Chromium（プリインストール）で以下を確認する。**CSP 違反・JS エラーがあれば失敗**。

1. ローカル HTTP で `index.html` を配信して開く。コンソール／ページエラーを収集。撮影画面の「モードと撮影のコツ」アコーディオンが既定で閉じ、開くとモード説明＋初回ダウンロード容量（MB）が出ることを確認。
2. **SE2 no-scroll ゲート**: ビューポートを 375×553 にして、対象コンテナの `scrollHeight ≤ clientHeight`（自身が縦スクロールしない）を検証する。撮影画面は `<main>`、切り抜き画面（縦長画像／横長画像）・結果画面は認識モーダルの `.modalbody`、一覧はカレンダー（`.cal`）の下端が `innerHeight` 内。アプリは固定高シェルのため文書自体はスクロールしない。各チェック後は広いビューポートへ戻す。
3. 英数字ラベル画像（`MODEL: KX-1234AB` / `S/N 5X-98765`）を注入 → 認識モーダルの切り抜きステージ表示 → 実ポインタで四隅を全体に拡大 → 「指定範囲」→ PaddleOCR で `/KX[-—_ ]?1234AB/i` と `/98765/` 一致、エンジン表示が PaddleOCR（モードは切り抜き画面の既定＝英数字）。
4. 「範囲を選び直す」→「全体読取」→ DBNet 検出＋認識でも同テキスト一致、エンジン表示が PaddleOCR。
5. 保存 → **日単位**に着地（日付は navlabel、記録が出る。前の日/次の日は単一記録日で無効）→ 「カレンダー」タブ（header にスコープ）でカレンダー画面＋日バッジ（`.caldot`）→ SE2 カレンダーゲート（`main` を no-scroll 判定）。切替トグルの相互遷移を検証: calendar→月単位（`.datehdr-link` あり・`.calgrid` 無し・記録あり／月ナビで年月ラベルが変化）→ 日付見出しタップで日単位 → トグルで日単位↔カレンダー。リロード後、カレンダータブ→日タップで記録が永続（IndexedDB）。続けて「編集」→ **全画面の編集モーダル**（`.editmodal`）が開き、テキスト欄が十分高い（>200px）・キャンセルが左端・タブ無し・既存テキスト prefilled → 変更して「保存」→ 更新 → リロード後も編集後テキストが永続。切り抜き・結果画面もアクション行の左端が「キャンセル」であることを確認。さらに**再認識（B案）**: 記録の「再読取」→ 認識モーダル（撮影/カレンダータブなし）→「キャンセル」で戻り件数不変 → 再度「再読取」→「上書き保存」で同一レコードを更新（新規追加されず件数不変・更新テキスト反映）→ リロード後も件数不変で永続 → もう一度「再読取」→「新規保存」で件数が1件増える。
6. 撮影へ戻り jpn 画像を注入 → 切り抜き画面で「日本語」モードを選択 → 枠拡大 →「指定範囲」（japan 認識モデル）。CJK フォントがあれば `品番 AB-1234`（エンジン表示 PaddleOCR も確認）、無ければ ASCII のみ画像で成功を確認。受け入れゲート: `東京都千代田区1-2-3`（埋め込み数字が正確）、`定格 100V 50Hz 1.5A`（数値・単位が残る。単位の大小文字は既知の弱点のため大小無視で判定）、かなテスト `型番たしかめ 12-34`（ひらがなが ASCIIストリップされず残る＋`12-34` 正確）。
7. **ノイズ耐性ゲート**: 斜めグラデ背景＋約800個の砂嵐ノイズ＋ビネットの上にラベル文字を描いた画像（決定論シード）を、切り抜き→英数字／日本語の両方に流し、期待文字列一致に加え「期待文字列に無い英数字・CJK文字数（ハルシネーションの目安）」が英数字≤3・日本語≤6。単語フィルタのトグル機構（ON→OFFで生テキストに切替、生のガーベジ数≥フィルタ後）も検証。
8. **単語フィルタ（デコイ認証マーク）**: 丸囲み「R」・角囲み「検」・三角記号・`MODEL: KX-1234AB` / `S/N 5X-98765` / `MADE` / `JAPAN` を描いた画像を英数字経路に流し、`KX-1234AB` / `98765` / `MADE` / `JAPAN` が残り、単独1文字トークンが残らず、ガーベジ数≤2。
9. **単語レベル分割**: 広い間隔の `MADE     IN     JAPAN` 行を含む画像で、同じ出力行に `MADE` と `JAPAN` が含まれる（`IN` は認識揺れで欠けても許容）。
10. **バーコード隣接数字**: 縦縞40本のバーコード風ブロック直下の EAN 風 `4 901234 567894` で、`901234` / `567894` / 単独 `4`（EAN例外）が含まれ、ガーベジ数≤2（縞からトークンが残らない）。
11. **QR・バーコード（ZXing）**: ページ内で QR（ZXing writer）と EAN-13（95モジュールを手描画。ZXing の writer は QR のみ対応のため）を生成して注入し、「QR・バーコード読取」で `HELLO-OCR-12345` / `4901234567894` が復号され、エンジン表示が `ZXing (QRコード)` / `ZXing (EAN-13)`、CSP 違反ゼロ。
12. **縦書き（Tesseract jpn_vert）**: IPAゴシックで右→左の列に描いた縦書き画像を「縦書き」モードで読み、全体読取（3列）・指定範囲読取（既定の枠内の2列）とも、全列が**右→左の順に別行**で出ること、エンジン表示が `jpn_vert`、CSP 違反ゼロ、traineddata を jsdelivr から取得しない（自己ホスト）。SE2 幅で切り抜き画面の5ボタン（英数字/日本語/縦書き＋矩形/台形補正）が1行に収まること。

> 補足: サンドボックスの通信ポリシーで `cdn.jsdelivr.net` が遮断されるため、検証時のみ jsdelivr へのリクエストを傍受し、`registry.npmjs.org` から取得した同一バージョンの npm パッケージ（`tools/.cdncache/`、Git 追跡対象外）で応答する。実ブラウザは jsdelivr から直接取得し、アプリ自体は改変しない。Chromium の実行ファイルは `chromium-<バージョン>/chrome-linux{,64}/chrome` を自動解決（イメージ更新で版・レイアウトが変わるため）。

## 既知の制限

- **オンライン必須**: Vue / ONNX Runtime WASM / PP-OCRv4 検出・認識モデル（初回約22〜27MB）は CDN 取得、日本語モデル・辞書（約10MB）は同一オリジン取得。いずれも初回はネットワーク越し（以後ブラウザキャッシュ）で、`file://` 直開きはモデルの `fetch` が失敗する。完全オフライン化には CDN 資産の自前ホスティングが必要。
- **日本語認識モデルの弱点**: PP-OCRv3 japan は、漢字に隣接した孤立大文字ラテン（`型番 KX` の `X`→`メ`）や単位の大小文字（`V`→`v`、`Hz` の揺れ）で誤りが出ることがある。数字・漢字・かなは良好で、住所・数値・かな・数字入り型番はカバー（結果はテキストボックスで編集可）。純粋な型番読み取りは英数字モードの方が高精度。
- 英数字モードの辞書は中国語+ASCII のため、まれに漢字ノイズが混じる（非ASCIIストリップで大半除去）。大きく斜めのラベルは自動デスキュー（±12°）と台形補正で補うが、範囲がずれると精度低下。範囲指定で読みたい行だけを囲むのが最も効果的。「全体を読み取る」の DBNet は極端な低コントラスト・過密レイアウトで検出漏れの可能性（その場合は範囲指定を推奨）。
- **保存容量**: 画像は最長800px/JPEG 0.7 に縮小保存するが、IndexedDB 容量はブラウザ依存。多数保存で上限に達する可能性。エクスポート機能なし。
- **クリップボード読み取り**は secure context（HTTPS/localhost）とユーザー許可が必要で、対応はブラウザ依存。
- **保存画像の EXIF** は描画時に向きのみ反映。位置情報等は保持しない。
- カレンダーは単月表示のみ。テキスト編集（`text` 上書き）はできるが、検索・タグ付けなどの管理機能はない。
- 検証は Chromium のみ（Playwright）。実機 Safari の自動テストは含まない。
- **単語フィルタの弱点**: CJKラン長のみの判定のため無関係な2文字以上のノイズを誤保持しうる／英語辞書は一般語で固有名詞は限定的／トグルはテキストエリアを丸ごと上書き（手動編集は失われる）／辞書取得失敗時はパターンのみモードで一般英単語が削除されうる。
- **単語レベル分割の弱点**: 単語間隔が狭い書体・詰め組み・筆記体風では未分割のまま（悪化はしない）／文字内に大きな空白がある装飾書体では過分割の可能性（24分割超はフォールバックするが、それ未満の誤分割では断片が個別判定され本来1単語が欠けることがある）／EAN単独数字の例外は行に数字6桁以上あるときのみ。
