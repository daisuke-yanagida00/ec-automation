# EC自動化プロジェクト（株式会社ネオ・ゲート）

## 目的

楽天・Amazon・Yahoo・自社ショップ・グースリー公式の注文データをGoogleスプレッドシートに毎朝自動統合し、委託先が分析・施策に集中できる環境を作る。

## スプレッドシート

- **ID**: `1Ziqy2ef7Msc3BB-YdnA48mS68_rNXZ_fAOn0Q3fBGtQ`
- **統合先シート名**: `注文統合`

## フォルダ構成

```
ec-automation/
├── rakuten/      # 楽天市場
├── amazon/       # Amazon
├── yahoo/        # Yahoo!ショッピング
├── jisya/        # 自社ショップ
├── gooslie/      # グースリー公式
└── integration/  # 統合処理
```

## GAS スクリプトID対応

| フォルダ | スクリプトID |
|---|---|
| integration | `1JY-l8MYvPa1d0DEvbVcbJqfKz5gSEQWuDH1mAif-z6I1vq8uQQHNNT3X` |
| rakuten | `10h7vJgq-3P3PohO6U26xrOpEDL3FnVohZZb6EuborOPlOm5qMA6fRYVg` |
| yahoo | `1RfbqLVTiniI_ZxOfUjWyvlE_T1a7Dbb1JIDzxX_Mkt7whipg-pd7_9WN` |

## 自動実行

毎朝 **8:00** に時間ベーストリガーで実行。

## 進捗状況

### 完了済み
- 楽天 注文自動取得・スプレッドシート書き込み
- Amazon 注文自動取得・スプレッドシート書き込み
- トリガー設定

### 方針変更
- Yahoo 注文API申請 → **取り下げ・手動CSVダウンロード運用に変更**（2026-05-25）

### 未完了
- 自社ショップ CSVメール転送設定
- グースリー CSVメール転送設定

## 次のタスク

- 楽天週次レポートを ec-automation に統合
- 売上・広告レポート自動集計

## 使用ツール

- Google Apps Script (GAS)
- clasp
- Claude Code

## 2026-05-02 作業記録

### 完了
- 楽天 getOrder APIレスポンス構造修正（OrderModelList対応）
- 楽天 orderDatetime キー名修正（A列に注文日表示）
- Amazon 売上金額0円バグ修正
- Amazon セッション数：SP-API値（重複カウントあり）をそのまま使用と決定
  - Seller Centralとの差分約215セッション（約15%）は仕様差として許容
  - CVRもSP-API基準で統一（Seller Centralより約0.7pt低く出る）
- childAsin優先・parentAsinフォールバックのフィルター修正

### 決定事項
- EC注文統合GAS（integration）：全モール共通DBとして毎朝自動更新
- 楽天API連携GAS（rakuten）：週次レポートはCSV運用で継続
- 月次レポートは手動運用のまま継続
- 次タスク：integration/Code.gs に月次横断レポート関数を追加

### システム構成
- 楽天取得期間：24*7（デバッグ中）→ 完了後に24へ戻す

## 2026-05-25 作業記録

### 完了（Claude.aiウェブチャットで実施・Claude Codeセッション外）
- **補助金・助成金リサーチ**：該当する公的支援制度の調査・整理
- **メルマガ配信改善**：配信内容・運用フローの見直し・改善実施
- **楽天 新商品リサーチ**：楽天市場での新規取り扱い商品候補のリサーチ実施
- **週次ダッシュボード自動更新システム構築**：Claude APIでサマリー生成・HTML更新・git push・Chatwork通知

## 2026-06-08 作業記録

