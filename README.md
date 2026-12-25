# Blue Archive DB (SCHALE.OS)

Blue Archive の個人用データベース。生徒・ガチャ・攻略メモ・編成・素材を一元管理する Vue 3 SPA。
ビルドもパッケージのインストールも不要で、ブラウザだけで動く。

公開ページ: <https://termnix-it.github.io/>(開発中。生徒のアイコン画像はまだ一部の生徒にしか入っていない)

## 特徴

- **生徒管理** — マスタ CSV から生成した生徒データに、育成記録(所持 / 絆Lv / 神秘開放 / 固有武器 / スキル / 装備 / 能力開放 / 必要素材 / メモ)を付けて管理する。一覧はカードグリッドで、学校・レアリティ・攻撃タイプ・クラス・入手区分などで絞り込める。学校別の所持率を確認できる「所持チェッカー」もある
- **ガチャシミュレーター** — ピックアップ / 期間限定ピックアップ / 周年限定(★3 合計 6%)/ アーカイブの 4 つの募集を切り替えて引ける。2026/07/29 の募集リニューアルに合わせた呼び出しチャージ(100 で ★3 確定・200 で PU 確定)と、アーカイブ募集のポイント交換(200pt)、10 連目の ★2 以上保障を再現し、排出枠の内訳も表示する
- **攻略メモ** — Markdown で書けるメモ。カテゴリ別のメモボード、タイトルと本文の検索、編集 / 分割 / プレビューの切り替え、記号の入力補助ボタンがある
- **チーム編成** — 通常編成(ストライカー 4 / スペシャル 2)と制約解除決戦(6 / 4)の 2 モード。用途で分類でき、未所持の生徒を含む編成だけを絞り込める
- **素材管理** — ゲーム内の育成素材 276 種をあらかじめ登録してあり、所持数を表に入力するだけで管理できる。一括確認の画面では、合計や EXP 換算と、生徒ごとの必要素材の過不足を確認できる
- **ミニゲーム** — ヘイローを合体させて進化させる物理パズル「ヘイローゲーム」で遊べる
- **使い方ガイド** — 各タブの使い方と、エクスポート / インポートの手順を説明する「使い方」タブがある
- **バックアップ** — 全データを JSON ファイルにエクスポートできる。インポートするときは、今のデータを置き換えるか、マージするかを選べる

## デザイン

**SCHALE.OS テーマ** — Blue Archive のゲーム内 UI を思わせる、Light 基調の独自テーマ。
青のブループリントグリッドを背景に、斜めにカットしたタブやカードを並べる。色は役割で使い分け、青(`#3ea8ff`)を通常の操作、黄(`#fbbf24`)を保存や募集などの主要な操作、ピンク(`#ff4f8b`)を ★3・限定・PU に使う。

## 起動方法

ビルド不要。Python 標準サーバーで起動:

```bash
python -m http.server 8080
```

ブラウザで `http://localhost:8080` を開く。

## 技術スタック

- **Vue 3** (CDN / ランタイムコンパイラ付きフルビルド)
- **Dexie.js v3** (IndexedDB ラッパー)
- **Marked.js** (Markdown → HTML)
- **Matter.js** (ミニゲームの物理エンジン)
- パッケージマネージャ・ビルドツール・トランスパイラ不要

## レイアウト

```
┌──────────────────────────────────────────────────────┐
│ Header (≡ / タイトル / 所持数 / チャージ / ⚙ データ) │
├──────────────────────────────────────────────────────┤
│ Tab Nav                                              │
│ (生徒/ガチャ/攻略メモ/編成/素材/ミニゲーム/使い方)   │
├──────────┬───────────────────────────────────────────┤
│          │                                           │
│ Side     │  Main Content                             │
│ Panel    │  (タブのメインビュー)                      │
│ (タブ別) │                                           │
│          │                                           │
└──────────┴───────────────────────────────────────────┘
```

サイドパネルはタブごとに別コンポーネントで、検索・フィルタ・モード切替などの操作を受け持つ。
エクスポートとインポートは、ヘッダー右の「⚙ データ」メニューから実行する。
ヘッダー左の `≡` ボタンでサイドパネルを開閉できる(画面幅が 768px 以下のときはドロワーで表示する)。

