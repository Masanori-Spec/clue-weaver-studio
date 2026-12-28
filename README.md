# ClueWeaver Studio — 実ブラウザ検証済み

[検証済みZIPを入手](ClueWeaverStudio-v0.1.0-dev.zip) · [SHA-256](ClueWeaverStudio-v0.1.0-dev.zip.sha256)

[English](README.en.md) · [MIT](LICENSE)

**描きたいドット絵を変えず、別解を排除する最少の開示マスを考える。** 白黒ノノグラムの制作・検証・書き出しを一つにしたローカルスタジオです。通常の行列ヒントだけで複数の答えが成立する場合、絵を変更せず作者が許可した黒/白のマスだけを追加givenとして与えます。最少追加数、次に開示コスト、同値時は行優先辞書順を厳密に選びます。追加given版は通常のノノグラムから区別します。

**正式検証済み成果物。** [GitHub Actions 実Chromium合格](https://github.com/Masanori-Spec/clue-weaver-studio/actions/runs/52303985842)（[合格job](https://github.com/Masanori-Spec/clue-weaver-studio/actions/runs/52303985842/job/161757590955)、commit dd363b25ea57fd8aae12756a130da787f4ceee63）。Chromium 151.0.7922.34、11受入ブロック、56画面幅/言語/経路・14 accessible name、実IndexedDB・競合復旧・実SVG消費・独立検証、外部通信試行0/送信0・page error 0。初回の単独SVG画面撮影timeoutは修正版で単独DOM判定を保持し、検証済SVGを通常HTMLにも表示して撮影する方式へ変更したもの。撮影画像の手動目視、物理端末、他ブラウザ、手動スクリーンリーダーは未確認。

配布物は合格した同一ZIP（ファイル名・同梱版表記は v0.1.0-dev のまま）を変更せず案内します。98,799 bytes、SHA-256 318f02b3eff584b6cfd23e3fb1c06c730b6508153822f1a5d19f6fa2262990e0、manifest 57件。ZIP内部の開発時点のREADME/証跡は当時の状態を保持し、実CI合格は本リポジトリREADMEと上記runで確認できます。ZIP/workflowの改名や再ビルドによる別成果物はありません。

## 起動

Python 3.10以上とブラウザ（Node 20以上はテスト用）。実行時依存、アカウント、API、外部素材/通信なし。

    python3 tools/serve.py

http://127.0.0.1:8769/ を開く。file:// は非対応、日本語既定、右上で英語切替。保存はブラウザプロファイルとorigin単位。

## 合成5×5 X図形の制作・配布手順

1. 概要から置換を明示して閉塞デモを読み込む。通常版は各行列のヒントに従う異なる解が成立するため曖昧。追加最大3の予算では成立しない。
2. 基準版比較で初期モデルを保存。原画・開示制約で操作を切り替え、黒白反転、開示候補（コスト0–100）、必須given、開示禁止（他全マス）を編集。原画は任意の自作2–12幅/高さの白黒0/1行から置換可能。原画置換時は既存開示方針を明示解除。矢印キーでマス移動。開示候補は12マス上限。
3. デモの原画・候補はそのままに、追加上限を5に設定（コスト上限20）。最小開示計画で1,001集合を列挙。最適解は四隅 R1C1/R1C5/R5C1/R5C5、追加4、コスト15。3開示以下では成立しない。全先行候補を排除する具体的別解と、選んだ4マスで原画が唯一の解になることを独立検証。原画不変で、明示の適用理由と確認後に適用。
4. プレイ試験では確定givenのみ初期表示、未定→黒→白→未定で記入。行列ヒント一致で完成判定。記入途中に原画との一致を直接表示しない。行/列内で可能な全配置から確定した一マスのみ示す論理hint（矛盾・保留は変更しない）。この例では21未確定マスが行列伝播で確定します。人間の難易度評価とは別。
5. レビュー・書き出しで「原画・開示制約」「唯一解・最少性の範囲」「問題面・解答分離」3レビューに理由を付けると、現モデルに対する証明とレビューが一致した時だけ配布可。
6. **問題SVG/問題JSON**は行列ヒント・明示givenのみ。黒givenは黒い内側四角、白givenはX印、残りは空欄。**解答SVGと診断/レビュー済証跡（原画/別解を含む）は非公開の制作者用**として明示分離。問題ヒントは当然解答を制約するため暗号化やチート防止ではありません。問題面のSVGは外部フォント不要の矩形数字。
7. 設定・保存・復元で全バックアップと直前の検証済snapshot、競合時の未保存版を保全。基準との原画/開示方針/ヒント/予算差分、監査を確認。モデル編集で適用とレビューがstale、厳密元モデル復帰で既存hashが一致すれば再結合。

## 技術と限定証明

- 行列ヒントは原画から連続黒マス長を計算。空行列は空リスト（出力上は0）。行内可能配置をビットマスクで列挙し、既知マスによって候補を絞って全候補一致マスを伝播。候補が複数なら最少候補行/列を分岐し、原画以外の具体的別解を探索。原画は必ず解。1別解発見で複数、枝全探索によってのみ唯一解と判定。探索上限はINCONCLUSIVE。
- 全許可候補の部分集合を追加数・指定開示コスト和・行優先セル番号の辞書順に並べる。ある別解と意図原画が異なる開示候補を少なくとも1つ含まないと別解は残る。既知の反例集合で先行候補を安全に除外し、残りのみ探索。最初に唯一解が証明されたものが明示候補・予算内最適。部分集合を全排除したときのみNO_FEASIBLE。探索予算切れはINCONCLUSIVE。
- 独立PythonはJSの行列反復探索を流用せず、行の全配置と列prefix集合の枝探索により選択候補の唯一解、全先行候補に対する反例、別解、開示対象/コストを検証。独立側も上限で止まり、未確認は未確認とする。JS全再構築は完全packet一致。Pythonは異なるアルゴリズムなのでJS固有の作業カウンタ・反例の発見順を同一計算と主張しない。
- 原画と開示方針のSHA、適用時完全モデルと証明、別の3レビューhashを保持。配布物は明示モデルのみに基づき、作者本人や実務の妥当性を保証しない。単独の問題JSONは format, width, height, rows, cols, givens のみ、SVGは固定タイトルと整数矩形のみ。Pythonが独立幾何から完全なSVG文字列を再構成し、答え/コメント/metadata挿入も拒否。独立PythonとJS両方の検証が可能。
- 現在+直前のsnapshotを単一IndexedDB readwrite txでSHAとともに保存、prior-hash競合で別タブ上書きを拒否。未保存のバックアップと再読込、メモリ処理への明示fallback。原画を含むためバックアップは非公開で保管。本製品は全過去版を保持するVCSではない。

## 実測と再現

- Node16テスト：全512の3×3原画の通常ヒント別解分類と独立のヒントbucket、10小盤面の全候補brute比較、閉塞/上限/原画保全、レビューstale/出力分離/改変拒否、日英7画面の仮想DOM・ラベルと保存競合。
- 独立Python：54合成packet（最適49・不成立5、診断37/レビュー済17）、7,740候補部分集合/117反例。最小開示の先行集合排除、一意解と公開ファイルの完全幾何、整合済hashを再計算しても解答置換拒否。固定時刻の合成出力を2度生成してbyte一致。
- 6×6合成対角：4096候補、最適5マス [0,7,14,21,28]、コスト0、32 solver探索・763反例スキップ、31反例。独立列prefix oracle一致、Node実測探索42ms、packet29ms、6,332B。入力/機器依存。探索上限のため任意盤面の完全計算を保証しない。
- 実Inkscape 1.4：合成X、白given、12の2桁ヒント含む3種類の問題/解答6SVGを実PNGにレンダリング。別Pillow矩形描画と153,488全RGBA画素が一致（証跡 (ZIP: ClueWeaverStudio/docs/evidence/native-render.json)）。画像描画系による一般保証ではない。
- ローカルHTTP17ファイル exact bytes・CSP/Referrer/DNS/Content-Type。上記実Chromiumで11ブロックすべて合格。厳格CSP・日英切替、原画変更と候補上限、最少4開示の独立証明・適用、矛盾と21論理hint、3レビューと実問題SVG/JSON・解答分離、独立SVG消費（問題161矩形、解答166矩形、幅182）、stale、実IndexedDB復元/競合、320/390/768/1440幅×7画面×2言語の56検証（ルートoverflow非隠蔽、内容幅一致）、14 accessible-name views、4096実browser packetを独立照合。実browser探索18ms・packet11ms、6,332B（合成特定例、速度保証なし）、外部試行/外部送信/page errorsすべて0。

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/reviewed-packet.json
    python3 tools/check_http.py

任意の実レンダー再検証（既存Inkscape、Pillowを導入済みの場合のみ）：

    python3 tools/native_render.py

実ブラウザ（既にインストール済公式実行ファイルを指定）：

    CLUEWEAVER_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/clueweaver-browser

[公式無料標準CI](.github/workflows/browser-ci.yml)は公開repoのみ、Ubuntu24.04、contents:read、20分timeout、cache/artifact upload/有料runnerなし。開発ZIP完全SHA・manifest・root/同梱workflow一致後に実行。上記runにて実ブラウザ受入合格。

## 制約

合成・非個人・非機密の白黒絵のみ（外部・版権素材を同梱しない）。幅/高さ2–12、開示候補12、全部分集合最大4096、追加コスト0–100/マス、上限予算1200、JS探索50,000ノード・5,000,000の決定的作業カウンタ、監査3000件、backup4MiB、packet8MiB。色付きノノグラム、画像取込・任意SVG実行、手描き品質、全ての標準パズル形式、難易度推測、実印刷用寸法保証、競技不正支援は対象外。不可のときは予算・候補を作者が見直す。固定givenも開示され、最少化対象は追加givenだけ。任意盤面への最適化や既存製品の新規性、需要を保証しない。保存は消去や容量不足で失われ得る。SHAは内容整合性であり署名/暗号化ではない。

一次資料・既存差分 (ZIP: ClueWeaverStudio/docs/PRIMARY-SOURCES.md) · アーキテクチャ (ZIP: ClueWeaverStudio/docs/ARCHITECTURE.md) · ブラウザ受入方法 (ZIP: ClueWeaverStudio/docs/CI-BROWSER-GATE.md) · 問題SVG (ZIP: ClueWeaverStudio/examples/puzzle.svg) · 問題JSON (ZIP: ClueWeaverStudio/examples/puzzle.json) · 制作者用証跡（解答含む） (ZIP: ClueWeaverStudio/examples/reviewed-packet.json)