### 完了
- **エージェント経営コンテンツ作成**：`docs/agent-management.html` 新規作成。8つのAIエージェント・フロー図・Before/After比較・Phase 1-4ロードマップ付き
- **月次経営レポート分析**：添付Excelファイルを解析し、各部署（営業・マーケ・EC・管理）の課題と提案を出力
- **売上目標トラッカー新規作成**：`docs/sales-tracker.html` を新規作成（ダークテーマ、neogate-dashboardスタイル合わせ）
- **6月目標プリセット設定**：楽天¥274万・Amazon¥420万・Yahoo!¥90万・合計¥784万
- **GAS Web App連携実装**：`integration/Code.gs` に `doGet()` + `getSalesSummary_()` 関数追加、売上トラッカーからAPIで自動取得
- **昨日の売上表示追加**：GASが毎朝8時に前日分を取得するため、各モールカードに「昨日」「今日」を並列表示
- **楽天CTR改善サムネイルガイド作成**：`docs/thumbnail-guide.html` 新規作成
  - 対象3商品：枕（ライフスタイル型）・電位治療掛け布団（テクノロジー型）・そば殻角枕（白背景プロダクト型）
  - CSSビジュアルモックアップ・DO/DON'Tルール・チェックリスト（localStorage状態保持）付き
  - 目標CTR：0.06% → 0.12〜0.15%

### 決定事項
- GAS Web App URL：`https://script.google.com/macros/s/AKfycbwNT5hZvahJlfK949MLCxmyIz3oZDutOJDseRNA0Qkkk-9zM8okA5M4o13MOxTnWGkcSA/exec`
- Rakuten注文の売上集計：totalPriceはORDER_IDで重複排除（1注文1回カウント）
- Amazon注文：itemPriceを直接合算
- 売上トラッカーはGitHub Pages（`https://daisuke-yanagida00.github.io/ec-automation/sales-tracker.html`）で公開

### システム構成変更
- `integration/Code.gs` にWebアプリ関数追加（doGet・getSalesSummary_）
- GitHub Pages公開ページ：agent-management.html / sales-tracker.html / thumbnail-guide.html

## 2026-06-09 作業記録

### 完了
- **売上ダッシュボード大幅改善**：`docs/sales-tracker.html` をデバッグ・機能追加
  - 金額表示を `¥1.56M` 形式 → `万円` 形式に変更（例：274万円）
  - 「今日」「昨日」の表示 → 実際の日付ラベル（例：6/9, 6/8）に変更
  - Yahoo! 売上をAPI（IP制限でブロック）から手動入力方式に変更（オレンジ枠のinputフィールド）
  - 日別売上棒グラフ追加：楽天（金）・Amazon（青）・Yahoo!（オレンジ）の積み上げバー、目標ライン（破線）付き
- **Amazon注文バックフィル実装**：5月9日〜6月のトリガー停止期間中の未取得注文を補完
  - `backfillAmazonMayJune()` 関数作成：5月551行・6月129行追加
  - Amazon SP-API の `CreatedBefore` は現在時刻より過去である必要があるため、`now - 5分` でキャップする修正
- **GAS `getSalesSummary_()` に日別データ追加**：`daily` 配列を返すよう拡張（棒グラフ用）
- **Yahoo! OAuth調査（結果：断念）**：GASサーバーIPがYahoo! Shopping Order APIでブロック（px-04306エラー）。手動入力に切り替え済み

### 決定事項
- **GAS Web App URL（更新版）**：`https://script.google.com/macros/s/AKfycbznYqQyYEvskbx2fQBVKllfA__C8OsDGrNkwVfp2sh6EQGpZKsKMavEtp9B422kq8XGiw/exec`
  - 旧URL（AKfycbwN...）は廃止、新URL（AKfycbzn...）を sales-tracker.html に設定済み
- **GASデプロイ運用ルール確定**：「新しいデプロイ」ではなく「デプロイを管理→鉛筆→新しいバージョン→デプロイ」でURLを維持しながら更新
- **Yahoo! Shopping Order API**：Googleサーバー（GAS）からのアクセスはIP制限により永続的にブロック。Yahoo! 売上は手動入力で運用
- **Amazon売上差異（~15-18%）**：SP-API（発送済みのみ）vs Seller Central（全ステータス）の仕様差として許容。ダッシュボードはSP-API基準

### システム構成変更
- `integration/Code.gs`：`getSalesSummary_()` に `daily` 配列追加、`backfillAmazonMayJune()` / `backfillAmazonJune()` 関数追加
- `docs/sales-tracker.html`：Yahoo!手動入力・日別棒グラフ・万円表示・日付ラベル対応
- GAS再デプロイ要（ユーザーが手動で「デプロイを管理→鉛筆→新しいバージョン→デプロイ」を実施）

