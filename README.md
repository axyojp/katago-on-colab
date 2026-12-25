# katago-on-colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/axyojp/katago-on-colab/blob/main/katago-on-colab.ipynb)

KataGo を Google Colaboratory で簡単に動かすためのノートブックです。

A notebook for easily running KataGo on Google Colaboratory.

![katago on colab](img/katago-on-colab.png)



## 日本語

### はじめに

KataGo を利用する際に GPU を利用したいことがあると思います。
GPU マシンを用意するのも、難しい設定を行うのも大変な場合があるため、Google Colaboratory で動作するようにしました。

単に動かすだけではなく、GUI で碁盤をクリックして操作できるようにしてあります。

### 事前設定

必ず Runtime の設定で GPU を選択してください。
L4 でも十分です。

### 使い方

基本的には上から下まで順番にセルを実行することで利用できます。

**0. 準備するもの**

- Google アカウント (Colab の利用に必要です)
- ブラウザだけで動きます。パソコンへのインストールは不要です

**1. ノートブックを開いて GPU を有効にする**

1. 上の「Open In Colab」バッジをクリックすると、このリポジトリのノートブック **`katago-on-colab.ipynb`** が Google Colab で開きます
2. メニューの「ランタイム」→「ランタイムのタイプを変更」→ ハードウェア アクセラレータで **GPU (L4 推奨)** を選択して保存

**2. セルを上から順に実行する**

セル (コードのかたまり) は、左端にある **再生ボタン (▶)** をクリックすると実行できます。
初回の実行時に「警告: このノートブックは Google が作成したものではありません」と表示されたら、**「このまま実行」** を選んでください (このリポジトリのコードを実行して良いかの確認です)。

| セル | 内容 |
|---|---|
| KataGo Configuration | KataGo 本体とモデルの URL 設定。**既定のままで OK** |
| モデルの選択 (任意) | 最新のネットワーク一覧をドロップダウンから選択。スキップ可 |
| 1. インストール | 依存ライブラリ・KataGo 本体・モデルのダウンロード (数分かかります) |
| 2. 設定ファイルの作成 | gtp.cfg を作成。そのまま実行 |
| 3. ベンチマーク (任意) | 動作確認。スキップ可 |
| 4. 設定の自動調整 (任意) | 最適なスレッド数とバッチサイズを計測。表示された推奨値を 2 の `numSearchThreads` と `nnMaxBatchSize` に反映して再実行 |
| 5. 実行 | KataGo を起動して GUI を表示 |
| 棋譜解析の準備 (任意) | 棋譜 (SGF) を 1 局まとめて解析する関数を用意。実行しただけでは解析は始まりません |
| 棋譜を解析する (任意) | SGF を選んで解析し、全手の勝率・目数差・候補手を文字で表示 |
| 6. 終了処理 | 使い終わったら実行してプロセスを掃除 |

**3. GUI の使い方**

- **着手**: 碁盤をクリック (黒白交互)。**UNDO** で一手戻し、**PASS** でパス
- **手順の移動**: **« 10** で10手戻し、**10 »** で戻した手を10手まで進め直せます。戻した局面で別の手を打つと、それ以降の手順は破棄されます
- **着手番号**: **SHOW NUMBERS** で盤上の石に何手目かを表示します (最終手は赤)。**HIDE NUMBERS** で非表示に戻ります
- **棋譜の保存・読み込み**: **SAVE SGF** でここまでの棋譜を SGF ファイルとしてダウンロード。**LOAD SGF** で手持ちの SGF ファイルを読み込んで、その続きから検討できます
- **スクリーンショットの読み込み**: **LOAD IMAGE** で碁盤のスクショ (幽玄の間など) を読み込めます。石の上に手順番号が表示されていて 1 手目から欠けなく読めれば手順ごと、途中で石が取られている・番号が無いときは盤面だけを取り込みます (盤面だけのときは UNDO で戻れません。次の手番が分からなければ確認ダイアログが出ます)。19 路のみ対応
- **新規対局**: **NEW GAME** で盤面を初期化して最初から打ち直せます (間違って消さないよう確認ダイアログが出ます)
- **候補手**: 盤上の色付き丸が候補手 (赤いほど有力、数字は手番側の勝率)。右のリストには勝率と探索数 (visits) が表示されます
- **常時解析**: 盤面を表示している間、裏で解析が回り続けます。見ているだけで候補手・勝率がどんどん深まり、現局面の総探索数は「N visits」表示で確認できます
- **GPU 表示**: 情報パネル下部に GPU の種類と使用率。使用率が緑 (30%以上) なら解析が正常に働いています
- **勝率バー**: 白地に黒い部分が黒の勝率です

**4. 棋譜 (SGF) を 1 局まとめて解析する (任意)**

