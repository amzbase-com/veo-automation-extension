<!--
  LINK STATUS: PARTIAL. The Chrome Web Store listing is LIVE — every "Install"
  link points to it. The official website is NOT live yet, so every bare
  "Website" link still points to THIS GitHub repo as a non-broken placeholder.
  Swap in the real website URL the moment it goes live.

  How links are distinguishable:
    - Install links are the Chrome Web Store URL, ending with  ...?hl=<lang>  (live)
    - Website links are the bare repo URL  ...veo-automation-extension  (no ?hl, placeholder)

  One-shot swap of the website placeholder across all 45 README files (run from repo root):

    sed -i '' \
      -e 's|https://github.com/amzbase-com/veo-automation-extension|YOUR_WEBSITE_URL|g' \
      README.md i18n/README_*.md
-->

[![Chrome ウェブストアでダウンロード](https://img.shields.io/badge/⬇_インストール-Chrome_ウェブストア-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=ja)
[![Website](https://img.shields.io/badge/🌐_公式サイト-アクセス-blue?style=for-the-badge)](https://github.com/amzbase-com/veo-automation-extension)

# 🎬 VEO Automation — Google Flow を一括自動化、VEO 3 動画 & Nano Banana 画像をバッチ生成

[![English](https://img.shields.io/badge/English-blue)](../README.md) [![中文](https://img.shields.io/badge/中文-red)](README_zh.md) [![Español](https://img.shields.io/badge/Español-blue)](README_es.md) [![हिन्दी](https://img.shields.io/badge/हिन्दी-blue)](README_hi.md) [![Português (BR)](https://img.shields.io/badge/Português%20(BR)-blue)](README_pt-BR.md) [![العربية](https://img.shields.io/badge/العربية-blue)](README_ar.md) [![Русский](https://img.shields.io/badge/Русский-lightgrey)](README_ru.md) [![日本語](https://img.shields.io/badge/日本語-purple)](README_ja.md) [![Deutsch](https://img.shields.io/badge/Deutsch-green)](README_de.md) [![Français](https://img.shields.io/badge/Français-yellow)](README_fr.md) [![한국어](https://img.shields.io/badge/한국어-orange)](README_ko.md) [![Italiano](https://img.shields.io/badge/Italiano-blue)](README_it.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-blue)](README_id.md) [![Türkçe](https://img.shields.io/badge/Türkçe-blue)](README_tr.md) [![Tiếng Việt](https://img.shields.io/badge/Tiếng%20Việt-blue)](README_vi.md) [![Polski](https://img.shields.io/badge/Polski-blue)](README_pl.md) [![Nederlands](https://img.shields.io/badge/Nederlands-blue)](README_nl.md) [![ไทย](https://img.shields.io/badge/ไทย-blue)](README_th.md) [![繁體中文](https://img.shields.io/badge/繁體中文-blue)](README_zh-TW.md) [![Українська](https://img.shields.io/badge/Українська-blue)](README_uk.md) [![Filipino](https://img.shields.io/badge/Filipino-blue)](README_fil.md) [![Bahasa Melayu](https://img.shields.io/badge/Bahasa%20Melayu-blue)](README_ms.md) [![Română](https://img.shields.io/badge/Română-blue)](README_ro.md) [![Svenska](https://img.shields.io/badge/Svenska-blue)](README_sv.md) [![Čeština](https://img.shields.io/badge/Čeština-blue)](README_cs.md) [![Ελληνικά](https://img.shields.io/badge/Ελληνικά-blue)](README_el.md) [![Magyar](https://img.shields.io/badge/Magyar-blue)](README_hu.md) [![Dansk](https://img.shields.io/badge/Dansk-blue)](README_da.md) [![Suomi](https://img.shields.io/badge/Suomi-blue)](README_fi.md) [![Slovenčina](https://img.shields.io/badge/Slovenčina-blue)](README_sk.md) [![Norsk Bokmål](https://img.shields.io/badge/Norsk%20Bokmål-blue)](README_nb.md) [![Hrvatski](https://img.shields.io/badge/Hrvatski-blue)](README_hr.md) [![Català](https://img.shields.io/badge/Català-blue)](README_ca.md) [![Kiswahili](https://img.shields.io/badge/Kiswahili-blue)](README_sw.md) [![Azərbaycan](https://img.shields.io/badge/Azərbaycan-blue)](README_az.md) [![Afrikaans](https://img.shields.io/badge/Afrikaans-blue)](README_af.md) [![Lietuvių](https://img.shields.io/badge/Lietuvių-blue)](README_lt.md) [![Latviešu](https://img.shields.io/badge/Latviešu-blue)](README_lv.md) [![Eesti](https://img.shields.io/badge/Eesti-blue)](README_et.md) [![isiZulu](https://img.shields.io/badge/isiZulu-blue)](README_zu.md) [![Galego](https://img.shields.io/badge/Galego-blue)](README_gl.md) [![Euskara](https://img.shields.io/badge/Euskara-blue)](README_eu.md) [![Íslenska](https://img.shields.io/badge/Íslenska-blue)](README_is.md) [![Gaeilge](https://img.shields.io/badge/Gaeilge-blue)](README_ga.md) [![Cymraeg](https://img.shields.io/badge/Cymraeg-blue)](README_cy.md)

> **VEO Automation** は、[Google Flow](https://labs.google/fx/tools/flow) を一括生成スタジオに変える Chrome 拡張機能です。何百ものプロンプトをキューに積み、**VEO 3** 動画と **Nano Banana** 画像をまとめてバッチ生成し、すべての成果物を自動ダウンロード。プロンプトを1件ずつ手作業で見守る時代は終わりです。

**このガイドが扱うキーワード:** Google Flow 自動化 · VEO 自動化 · VEO 3 一括生成 · Nano Banana 画像 バッチ生成 · AI動画 一括生成 ツール · VEO動画 自動ダウンロード · Google Flow Chrome拡張機能。

---

## 📑 目次

- [なぜ VEO Automation なのか](#-なぜ-veo-automation-なのか)
- [主な機能](#-主な機能)
- [インストール](#-インストール)
- [クイックスタート](#-クイックスタート)
- [生成モード](#-生成モード)
- [設定リファレンス](#-設定リファレンス)
- [ヒントとベストプラクティス](#-ヒントとベストプラクティス)
- [トラブルシューティング](#-トラブルシューティング)
- [よくある質問（FAQ）](#-よくある質問faq)
- [プライバシーと権限](#-プライバシーと権限)
- [料金プラン](#-料金プラン)

---

## 🚀 なぜ VEO Automation なのか

Google Flow は強力ですが、公式 UI では **プロンプトを1件ずつ** 実行し、ファイルを **1つずつ** ダウンロードするしかありません。短尺動画、マーケティングクリエイティブ、絵コンテ、商品ショットなど、コンテンツを大量に作る人にとって、この手作業のループこそがボトルネックです。

VEO Automation は、それを取り除きます:

- **リストを貼って、あとは放置。** 数十〜数百のプロンプトを投入すれば、拡張機能が再試行を挟みながら順番に処理。その間、あなたは別の作業に集中できます。
- **VEO 3 動画 *と* Nano Banana 画像を1つのツールで。** 多くの自動化ツールは動画にしか対応していません。本拡張機能は、Google Flow の動画モデルと Nano Banana 画像モデルの両方を、1つのサイドパネルからバッチ処理します。
- **ファイルは自動でディスクへ。** 完成した動画・画像はすべてリネームされ、プロジェクトごとのフォルダに保存。右クリック保存のマラソンはもう不要です。

*Google Flow バッチツール*、*VEO 3 一括生成ツール*、あるいは *Nano Banana 画像を自動ダウンロードする方法* を探してここにたどり着いたなら、まさにそのために作られたツールです。

---

## ✨ 主な機能

| 機能 | 内容 |
| --- | --- |
| 🚀 **バッチキュー** | 無制限のプロンプトを待機リストに追加。タスクは自動で次々と実行されます。 |
| 📝 **テキストから動画（VEO 3）** | プロンプトを貼り付けるか、数百行の `.txt` ファイルをアップロードして動画を大量生成。 |
| 🖼️ **画像から動画（VEO 3）** | 開始フレーム／終了フレーム制御で、静止画をアニメーション化。 |
| 🎨 **テキストから画像（Nano Banana）** | テキストの説明から画像をまとめてバッチ生成。 |
| 🔄 **画像から画像（Nano Banana）** | 参照画像を大規模に変換・編集。 |
| 💾 **自動ダウンロード** | 完成した動画・画像を即座にローカルへ保存。プロジェクトフォルダごとに整理されます。 |
| 🔁 **自動リトライ** | ネットワークの不調や Google 側の「作成失敗」が起きても、待機して自動的に再試行。 |
| 🔗 **クリップ連結（concat）** | 8秒のセグメントをつなぎ、より長い連続動画に。 |
| ⚙️ **きめ細かいカスタマイズ** | モデル、アスペクト比（16:9 / 9:16 / 1:1）、プロンプトごとの出力数（1〜4）、同時実行数、プロンプト間ディレイを選択可能。 |
| 🌍 **7言語対応** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский。 |

---

## 📥 インストール

### Chrome ウェブストア（推奨）

1. Chrome ウェブストアで [**VEO Automation の掲載ページ**](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=ja) を開きます。
2. **Chrome に追加** → **拡張機能を追加** をクリック。
3. 拡張機能をピン留め: Chrome ツールバーのパズルピースアイコンをクリックし、**VEO Automation** の横のピンをクリック。次回からワンクリックで起動できます。

> **対応環境:** Chrome 137 以降（Edge や Brave などの Chromium ベースのブラウザを含む）。拡張機能は Google Flow の横に **サイドパネル** として開きます。

---

## ⚡ クイックスタート

1. **Google Flow を開く。** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow) にアクセスし、プロジェクトを開く（または作成）します。拡張機能は Flow のプロジェクトページでのみ有効になります。
2. **サイドパネルを開く。** VEO Automation のアイコンをクリック。サインインすると、1日の無料枠が解放されます。
3. **モードを選ぶ。** 5つの生成モード（後述）から1つを選択します。
4. **プロンプトを追加する。** 直接入力するか、`.txt` ファイルをアップロードします。
5. **実行をクリック。** キューが各タスクを処理し、エラー時には再試行し、成果物を自動ダウンロードする様子を見守りましょう。

> ℹ️ **「デバッグ中」バナーについて。** 拡張機能の実行中、Chrome の上部に *「… をデバッグしています」* というバーが表示されます。これは必要な動作です: Google Flow は本物の信頼できるユーザー入力のみを受け付けるため、拡張機能は Chrome 公式のデバッグインターフェースを通じてページを操作します。マルウェアではありません — 信頼性の高い自動化のために必要なコストです。バッチの実行中はバナーを閉じないでください。

---

## 🎛️ 生成モード

### 1. テキストから動画 — VEO 3

テキストから直接、動画を大量生産します。

1. **テキストから動画** を選択。
2. ボックスにプロンプトを入力（各プロンプトは **空行** で区切る）するか、**.txt をアップロード** をクリックしてプロンプトリストを取り込みます。
3. 長さを設定（8秒の単一クリップ、またはより長い連結動画は **Concat**）。
4. **実行** をクリック。

**プロンプトリストの例:**

```
ゴールデンアワーの崖に立つ孤独な灯台、下では波が砕け、ゆっくりとシネマティックにドリーイン。

雨に濡れたネオン輝く東京の路地、濡れたアスファルトに映る反射、立ちのぼる湯気、手持ちカメラの質感。

秋の森を滑空する空撮、木々の間に立ちこめる朝靄、暖かな光。
```

### 2. 画像から動画 — VEO 3

静止フレームに命を吹き込みます。

1. **画像から動画** を選択。
2. **画像を選択**（複数選択対応）をクリックし、名前・日付・任意の順序でドラッグして並べ替えます。
3. 画像ごとにプロンプトを記述（空行で区切る）。
4. 長さを選んで **実行**。

> **ヒント:** 開始フレーム + 終了フレームを使えば、モーションの始まりと終わりを制御できます。設定でプロンプトあたりの画像数を 1〜2 枚に指定してください。

### 3. テキストから画像 — Nano Banana

説明文から画像を、まとめて生成します。

1. **テキストから画像** を選択。
2. 詳細な画像プロンプトを入力（空行で区切る）。
3. 設定でアスペクト比と画質を指定。
4. **実行** — すべての画像が、選んだ解像度（1K / 2K / 4K）で自動ダウンロードされます。

### 4. 画像から画像 — Nano Banana

参照画像を大規模に編集・スタイル変更します。

1. **画像から画像** を選択。
2. ソース画像をアップロード。
3. 変換用のプロンプトを記述（例: *「同じキャラクター、サイバーパンクの衣装、夜の屋上」*）。
4. **実行** すると、参照画像をもとにバリエーションを生成します。

> **ファイル名でキャラクターを自動マッチング（任意）:** 参照画像を `dog.png`、`cat.png`、`duck.png` のように命名します。*「dog playing with cat（犬が猫と遊ぶ）」* と書かれたプロンプトは、自動的に `dog.png` と `cat.png` を取り込みます。シリーズ全体でキャラクターの一貫性を保つのに最適です。

### 5. キュー管理

- **プロンプトキュー** で、待機中のすべてのタスクを確認。
- 不要になったタスクを **削除** したり、実行中のバッチを **停止** したり。
- プロンプトごとの進捗をリアルタイムで追跡。

---

## ⚙️ 設定リファレンス

**設定** タブを開いて、動作を調整できます。

**一般**
- **デフォルトモード** — パネルを開くたびに自動選択されます。
- **デフォルトのアスペクト比** — 16:9、9:16、または 1:1。
- **プロンプトあたりの出力数** — プロンプトごとに 1〜4 本の動画／画像。
- **同時実行プロンプト数** — 1〜6 件のプロンプトを同時に実行。
- **プロンプトディレイ** — サーバー負荷を抑えるため、プロンプト間で 0〜300 秒待機。

**モデル**
- **動画モデル** — VEO モデルを選択（例: VEO 3 / VEO 3 Fast）。
- **画像モデル** — テキストから画像、画像から画像向けの Nano Banana。

**ダウンロード**
- **動画品質** — 720p、1080p、またはオフ。
- **画像品質** — 1K、2K、4K、またはオフ。
- ファイルは Chrome のダウンロードフォルダに、プロジェクトごとのサブフォルダで保存されます。

**詳細設定**
- **最大リトライ回数** — 失敗時に 1〜20 回まで再試行。
- **デフォルトの動画フレーム** — 8秒 または Concat。
- **プロンプトあたりの最大画像数** — モードごとに設定。
- **言語** — UI を 7言語の中から切り替え。

---

## 💡 ヒントとベストプラクティス

**プロンプトの書き方**
- 被写体、スタイル、カメラの動き、ライティングを具体的に。
- Google Flow では、英語のプロンプトが最も安定する傾向があります。
- プロンプト同士は1つの空行で区切ってください。

**スループット vs. 安定性**
- オフピーク時: 同時実行 ~3 件がうまく機能します。
- ピーク時: 2 件に減らし、ディレイを ~30 秒に上げると「作成失敗」エラーが減ります。
- 同時実行数を増やすほど速くなりますが、安定性は下がります。好みに合わせて調整を。

**アセットの管理**
- 自動マッチングが機能するよう、参照画像には分かりやすい名前を付けましょう。
- 形式は PNG / JPG / GIF に統一し、できれば各 10 MB 未満に。

**信頼性**
- 夜間の無人バッチでは **自動リトライ** をオンのままに。
- ディレイを長くするほどサーバー負荷が軽くなり、失敗が減ります。

---

## 🔧 トラブルシューティング

| 症状 | 原因と対処 |
| --- | --- |
| **拡張機能が何も反応しない** | Google Flow の **プロジェクト** ページにいる必要があります。拡張機能が有効か確認し、ページを更新してパネルを開き直してください。 |
| **「動画を作成できません」** | Google Flow が一時的に混雑しています。ご心配なく — 拡張機能は空きが出るまで ~30 秒ごとに待機・再試行します。 |
| **動画／画像がダウンロードされない** | Chrome で: **設定 → ダウンロード → 「ダウンロード前に各ファイルの保存場所を確認する」をオフ** にします。その後、設定でダウンロード品質を再確認してください。 |
| **「ポリシーエラー」** | プロンプトまたは画像が Google のコンテンツポリシーに抵触しました。ツールはそのタスクをスキップし、自動的に次へ進みます。 |
| **生成が失敗し続ける** | 接続を確認し、プロンプトが有効かをチェックし、最大リトライ回数を上げ、ブラウザのコンソールで手がかりを確認してください。 |
| **ページが勝手に縮小した** | 意図的な動作です — ツールはボタンを正確に特定するためにズームを調整します。バッチ実行中は手動でズームを変更しないでください。 |
| **「デバッグ中」バナーが消えない** | 実行中は想定どおりの動作です（クイックスタート参照）。バッチが完了するか、停止すると消えます。 |

---

## ❓ よくある質問（FAQ）

**VEO Automation は Google と提携していますか？**
いいえ。これは、公開されている Google Flow ウェブアプリを自動化する、独立したサードパーティ製ツールです。Google との提携・承認・関連は一切ありません。

**Nano Banana とは何ですか？**
Nano Banana は、Google Flow を通じて利用できる画像モデルです。VEO Automation を使えば、VEO 3 動画とあわせて、同じキューから Nano Banana 画像をバッチ生成・自動ダウンロードできます。

**本当に一度に何百もの動画を生成できますか？**
はい。プロンプトの `.txt` ファイルをアップロード（または長いリストを貼り付け）すれば、キューが1件ずつ自動リトライ付きで処理します。実際のスループットは、Google Flow の負荷状況と、同時実行数／ディレイの設定によって変わります。

**短尺の縦型動画にも対応していますか？**
はい — TikTok / Reels / Shorts には **9:16**、YouTube には **16:9**、正方形には **1:1** にアスペクト比を設定してください。

**ファイルはどこに保存されますか？**
Chrome のダウンロードフォルダに、プロジェクトごとのサブフォルダで整理され、並べ替えやすいよう自動的にリネームされて保存されます。

**API キーは必要ですか？**
いいえ。ブラウザ上で、あなた自身がログイン済みの Google Flow セッションを操作します — 別途の API キーや開発者アカウントは不要です。

**自分のデータはどこかに送信されますか？**
プロンプト、画像、動画は、ブラウザ内の Google Flow 上で処理されます。拡張機能は設定をローカルに保存します。[プライバシーと権限](#-プライバシーと権限) をご覧ください。

**対応ブラウザは？**
Chrome 137 以降と、Chromium ベースのブラウザ（Edge、Brave）。サイドパネル機能が必要です。

---

## 🔒 プライバシーと権限

- **ブラウザ内で動作。** 自動化は、あなた自身の Google Flow セッション上で行われます。
- **最小限のデータ。** 設定は Chrome のローカルストレージに保存されます。拡張機能があなたの創作コンテンツを販売・収集することはありません。
- **限定された権限。** ホストアクセスは `labs.google/*`（Flow を自動化するため）と、拡張機能自身のバックエンド（サインインと利用枠のため）に限定されています。
- **デバッガー権限** は、ページが要求する信頼された入力イベントを Google Flow に送るためだけに使用されます — [クイックスタート](#-クイックスタート) を参照。

詳細はこちら: [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)

---

## 💳 料金プラン

VEO Automation は **フリーミアム** です:

- **無料** — 毎日リセットされる1日の生成枠。お試しや軽い利用に最適です。
- **Pro** — 大規模バッチを回すヘビーユーザー向けの、より多い、または無制限の枠。

サイドパネル内でサインインすると、現在の利用枠を確認できます。プランの管理は [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension) から。

---

## 🌐 リンク

- **インストール:** [Chrome ウェブストア](https://chromewebstore.google.com/detail/veo-flow-automation-%E2%80%94-bat/inmkimakahiennggieafocbmfjlmfbhn?hl=ja)
- **公式サイト:** [https://github.com/amzbase-com/veo-automation-extension](https://github.com/amzbase-com/veo-automation-extension)
- **Google Flow:** [labs.google/fx/tools/flow](https://labs.google/fx/tools/flow)

---

_免責事項: VEO Automation は独立したプロジェクトであり、Google または Google Flow チームとの提携・承認・関連は **一切ありません**。「VEO」「Nano Banana」「Google Flow」「Google」は Google LLC の商標です。本ツールの利用は、Google の利用規約に従うものとします。_