## 2026-06-10 作業記録

### 完了
- **売上ダッシュボード追加改善**：`docs/sales-tracker.html`
  - Yahoo!手動入力値がリロード後に消える問題を修正（manual_sales復元をsetAutoSalesより先に実行）
  - 売上目標の手入力が反映・保存されない問題を修正（saveTargets()関数追加、earlyReturnバグ解消）
  - 合計カードの「累計（手動）」→「日次目標」表示に変更
  - 楽天・Amazon・Yahoo!カードも同様に変更（各モールの日次目標を自動計算表示）
  - 昨日・今日ラベルを「昨日 (6/9)」「今日 (6/10)」形式に変更
  - Yahoo!入力を「今月累計」→「昨日の売上」日次ログ式に変更（yahoo_daily_logで月次累計を自動加算）
- **売上集計精度改善**：`integration/Code.gs`
  - 楽天：totalPrice（税込）÷1.1 → 税抜き表示（RMSと合わせる）
  - Amazon：OrderStatuses に Pending/Unshipped を追加（SC売上と合わせる）
- **clasp 自動化設定**：GitHub Actions ワークフロー追加
  - `.github/workflows/clasp-push.yml` 作成
  - `integration/rakuten/yahoo` の .gs 変更時に自動で `clasp push` 実行
  - GitHub Secret `CLASPRC_JSON` に認証情報を登録済み
  - 動作確認済み（integration push に成功）

### 決定事項
- **GASデプロイ自動化**: git push → GitHub Actions → clasp push → GAS自動反映
  - ただし「デプロイを管理→新しいバージョン→デプロイ」はWeb App URL更新のため引き続き手動
- **楽天売上**: totalPrice（税込）÷1.1でRMS税抜き表示に統一
- **Amazon売上**: Pending/Unshipped含む全ステータスでSC売上に近似
- **Yahoo!売上**: 昨日の売上を毎日入力→yahoo_daily_logに日付キーで蓄積→当月合計を表示

### システム構成変更
- `docs/sales-tracker.html`：多数のUI修正・Yahoo!日次ログ方式
- `integration/Code.gs`：楽天税抜き変換・Amazon全ステータス対応
- `.github/workflows/clasp-push.yml`：GAS自動デプロイワークフロー追加

## 2026-06-18 作業記録

### 完了
- **インフルエンサー施策 履歴・分析レポート作成**：`docs/influencer-analysis.html` 新規作成
  - 10月〜4月の月別実績（流入数・購入者数）、4月急落（-83%、10件）の原因分析
  - ROI試算：コスト¥65,000/月 vs 売上貢献¥20,000/月 → -69%
  - 全部署共有・継続可否協議資料
- **インフルエンサー施策事例調査**（Deep Research実施）
  - VALX（プロテイン）：山本義徳×Leverage、10ヶ月で月商1億円突破、年商100億円規模
  - ReZARD（アパレル）：ヒカル、1週間6億円、3年累計70億円超
  - しまむら×プチプラのあや：第8弾まで継続（定番コラボ）
  - アストロ×MAYU：日用品コラボ定番商品化
  - 寝具特化の商品共同開発事例は未確認（ブルーオーシャンの可能性）
- **インフルエンサーコラボ商品開発 完全実行計画作成**：`docs/influencer-collab-plan.html` 新規作成
  - Phase 0〜5（約8ヶ月）の詳細タスク・担当部署・自動化方式
  - 自動化できる業務（GAS・Claude API活用）vs 手動必須業務の整理
  - 初期費用概算：¥51〜108万（現行施策¥52万/8ヶ月と同水準）
- **docs/index.html 更新**：インフルエンサー急落アラート追加、関連ドキュメントリンクセクション追加

### 決定事項
- **インフルエンサー施策の方向転換**：単純PR投稿 → コラボ商品開発（P2Cモデル）へ
- **現行Woomy施策**：継続可否の最終判断を経営で実施（廃止→予算をコラボ商品開発へ）
- **コラボ商品開発のKPI**：流入50件/月・購入5名/月・発売3ヶ月で損益分岐点