## プロジェクト構造

```
BlueArchiveWiki/
├── index.html              # 単一HTMLエントリ
├── db.js                   # Dexie スキーマ + CRUD
├── data/
│   ├── constants.js            # UI 選択肢・分類・ガチャ排出率テーブル等
│   ├── materials.js            # 素材マスタ (カテゴリ・段階・全素材)
│   ├── students.master.csv     # 生徒マスタ編集ソース
│   └── students.master.json    # ビルド成果物 (CSV から生成)
├── scripts/
│   ├── build-students.py       # CSV → JSON ビルド (画像の補完・検査、--push で公開)
│   └── import-wiki-students.py # wiki のキャラクター一覧 → CSV 取り込み
├── utils/io.js             # JSON エクスポート/インポート
├── components/
│   ├── StudentList.js          # 生徒カードグリッド
│   ├── StudentSidebar.js       # 生徒: 表示切替 + 検索 + フィルタ
│   ├── StudentChecker.js       # 生徒: 学校別所持チェッカー
│   ├── StudentDetail.js        # 生徒: 詳細編集モーダル
│   ├── GachaSimulator.js       # ガチャ: シミュレータ本体
│   ├── GachaSidebar.js         # ガチャ: モード切替 + チャージ入力 + 排出枠表
│   ├── StrategyMemo.js         # メモ: メモボード + Markdown エディタ
│   ├── MemoSidebar.js          # メモ: 一覧 + 検索 + 新規
│   ├── TeamComposition.js      # 編成: 編成カードの一覧 + 編集モーダル
│   ├── TeamSidebar.js          # 編成: モード切替 + 検索 + フィルタ
│   ├── MaterialManagement.js   # 素材: 所持数の入力 + 一括確認
│   ├── MaterialSidebar.js      # 素材: 表示切替 + 検索 + カテゴリ移動
│   ├── MiniGameHub.js          # ミニゲーム: ハブ + ゲーム登録
│   ├── MiniGameSidebar.js      # ミニゲーム: ゲーム一覧
│   ├── MiniGameHaloSuika.js    # ミニゲーム: ヘイローゲーム
│   ├── HelpGuide.js            # 使い方: ガイド本体
│   └── HelpSidebar.js          # 使い方: もくじ
├── app.js                  # Vue ルート + ストア + 起動
├── assets/
│   ├── favicon.svg
│   ├── style.css               # SCHALE.OS テーマ全体
│   └── students/               # 生徒のマスタ画像 (<id>.webp。仕様は同フォルダの README)
├── docs/
│   ├── data-management.md      # データ層・定数・拡張手順のまとめ
│   └── minigame-halo-assets.md # ヘイローゲームの画像差し替え手順
├── pirafu.yaml             # Pirafu2411 Playground に掲載する作品情報
└── pirafu/media/           # 掲載用のサムネイル
```

## データ管理 / 拡張

ドロップダウンの選択肢、ガチャ排出率テーブル、生徒マスタなどデータ層の構成と
**新しい学校・攻撃タイプ・ガチャモード等を追加する手順** は
[`docs/data-management.md`](docs/data-management.md) を参照。

主な要点:

- 生徒マスタは `data/students.master.csv` を編集 → `python scripts/build-students.py` でJSON再生成
- 生徒のマスタ画像は `assets/students/<id>.webp` に置いて `python scripts/build-students.py --push` で公開(手順は [`assets/students/README.md`](assets/students/README.md))
- UI 選択肢系の定数は `data/constants.js`、素材の種類は `data/materials.js` に集約
- 育成データ・素材の所持数・呼び出しチャージは `localStorage`、メモ・編成・アップロードした画像は IndexedDB(Dexie)に保存
- データはブラウザ内のみ。**サーバーには送信されない**(エクスポートでバックアップ可能)

## ライセンス

個人利用前提のローカルツール。Blue Archive の知的財産権は Nexon Games / Yostar Games に帰属。