1 局ぶんの棋譜を渡すと、全手の勝率・目数差・損した目数・候補手を文字で出します。盤面 GUI とは別の KataGo (解析エンジン) が動くので、「5. 実行」を飛ばして「1. インストール」の後すぐに使うこともできます。

1. 「棋譜解析の準備」セルを実行します (1 回だけ)
2. 「棋譜を解析する」セルを実行し、表示されたボタンから SGF ファイルを選びます。`SGF_FILE` に Colab 上のファイルのパスを書いておくこともできます (盤面 GUI の LOAD SGF で読んだ棋譜は `./logs/imported.sgf`)
3. 終わると「損が大きい手」の一覧と全手の表が表示され、同じ内容が `./logs/kaiseki_*.txt` に保存されます。`DOWNLOAD` にチェックを入れておくと、そのファイルをダウンロードします

- **結果の見方**: 勝率は常に黒の勝率、`B+3.5` は黒が 3.5 目リード (`W+` は白リード)。「損」はその手で打った側が失った目数、「候補」はその手を打つ前の局面での有力な手で、`*` が実際に打った手です
- **読みの量**: `VISITS` (既定 500) が 1 局面あたりの読みの量です。増やすほど正確になり、時間がかかります
- **盤面 GUI との関係**: 解析を始めると、GPU を取り合わないように盤面 GUI の常時解析が止まります。盤面で手を進めるか戻すと再開します。盤面 GUI の勝率は一番有力な候補手の勝率なので、この表の勝率 (局面全体の勝率) と数 % ずれることがあります
- **速さの調整**: 「棋譜解析の準備」セルの `KG_POSITIONS` (同時に解析する局面数)・`KG_THREADS` (1 局面あたりのスレッド数)・`KG_BATCH` (バッチサイズ) を変えて実行し直すと、次の解析から反映されます

セルを使わずに、関数を直接呼ぶこともできます (別のセルや、Colab MCP の `execute_code` から)。

| 関数 | 内容 |
|---|---|
| `kg_start(棋譜, visits=500)` | 解析を裏で始めてすぐ戻ります。棋譜は SGF の文字列かファイルのパス。`moves=(40, 60)` でその手数だけ、`komi=6.5` / `rules="japanese"` で棋譜の値を上書き |
| `kg_status(wait=0)` | 進み具合を表示します。`wait=60` なら終わるまで最大 60 秒待ちます |
| `kg_result(first=1, last=None, cands=3)` | 結果を表示します。途中でも、そこまでの分を表示します |
| `kg_stop(quit=False)` | 解析を中止します。`quit=True` なら解析エンジンも終了して GPU メモリを空けます |

**5. 終わったら**

「6. 終了処理」セルを実行し、Colab の「ランタイム」→「ランタイムを接続解除して削除」を実行してください (接続中はコンピューティングユニットを消費し続けます)。

### トラブルシューティング

**`error while loading shared libraries: libcublas.so.12` などのエラーで起動しない**

Colab の環境は 2026-10 時点で CUDA 13 に更新されており、CUDA 12 向けの KataGo (v1.16.4 以前の既定設定) は動きません。
保存しておいた古いコピーではなく、上の「Open In Colab」バッジから最新のノートブックを開き直してください。`KATAGO_RELEASE_URL` を自分で変更している場合は、ファイル名に `cuda13` を含むビルドを選んでください。

**最新のモデル (`tf3-` で始まるもの) を選ぶと `This neural net requires a newer KataGo version` と表示されて起動しない**

2026-08 以降の最新モデルはトランスフォーマー型で、KataGo **v1.17.0 以降**でないと読み込めません。`KATAGO_RELEASE_URL` を古いバージョンにしている場合は、最新版に戻してください。

**`nvidia-smi: command not found` と表示される / 極端に遅い**

GPU ランタイムに接続されていません。「ランタイム」→「ランタイムのタイプを変更」で GPU を選び直してください (「使い方」の 1. を参照)。

**「5. 実行」セルが `RuntimeError` で止まる**

エラーメッセージに、KataGo が出力したエラー (stderr の末尾) が表示されます。上の各項目と照らし合わせてください。
もっと前からの経緯を見たい場合は、表示されたログファイル (`./logs/katago_*.log`) を左のファイル一覧から開いてください。KataGo の stderr は `STDERR |` 付きで記録されています。
「180 秒以内に応答しませんでした」と表示される場合は、モデルの読み込みに時間がかかりすぎています。GPU ランタイムかどうかを確認してください。

**GPU (T4 / A100 など) やモデルを変えた**

`gtp.cfg` の `numSearchThreads` と `nnMaxBatchSize` は L4 + 既定モデルでの計測値です。「4. 設定の自動調整」の推奨値に合わせて変更してください (`nnMaxBatchSize` の推奨値も表示されます)。