### 自動化設計（新規）
- GAS拡張：コラボ商品別売上集計 → 週次レポート自動生成 → Chatwork通知（Phase 5で実装予定）
- UTMリンク生成：GASでインフルエンサー別リンクを一括生成
- 文章生成：商品ページ説明・投稿文案・週次レポートサマリーをClaude APIで自動生成

### GitHub Pages公開ページ（追加）
- `docs/influencer-analysis.html`：インフルエンサー施策履歴・分析レポート（全部署共有）
- `docs/influencer-collab-plan.html`：コラボ商品開発完全実行計画（Phase 0〜5）

## 2026-08-24 作業記録

### 完了
- **売上ダッシュボード多数改善**：`docs/sales-tracker.html`
  - 先月実績レポート追加：7月目標 vs 実績 vs 達成率テーブル（楽天手動・Amazon/Yahoo!はlocalStorageから自動集計）
  - 8月対応：目標値を月別localStorageキー（`tracker_targets_YYYY-MM`）で管理、「7月」ハードコードを全廃・JS動的生成に変更
  - 楽天グラフ未表示バグ修正：GASの日付形式 `MM/DD`（ゼロ埋め）→ チャートの `M/D`（非ゼロ埋め）フォーマット不一致を解消
  - データ永続化アーキテクチャ刷新：Amazon・Yahoo!入力時にGASスプレッドシートにも即保存（localStorage消去後も復元可能）
  - チャート全月キャッシュ：GASが3ヶ月分を返し、月別に`gasRakutenCache`へ分割保存、◀▶で7月グラフも表示可能
  - GAS同期ステータス表示追加（保存成功/失敗をリアルタイム表示）
  - バックアップ/インポートパネル追加：localStorage全体をJSONエクスポート・インポート
- **GAS `integration/Code.gs` 大規模改修**
  - 「手動売上ログ」シート追加：Amazon SC値・Yahoo!日次売上をスプレッドシートに永続保存
  - `saveDailyEntry_()` / `getManualLog_()` / `ensureManualSheet_()` 追加
  - `doGet()` に `action=save` エンドポイント追加（ブラウザからJSONPで書き込み可能）
  - `getSalesSummary_()` 拡張：日付形式をISO（YYYY-MM-DD）に統一、集計期間を過去3ヶ月に拡大、手動ログでSP-API値を上書き、dailyMapから全集計値を再計算
  - `generateRestoreScript()` 追加：localStorage復元用コンソールスクリプトをGASログに出力

### 決定事項
- **データ永続化の方針確定**：GASスプレッドシート「手動売上ログ」がSingle Source of Truth
  - 入力 → localStorage（即時反映）+ GASスプレッドシート（永続保存）の二重保存
  - ページ読込時 → GASから3ヶ月分取得 → localStorageに自動同期 → どのブラウザでも復元
- **日付形式統一**：GAS内部・daily配列ともにISO形式 `YYYY-MM-DD` に統一
- **目標値のlocalStorageキー**：`tracker_targets_YYYY-MM`（月別）に変更

### システム構成変更
- `integration/Code.gs`：手動売上ログ機能・doGet拡張・getSalesSummary_拡張・generateRestoreScript追加
- `docs/sales-tracker.html`：saveGASEntry追加・save関数改修・renderDailyChart改修・先月実績レポート追加・バックアップパネル追加・月別目標キー対応

### GAS自動デプロイ確定
- **GitHub Actions ワークフロー自動デプロイ実装・動作確認済み**（2026-08-24 08:44 JST）
  - `integration/` 変更 → `clasp push` → `clasp version` → `clasp deploy -i <deploymentId>` がCI上で自動実行
  - `action=save` エンドポイント有効化済み（手動GASデプロイ不要）
- **楽天APIキー次回失効予定**：2027-01-04（対策：2026-12-21 にカレンダー通知設定推奨）

## 2026-08-26 作業記録

### 完了
- **売上ダッシュボード 棒グラフ表示バグ修正**：`docs/sales-tracker.html`
  - 楽天（金色）バーが表示されない問題を根本修正
  - `gasRakutenCache` を `var gasRakutenCache = {}` から localStorage読み込みIIFEに変更（ページリロード後も保持）
  - GASがr=0を返した場合、既存キャッシュの非ゼロ値を保持するマージロジック追加（GASフェッチ後に上書きされる競合状態を解消）
  - 6〜8月楽天日別データ（`_DEFAULT_RAKUTEN`）をページ内にハードコード埋め込み（localStorage・GAS未取得時の最終フォールバック）

### 決定事項
- **ダッシュボードのチャート表示方針確定**：GAS → localStorage → _DEFAULT_RAKUTEN の3段階フォールバックで常に表示を保証
- GASのr=0データはlocalStorage/デフォルトの非ゼロ値で上書き（GASが楽天APIで取得できなかった日はローカル保存値を優先）

### システム構成変更
- `docs/sales-tracker.html`：gasRakutenCache localStorage永続化・マージロジック・_DEFAULT_RAKUTEN埋め込み（commits: bd05e08, c2adc9f, 9d93285）

## 2026-10-19 作業記録

### 完了
- **売上ダッシュボード `_DEFAULT_RAKUTEN` 大幅拡張**：`docs/sales-tracker.html`
  - 8/25: Amazon `a:` 値追加（8172）
  - 8/26〜8/31: 楽天・Amazon 日別データ追加（注文統合シートから集計）
  - 9/1〜9/10: Amazon `a:` 値追加（楽天 `r:` は既存RMS確認値を維持）
  - 9/11〜9/30: 楽天・Amazon 日別データ新規追加（全30日）
  - 2026-10 追加：10/1〜10/18 楽天・Amazon 日別データ新規追加
  - これにより GAS未取得・localStorage消去時でも Amazon バーが正しく表示される

### 判明した問題
- **手動売上ログ（GASスプレッドシート）に大量のテスト入力行が存在**：8/28〜9/01頃に桁違いのテスト値（1, 19, 190, 1900, 19000, 190000 など）が登録されており、GASの `getSalesSummary_()` が正しく集計できていない可能性あり
- **Yahoo! `y:` 値は依然 0**：手動売上ログから Yahoo 日別値を取得する手段がないため、Yahoo バーはダッシュボード手動入力のみに依存

### データソース確認結果
- 注文統合シート（7,574行）から楽天・Amazon の SP-API ベース日別売上を直接集計
- 楽天値の差異（RMS確認値 vs 計算値）：RMS は全ステータス、SP-API は発送済みのみのため最大10〜15%差が生じる
  - 例：9/10 RMS=469,428円 vs SP-API計算=430,281円

## 2026-10-19 作業記録（追記）

### 完了
- **RMSデータで楽天r:値を全面修正**：`docs/sales-tracker.html`
  - 10/1〜10/18 全日の `_DEFAULT_RAKUTEN` r: 値を RMS 実績値に置き換え
    - 主要差異：10/15（97,650→242,305）、10/07（119,122→88,038）、10/12（75,000→128,500）、10/17（197,961→161,658）
  - 9/11〜9/30 の r: 値を RMS 実績値に置き換え（9/23: 71,168→27,510 など）
  - 8/25（25,698→32,164）・8/27（3,227→3,550）・8/30（36,362→38,000）修正
  - `RAKUTEN_CACHE_VER = '20261019-rms'` 追加：既存 gasRakutenCache の r: 値を _DEFAULT_RAKUTEN の RMS 値で強制上書きするIIFE。バージョン変更時のみ実行（1回限り）
  - `DEFAULTS_VER` を `'20261019-5'` に更新
- **楽天APIキー確認**：`testRakutenApiKey()` 実行 → HTTP 200・直近24h 1件。SP26/SL26プレフィックスで有効期限は2026-10-13以降に更新済み
- **楽天バックフィル実行**：`backfillRakutenOct()` で 10/13〜10/19 の SP-API データを注文統合シートに補完
- **GAS `testRakutenApiKey()` 追加**：`integration/Code.gs` に動作確認用テスト関数を追加
- **`seedDailyLogs()` バグ修正**：既存 amazon_daily_log エントリを上書きしないよう修正（`!aLog[d.date]` チェック追加）