なお T4 では既定値のままでもほぼ最速でした (2026-10 計測。L4 の約 4 割の速度)。

### 開発について

* あくまで検討で使えるツールとして作っているため、シンプルな機能しか実装していません。
* Vibe Coding が世の中に浸透したおかげで作ることができました。
* Colab の制約や便利な機能をうまく組み合わせる必要があり、試行錯誤を一緒にしてくれる AI がとても役に立ちました。
* 今回は Gemini や Antigravity、Claude Code を使って開発を行ってます。
* KataGo の設定はあまり詳しくないので改善があれば教えてください。
* 機能要望はベストエフォートで対応します。

### 謝辞

本プロジェクトは、David J. Wu 氏によって開発された素晴らしい囲碁 AI である KataGo を利用しています。著者に深く敬意を表します。
また、KataGo が MIT ライセンスで公開されていることに倣い、本プロジェクトも MIT ライセンスを採用しています。



---



## English

### Introduction

Run KataGo on Google Colaboratory with ease.
This project was created to help those who want to use KataGo with a GPU without the hassle of setting up a GPU machine or complex configurations.

It allows you not only to run KataGo but also to interact with it via a GUI where you can click on the Go board.

### Prerequisites

Please ensure you select **GPU** in the Runtime settings.
An L4 GPU is sufficient.

### Usage

Basically, you can use it by executing the cells in order from top to bottom.

**0. What you need**

- A Google account (required to use Colab)
- Everything runs in your browser — no installation needed on your computer

**1. Open the notebook and enable the GPU**

1. Click the "Open In Colab" badge above; it opens this repository's notebook **`katago-on-colab.ipynb`** in Google Colab
2. Go to "Runtime" → "Change runtime type" → select **GPU (L4 recommended)** as the hardware accelerator and save

**2. Run the cells from top to bottom**

You can run each cell (block of code) by clicking the **play button (▶)** on its left edge.
On the first run you may see "Warning: This notebook was not authored by Google" — choose **"Run anyway"** (it is just asking whether you trust the code in this repository).

| Cell | Description |
|---|---|
| KataGo Configuration | URLs for the KataGo release and the model. **Defaults are fine** |
| Select Model (optional) | Pick one of the latest networks from a dropdown. Can be skipped |
| 1. Installation | Downloads dependencies, KataGo, and the model (takes a few minutes) |
| 2. Create Config | Writes gtp.cfg. Just run it |
| 3. Benchmark (optional) | Sanity check. Can be skipped |
| 4. Auto-tune (optional) | Measures the optimal thread count and batch size. Apply the suggested values to `numSearchThreads` and `nnMaxBatchSize` in step 2 and rerun it |
| 5. Execution | Starts KataGo and shows the GUI |
| SGF Analysis: Setup (optional) | Defines the functions that analyze a whole game record (SGF). Running it does not start an analysis |
| Analyze SGF (optional) | Pick an SGF and get the win rate, score lead and candidate moves for every move as text |
| 6. Cleanup | Run when you are done to terminate the engine |

**3. Using the GUI**