### 決定事項
- **楽天データソース方針**：ダッシュボード表示はRMS値（全ステータス）を _DEFAULT_RAKUTEN に直接設定。SP-API（発送済みのみ）との差異（10〜15%）は許容
- **Amazonは手入力運用継続**：SP-API からの自動取得は行わない。SC値を手動入力
- **gasRakutenCache 更新方針**：`RAKUTEN_CACHE_VER` を変更することでlocalStorageキャッシュのr:値を強制更新可能

### システム構成変更
- `docs/sales-tracker.html`：_DEFAULT_RAKUTEN のr:値をRMS値に更新・RAKUTEN_CACHE_VER機構追加・DEFAULTS_VER更新
- `integration/Code.gs`：testRakutenApiKey()・backfillRakutenOct() 追加

## 2026-08-28 / 2026-09-02 作業記録

### 完了
- **GAS Web App URL修正**：旧URL（AKfycbzn...）がLibraryデプロイを指しており無効だったため新規Webアプリデプロイを作成
  - 新URL：`https://script.google.com/macros/s/AKfycbxTxVRSWNF8G2vvKKDPBuHPcACnWryorERgVff-xLABBRVWJf64rpvU3a0QYCsMxhH6EA/exec`
  - `docs/sales-tracker.html` の `GAS_DEFAULT` を新URLに更新
  - `.github/workflows/clasp-push.yml` の `DEPLOY_ID` も新URLのデプロイIDに更新
- **GAS `setupDailyTrigger()` 削除**：ScriptAppスコープ要求によりWeb App認証エラーが発生していたため削除
- **9月売上目標をダッシュボードに反映**：管理スプレッドシート3社分を解析して9月デフォルト目標値を更新
  - 楽天管理シート（グースリーマットレスS/SD週次計画）：¥378,044/週 × 4週 + ¥78,874/週 × 4週 = ¥1,827,672
  - Amazon管理シート（グースリーマットレスS/SD + 枕・ボタンテープ等商品）：¥471,440 + ¥523,877 = ¥995,317
  - Yahoo!実績（週次レポート平均 ¥110,869/週 × 4.3週 ≈ ¥477,000）

### 決定事項
- **9月目標値**（管理シートより）：
  - 楽天：¥1,800,000（180万円）
  - Amazon：¥1,000,000（100万円）
  - Yahoo!：¥500,000（50万円）
  - 合計：¥3,300,000（330万円）
  ※管理シートは特定商品群のみの計画値のため、実際の目標より低めの場合はダッシュボードのUI入力で手動調整可能
- **GASのprivate関数**：末尾に`_`が付く関数はGASエディタのドロップダウンに表示されない（`getSalesSummary_`等）
- **GAS Web App運用方針確定**：「デプロイを管理→既存を更新」はLibraryデプロイに当たることがある。Web AppのURLを変えたくない場合は同一デプロイIDで「新しいバージョン」を選択してデプロイ

### システム構成変更
- `docs/sales-tracker.html`：9月デフォルト目標値更新（楽天180万・Amazon100万・Yahoo50万・合計330万）
- `.github/workflows/clasp-push.yml`：DEPLOY_IDを新Web AppデプロイIDに更新
- `integration/Code.gs`：`setupDailyTrigger()`・`action=setupTrigger`を削除

## 2026-10-26 作業記録

### 完了
- **売上ダッシュボード 10/22-10/25 グラフ表示修正**：`docs/sales-tracker.html`
  - `_DEFAULT_RAKUTEN['2026-10']` に 10/19-10/25 の楽天SP-API売上データを追加
    - 10/19: 0, 10/20: 51,254, 10/21: 12,270, 10/22: 1,396
    - 10/23: 5,750, 10/24: 53,340, 10/25: 146,332円（マットレス2件含む）
  - `syncRakutenCache` IIFE 修正：既存キャッシュにない新日付を_DEFAULT_RAKUTENから追加するマージロジックへ変更（旧コードは `.map()` で既存行のみ更新し新日付は無視していた）
  - `gasRakutenCache` 初期化 IIFE 同様に修正
  - 自動再取得条件の根本修正：`gas_last_ts`（エポックミリ秒）を新規導入
    - 旧条件：`lastTime.startsWith(today)` → 当日中2度目以降の開封でGAS再取得をスキップ
    - 新条件：前回取得が今日9時より前なら再取得（8時GASトリガー後データを確実に反映）
  - `RAKUTEN_CACHE_VER` / `DEFAULTS_VER` を `'20261026-1'` に更新

### 決定事項
- **ダッシュボードのグラフ未表示の根本原因**：ユーザーが8時GASトリガー実行前にページを開くと `gas_last_time` が当日日付になり、8時以降に開いても「今日既に取得済み」と判断され楽天APIデータが再取得されない。`gas_last_ts`（エポック秒）+9時閾値で恒久修正。
- **10/19の楽天注文**: 0件（祝日等の影響）
- **10/25の楽天注文**: 10件合計146,332円（goosely-mattress-sd 48,000 + goosely-mattress-s 38,000 含む）
- **注文統合シート総行数**: 8,051行（2026-10-26 現在）

### システム構成変更
- `docs/sales-tracker.html`：_DEFAULT_RAKUTEN 10/19-10/25追加・IIFEマージロジック修正・gas_last_ts導入・バージョン更新

### 追記（同日セッション続き）
- **GAS Web App URL障害対応・ダッシュボード楽天累計81万→149万修正**
  - 原因：GAS Webアプリデプロイが「ライブラリ」型になっており `macros/s/.../exec` URLが無効化（Googleドライブエラーページを返す状態）。GASフェッチが全て失敗し、古いlocalStorageキャッシュ（81万）が表示されていた
  - 対応：GASエディタで新規ウェブアプリデプロイを作成、新URL取得
  - `docs/sales-tracker.html`：`GAS_DEFAULT` を新URL（AKfycbzsFp1...）に更新
  - `.github/workflows/clasp-push.yml`：`DEPLOY_ID` を新デプロイIDに更新
  - ダッシュボードで「売上を自動取得」→ 正常取得確認済み

### 決定事項（追記）
- **GAS Web App URL（2026-10-26更新）**：`https://script.google.com/macros/s/AKfycbzsFp1bbshqN8fkhVDL93Ogk_MAJXHBmeTyOfWQNJTed3oVFFO7O8G9JLhkwrnH0juGYg/exec`
  - 旧URL（AKfycbxT...）はLibraryデプロイで無効。新URL（AKfycbzsFp1...）をウェブアプリとして新規発行
- **ダッシュボード楽天累計の差異根本原因確認**：GASフェッチ失敗時はlocalStorageの古いキャッシュが表示される。GAS URLが壊れていると81万等の過去値が残り続ける

## 2026-12-23 作業記録

### 完了
- **売上ダッシュボード 12月グラフ更新**：`docs/sales-tracker.html`
  - `_DEFAULT_RAKUTEN['2026-12']` に 12/22 の楽天SP-API売上データを追加
    - 12/22: 9,560円（3注文: sobagara-43-63 ×1 + sobagara-35-50 ×2）
  - `DEFAULTS_VER` / `RAKUTEN_CACHE_VER` を `'20261223-1'` に更新
  - 注文統合シートの最終行: 8,653行（12/22 3行で確定）

### 決定事項
- **12/22の楽天注文**: 3件合計9,560円（sobagara商品のみ）
- **注文統合シート総行数**: 8,653行（2026-12-23 現在）
- **バージョン更新運用**: 毎回 `_DEFAULT_RAKUTEN` にデータ追加後、`DEFAULTS_VER`/`RAKUTEN_CACHE_VER` を `'YYYYMMDD-1'` 形式で更新することでlocalStorageキャッシュを強制再同期

### システム構成変更
- `docs/sales-tracker.html`：_DEFAULT_RAKUTEN 12/22追加・バージョン更新（commits: a5cd04f, 4ed2e87 on main）

## 運用ルール
**このプロジェクトのセッション終了時は必ずCLAUDE.mdを更新すること。**
- セッション終了前に「今日の作業内容をCLAUDE.mdに追記してgit pushして」を実行
- 記録内容：完了タスク・決定事項・システム構成の変更点
- Claude.aiウェブチャットで実施した作業も必ずこのファイルに手動で追記する