- **Playing moves**: Click the board (Black and White alternate). **UNDO** takes back a move, **PASS** passes
- **Moving through the game**: **« 10** takes back ten moves, and **10 »** replays up to ten of the moves you took back. Playing a different move from an earlier position discards the moves after it
- **Move numbers**: **SHOW NUMBERS** shows the move number on each stone (the last move in red). **HIDE NUMBERS** hides them again
- **Saving/loading games**: **SAVE SGF** downloads the game so far as an SGF file. **LOAD SGF** loads one of your SGF files so you can continue studying from that position
- **Loading screenshots**: **LOAD IMAGE** reads a screenshot of a board (e.g. from Yugen no Ma). If move numbers are shown on the stones and all of them from move 1 can be read, the whole game is loaded; if stones were captured along the way or there are no numbers, only the position is loaded (UNDO is not available then, and a dialog asks whose turn it is if it can't be determined). 19x19 only
- **New game**: **NEW GAME** clears the board so you can start over (a confirmation dialog prevents accidental clicks)
- **Candidate moves**: Colored circles on the board are candidates (redder = stronger, the number is the side-to-move win rate). The list on the right shows win rates and visit counts
- **Continuous analysis**: While the board is displayed, the engine keeps analyzing in the background. Candidates and win rates keep deepening as you watch; the total visit count is shown as "N visits"
- **GPU indicator**: The bottom of the info panel shows the GPU model and utilization. Green utilization (30%+) means the analysis is working properly
- **Win rate bar**: The black portion of the bar is Black's win rate

**4. Analyzing a whole game record (SGF) (optional)**

Give it one game record and it prints the win rate, score lead, points lost and candidate moves for every move as text. It runs a separate KataGo (the analysis engine), so you can also skip "5. Execution" and use it right after "1. Installation".

1. Run the "SGF Analysis: Setup" cell (once)
2. Run the "Analyze SGF" cell and pick an SGF file with the button that appears. You can also put the path of a file on Colab in `SGF_FILE` (a game loaded with LOAD SGF in the board GUI is at `./logs/imported.sgf`)
3. When it finishes, it shows the list of the biggest mistakes and a table of all moves, and saves the same text to `./logs/kaiseki_*.txt`. Check `DOWNLOAD` to download that file

- **Reading the result**: The win rate is always Black's. `B+3.5` means Black leads by 3.5 points (`W+` means White leads). 損 is the points lost by the player who made that move, and 候補 lists the strongest moves in the position before it; `*` marks the move actually played. The output text is in Japanese
- **Search depth**: `VISITS` (default 500) is the amount of search per position. More is more accurate and slower
- **With the board GUI**: Starting an analysis stops the continuous analysis of the board GUI so the two do not compete for the GPU. It resumes when you play or take back a move on the board. The board GUI shows the win rate of its best candidate move, so it can differ by a few percent from the win rate in this table (the win rate of the position as a whole)
- **Tuning the speed**: Change `KG_POSITIONS` (positions analyzed at once), `KG_THREADS` (threads per position) and `KG_BATCH` (batch size) in the "SGF Analysis: Setup" cell and run it again; the next analysis uses them

You can also call the functions directly, from another cell or from `execute_code` of the Colab MCP.

| Function | Description |
|---|---|
| `kg_start(sgf, visits=500)` | Starts the analysis in the background and returns at once. `sgf` is SGF text or a file path. `moves=(40, 60)` analyzes only those moves; `komi=6.5` / `rules="japanese"` override the values in the SGF |
| `kg_status(wait=0)` | Prints the progress. `wait=60` waits up to 60 seconds for it to finish |
| `kg_result(first=1, last=None, cands=3)` | Prints the result. While it is still running, prints what is done so far |
| `kg_stop(quit=False)` | Stops the analysis. `quit=True` also quits the analysis engine and frees its GPU memory |

**5. When you are done**

Run the "6. Cleanup" cell, then use "Runtime" → "Disconnect and delete runtime" (a connected runtime keeps consuming compute units).

### Troubleshooting

**KataGo fails to start with `error while loading shared libraries: libcublas.so.12` or a similar error**

As of 2026-10, Colab has been updated to CUDA 13, and CUDA 12 builds of KataGo (the default up to v1.16.4) no longer run.
Reopen the latest notebook from the "Open In Colab" badge above instead of an old saved copy. If you changed `KATAGO_RELEASE_URL` yourself, pick a build with `cuda13` in its file name.

**KataGo fails to start with `This neural net requires a newer KataGo version` when using the latest models (names starting with `tf3-`)**

The latest models since 2026-08 are transformers and require KataGo **v1.17.0 or later**. If you set `KATAGO_RELEASE_URL` to an older version, switch back to the latest one.

**`nvidia-smi: command not found` is shown / it is extremely slow**

You are not connected to a GPU runtime. Select a GPU again via "Runtime" → "Change runtime type" (see step 1 of "Usage").

**The "5. Execution" cell stops with a `RuntimeError`**

The error message includes the error output from KataGo (the end of its stderr). Compare it with the items above.
For the full history, open the displayed log file (`./logs/katago_*.log`) from the file browser on the left. KataGo's stderr is recorded with a `STDERR |` prefix.
If it says KataGo did not respond within 180 seconds (`180 秒以内に応答しませんでした`), loading the model is taking too long. Check that you are on a GPU runtime.

**You changed the GPU (T4 / A100, etc.) or the model**

`numSearchThreads` and `nnMaxBatchSize` in `gtp.cfg` were measured on an L4 with the default model. Adjust them to the values suggested by "4. Auto-tune" (it also suggests an `nnMaxBatchSize`).

On a T4, the defaults were already close to the fastest setting (measured 2026-10; about 40% of the L4 speed).

### About Development

* Since this tool is intended for analysis, only simple features are implemented.
* This project was made possible thanks to the spread of Vibe Coding.
* Navigating Colab's constraints and features required trial and error, and the AI partner was extremely helpful.
* Development was conducted using Gemini, Antigravity, and Claude Code.
* I am not an expert on KataGo settings, so please let me know if there are any improvements.
* Feature requests will be handled on a best-effort basis.

### Acknowledgments

This project makes use of KataGo, an amazing Go AI developed by David J. Wu. We express our deepest respect to the author.
Following KataGo's release under the MIT License, this project also adopts the MIT License.
