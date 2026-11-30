> Latest translations / 翻訳の最新版: [0-LATEST-TRANSLATIONS.md](0-LATEST-TRANSLATIONS.md)

﻿# open-english

> **2026-11-30**: 本番(maid-cafe.tokyo)は [maid-cafe-tokyo](https://github.com/aon-co-jp/maid-cafe-tokyo) の `english/` から動いています。本番に関わる変更はそちらへ入れてください。 / Production (maid-cafe.tokyo) now runs from `english/` in [maid-cafe-tokyo](https://github.com/aon-co-jp/maid-cafe-tokyo); put production changes there.


> 📛 **改名のお知らせ**: このプロジェクトは **open-english → [maid-cafe-english](https://github.com/aon-co-jp/maid-cafe-english)** に改名・お引越ししました。旧名のこのリポジトリも**永久に残し**、リンク・リリース・自動更新はそのまま使えます(更新は新旧の両方で配布)。運用URLは、https://maid-cafe.tokyo  正し実際には、ご自分のPCやタブレットやスマホにダウンロードしてご利用下さいませ。お帰りなさいませ、ご主人様！
> ⚠️ **廃止のお知らせ(日本語)**: この `open-english` は**廃止**し、**[maid-cafe.tokyo](https://maid-cafe.tokyo/)** へ引っ越しました。
> 英会話・学習([maid-cafe-english](https://github.com/aon-co-jp/maid-cafe-english))と、データ分析([realdata.pro](https://realdata.pro/))を1つに混ぜた(ハイブリッドにした)サイトです。
> 今後の開発・不具合の報告・新しい版の配布は、すべて引っ越し先で行います。旧URL(`easy-web.tokyo/open-english/`・`realdata.pro/english/`)には、引っ越しの案内を表示しています。
> このリポジトリは、履歴の保存のために残します(過去の版の配布ファイルも Releases に残ります)。
>
> ⚠️ **Retired (English)**: `open-english` is **retired** and has **moved to [maid-cafe.tokyo](https://maid-cafe.tokyo/)**,
> a hybrid site that combines the English learning app ([maid-cafe-english](https://github.com/aon-co-jp/maid-cafe-english)) with the data analysis of [realdata.pro](https://realdata.pro/).
> All further development, bug reports and new releases happen at the new home. The old URLs (`easy-web.tokyo/open-english/` and `realdata.pro/english/`) show a "moved" notice.
> This repository is kept for its history (downloads of past versions also stay in Releases).

> 📛 **改名のお知らせ**: このプロジェクトは **open-english → [maid-cafe-english](https://github.com/aon-co-jp/maid-cafe-english)** に改名・お引越ししました。旧名のこのリポジトリも**永久に残し**、リンク・リリース・自動更新はそのまま使えます(更新は新旧の両方で配布)。
> 📛 **Renamed**: this project is now **[maid-cafe-english](https://github.com/aon-co-jp/maid-cafe-english)** (formerly open-english). This repository is kept permanently; links, releases and automatic updates keep working.
> **世界中の言語での告知 / Notice in 35+ languages → [RENAMED.md](RENAMED.md)**

*English*: [README-English.md](README-English.md) ·
*Other languages*: [中文](README-Chinese.md) · [한국어](README-Korean.md) ·
[Español](README-Spanish.md) · [Deutsch](README-German.md) · [Italiano](README-Italian.md) ·
[Français](README-French.md) · [Русский](README-Russian.md) ·
[Українська](README-Ukrainian.md) · [עברית](README-Hebrew.md) ·
[فارسی](README-Persian.md) · [العربية](README-Arabic.md)

> 📌 **最新の更新(2026-09-07): 「PC版を起動してご利用下さい」バナーを
> 共有デモ環境限定で追加**。ブラウザ版(VPS等の共有環境で
> `localhost`/`127.0.0.1`以外のホスト名からアクセスした場合)にのみ、
> 「🖥️ PC版を起動してご利用下さい。」という固定メッセージを表示する。
> ローカルPC版(既にインストール済みのサーバーへ`localhost`/
> `127.0.0.1`で接続している場合)では表示しない——PC版利用者自身に
> 「PC版を起動してください」と案内するのは無意味なため。実機ブラウザで
> `127.0.0.1`アクセス時にバナーが非表示になることを確認済み。
>
> 📌 **最新の更新(2026-09-01): aruaru-llmにModel Folding機能(実装は
> aruaru-llm/open-cuda側)**。ユーザー依頼「DeepSeekの折りたたみ理論
> (Model Folding)を実装してほしい」を受け日英2言語で調査した結果、
> **そのような技術は実在しないと判明した**(DeepSeekの実際の効率化
> 技術はMLA・FP8混合精度・DeepSeekMoE)。混同の元と考えられる無関係の
> ICLR 2025論文「Model Folding」(arXiv:2502.10216)の代わりに、より
> 実装・検証が現実的な代替手法を3段階で実装した——独立閾値方式
> (ShortGPT/Gromov et al.方式)・連続ブロック探索方式(Gromov et al.
> 論文本来のアルゴリズム)・線形アダプタ方式(SHIFT-LLM/SlimLLM着想の
> closed-form線形置換、勾配降下法は使わない)。実GPT-2重み(distilgpt2、
> 6層中5層除去という極端な予算)での実測: 独立閾値・ブロック探索の
> いずれも完全な劣化ループに陥ったが、線形アダプタ版は劣化ループを
> 回避し実在の英単語を使った出力を生成した(**完全な修正ではない**、
> 出力は依然として文法的に一貫した文章にはならない)。詳細・API仕様は
> [aruaru-llm/CLAUDE.md](https://github.com/aon-co-jp/aruaru-llm/blob/main/CLAUDE.md)・
> [aruaru-llm/README.md](https://github.com/aon-co-jp/aruaru-llm/blob/main/README.md)
> (API節)参照。このリポジトリ(open-english)側は`index.html`の
> 「⚙ Setup aruaru-llm」パネルへ日英併記の開示文を追記済み。
>
> 📌 **最新の更新(2026-08-29): AI音声認識(ASR)精度の抜本改善に着手**。
> 正本は [`docs/SPEECH_RECOGNITION_REDESIGN.md`](docs/SPEECH_RECOGNITION_REDESIGN.md)
> (英日・多言語で Google/GitHub 調査した結果と、open-english /
> open-directx / open-cuda / open-cpu / aruaru-llm の 5 リポジトリ連携での
> 改善設計)。**現状**: P1(クライアントのみ・新規依存ゼロ = BCP-47 言語
> 修正・n-best・LLM 訂正・語彙バイアス・翻訳ヘルパー)実装済み。
> P2-α(ブラウザ内 Whisper、transformers.js、実行段カスケード
> WebGPU→WebNN→WASM)実装済み。P2-β(`aruaru-llm` の
> `POST /v1/transcribe`、whisper.cpp)は API・`/v1/runtime` の `whisper` 段
> まで実装済みだが、`whisper-rs` の Windows/MSVC ビルド不能(既知の上流
> ブロッカー)により**次周に whisper.cpp プレビルド CLI のサブプロセス
> 起動方式へ差し替え予定**。2026-08-29 の多言語再調査で
> transformers.js の dtype 落とし穴(WebGPU + q8 デコーダは出力が壊れる →
> fp32 encoder + q4 decoder のハイブリッドへ修正済み)も反映。詳細・
> 次にすべきことは設計文書と [CLAUDE.md](CLAUDE.md) の 2026-08-29 HANDOFF
> 参照。
>
> 📌 **最新の更新(2026-08-27 続き4)**: 実機E2Eテストで、検索付き
> プロンプトに「質問の中にペルソナ全文と別の生成キューが入れ子になる」
> 品質バグを発見・修正。`Question: {生の発話}\nAnswer:`という意図通りの
> シンプルな構造で`aruaru-llm`へ送られることを、fetchインターセプトで
> 実際に確認済み。Google検索④vaultモードのキー漏れバグ・ステータス
> 誤表示バグの修正(GitHubトークン側にも同種の防御的修正を横展開)も
> 実施。詳細は[CLAUDE.md](CLAUDE.md)の2026-08-27(続き11〜13)エントリ
> 参照。
>
> 📌 **更新(2026-08-27 続き3)**: ログイン機能を2つのメール
> アドレス(email1必須+email2任意のバックアップ)対応へ拡張。同じ
> ワンタイムコードが両方へ送られ、どちらか一方で受け取れればログイン
> 可能(二段階認証ではなく、可用性向上のための予備アドレス)。既存の
> クライアントとの後方互換を維持(`email2`省略可)。`cargo build
> --release`成功、HTTPリクエストの受理・DOM要素の存在をブラウザで
> 確認済み(実SMTP送信のE2E検証はこの開発機にSMTP環境が無いため未実施)。
> 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-27(続き5)エントリ参照。
>
> 📌 **更新(2026-08-27 続き2)**: クロスオリジンiframeサンドボックス
> 保管庫(`vault.html`)を実装。GitHubトークンの復号・GitHub APIへの実際の
> fetch呼び出しをvault内だけで行い、本体(index.html)へはpush結果のURLの
> みを返す設計(平文トークンが本体のJSへ一切渡らないことを実機検証済み)。
> `sandbox="allow-scripts allow-same-origin allow-forms"`も設定したが、
> **同一オリジン配信の間はこの組み合わせがsandboxを実質的に無効化する
> 既知の落とし穴があり、真の分離は別オリジン配信でしか得られない**旨を
> 誇張せずUIに明記。今回は同一オリジンでの動作確認に留まり、実際の
> 別サブドメイン配信での検証は次回課題。詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-27(続き3)エントリ参照。
>
> 📌 **更新(2026-08-27 続き)**: Google検索APIキーにもGitHub連携と
> 同じ安全な受け渡し方式(①ファイル/②暗号化/③平文)を追加。一方AI
> プロバイダ(ChatGPT/DeepSeek/Gemini/Claude)のキーは、機能上サーバーへ
> 必ず平文送信される設計のため暗号化しても意味が無いと判断し、**見せかけ
> の対策を追加しないことを選択**(理由をUIに明記)。あわせて、
> 2026-08-26〜27の平文保存期間中に保存したGitHubトークンの失効・
> 再発行、およびVPS/レンタルサーバーのSSH鍵等を他の場所で平文保存して
> いた場合の破棄・再発行を推奨する案内を日英併記で追加。詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-27(続き)エントリ参照。
>
> 📌 **更新(2026-08-27)**: フリーランス開発コーナーのGitHub
> トークンの受け渡し方法を3種類に拡張(①ローカルファイルから読み込み
> ・保存しない〈推奨〉、②パスフレーズでAES-GCM暗号化してから保存
> 〈利便性との折衷、暗号化の限界も正直に開示〉、③平文保存〈非推奨・
> 旧来方式〉)。実機検証済み(暗号化ラウンドトリップ・誤パスフレーズでの
> 失敗・削除・ファイル読込のいずれも確認)。詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-27エントリ参照。
>
> 📌 **更新(2026-08-26 続き3)**: 「フリーランス開発コーナー」を
> 新設(💼ボタン)。プログラミング言語100種(選択または自由入力)+
> フレームワーク自由入力→Google検索を新規タブで開く方式での公式情報・
> フリーランス案件検索(APIキー不要)→URL/テキストコピー→サンプル案件
> または実案件メモを元にAI先生へ相談、という一連の流れを実装・実機検証
> 済み。さらにGitHubへの自動アップロード(ブラウザから直接GitHub REST
> APIを呼び、個人アクセストークンでリポジトリ作成+ファイルpush、
> 公開/非公開選択可)も実装——**トークンはブラウザのlocalStorageにのみ
> 保存しサーバーへは送らない設計だが、日英併記の安全上の警告を必ず
> 表示**。VPS自動読み書き(ブラウザの技術的制約で同方式では実現不可)・
> GitLab/Bitbucket等への同様連携・DB記録は未実装、次回課題。詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-26(続き)エントリ参照。
>
> 📌 **更新(2026-08-26 続き2、未着手タスクの記録)**: 「Google
> 検索結果を参考にAIが回答している」という理解は正しい一方、GPT-2系の
> 小型モデルが検索結果を正確に活用する保証は無いという既存の制約は
> 変わりません。この制約をRust+RPoem+open-directx/open-cuda+
> aruaru-llm側の改善で緩和できないか、次回セッションで調査・改善する
> ことを記録しました(今回は調査・実装とも未着手)。詳細は
> [CLAUDE.md](CLAUDE.md)・[aruaru-llm/CLAUDE.md](https://github.com/aon-co-jp/aruaru-llm/blob/main/CLAUDE.md)の
> 2026-08-26(続き3)エントリ参照。
>
> 📌 **更新(2026-08-26 続き): GitHub/YouTube検索連携+無料枠切れ
> 表示+APIキー取得リンク+DB保存確認機能を追加**:
> - 「🔀 AI Provider Priority」パネルからGoogle検索・GitHub検索
>   (トークン任意)・YouTube検索(APIキー必要)をチェックボックスで
>   有効化でき、実際にチャット送信のたびに検索結果がAIへの依頼文へ
>   埋め込まれるようになりました(この機能は前回追加時、実際の会話
>   フローへ配線されていなかったバグを今回修正しています)。
> - 設定済みの全AIプロバイダで本日の無料枠を使い切った場合のみ、
>   日英併記で「本日の無料枠は使い切りました」と表示し、内蔵の
>   ローカルAIへ自動的に切り替えます。有料契約済みのプロバイダは
>   自動的にそのまま使われ続けます(無料枠切れの判定自体が発生しない
>   ため)。
> - OpenAI/DeepSeek/Gemini/Claude各社のAPIキー取得ページへの直リンクを
>   追加しました。
> - ダウンロードPC版でご利用の場合、APIキー保存時に「ローカルデータ
>   ベースに保存して次回の再入力を省略しますか?」と日英併記で確認する
>   ようになりました(同意した場合のみ保存、ブラウザ版では表示されません)。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-26(続き2)HANDOFF参照。
>
> 📌 **更新(2026-08-26): マルチLLMプロバイダ優先順位機能を追加**:
> - Google検索の他、ChatGPT(OpenAI)・DeepSeek・Gemini・Claude
>   (Anthropic)を単体でも同時実行でも呼び出せるようになりました
>   (実装は`aruaru-llm`側`chat_providers.rs`・`provider_priority.rs`)。
> - 「🔀 AI Provider Priority」パネルから「無料枠を優先で使い切り、
>   順番に使用」を有効化でき、5サービスの優先順位は番号入力欄・
>   番号のラジオボタンいずれでも変更できます(重複は入れ替えで解決)。
> - 各社APIキーはこのブラウザのlocalStorageにのみ保存され、
>   ご自身のaruaru-llmへ実行時設定として送られます(ディスクへの
>   永続化はしません、既存のGoogle検索キー設定と同じ方針)。
> - 実際に両サーバーを起動し、ブラウザのUI操作→aruaru-llmへの設定
>   反映→実際のAnthropic APIへのHTTPリクエストまでを実機検証済みです。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-26 HANDOFF、
>   [aruaru-llm/CLAUDE.md](https://github.com/aon-co-jp/aruaru-llm/blob/main/CLAUDE.md)参照。
>
> 📌 **更新(2026-08-25 続き14): メンテナンスバナーの改善+
> ブラウザ内AI実行(WASM+WebGPU)構想の技術検証+Google検索APIキーの
> 共有消費バグ修正**:
> - メンテナンスバナーが終了時に日英併記の「終了しました」メッセージへ
>   切り替わり、長い説明文はCLOSE/OPENで開閉できるようになりました。
> - 資格試験対策で、問題データが未収録の区分を選んだ際に画面が無反応に
>   見えるバグを修正し、「準備中です」と正直に案内するようにしました。
> - ブラウザ内でaruaru-llm/open-cuda/open-directxのAI/GPU計算が実行
>   できるかを調査した結果、**現時点では未実装**であることを確認し、
>   実現可能性の技術検証(`wgpu`のブラウザ向けビルドがコンパイル
>   レベルで成功することを確認)と段階的な導入計画を策定しました
>   (詳細は`RPoem`/`aruaru-llm`のCLAUDE.md参照)。**現状唯一の実用的な
>   手段は引き続き「利用者自身の端末でaruaru-llmネイティブ版を起動し
>   localhost:4600へローカル接続する」という既存アーキテクチャ**です。
> - Google検索APIキーは、複数の訪問者が共有するVPSデプロイで意図せず
>   共有・消費されないよう、各自のキーをブラウザのローカルストレージに
>   のみ保存する方式へ変更しました(開発者が設定したキーは訪問者の
>   検索で使用・消費されません)。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-25(続き14)HANDOFF参照。
>
> 📌 **更新(2026-08-25 続き13): world-lab複数デバイス計算配布
> Phase B(受信側の明示的承認ゲート+TLS)を実装、実機HTTP/TLS検証済み
> ——実物理デバイス間の配布(Phase C)は依然未着手**:
> - **承認ゲート**: 計算タスクが届いても、受信側が`承認/拒否`を明示的に
>   選ぶまでは既存Phase 2のWASMサンドボックスは一切実行されません
>   (自動承認の設定はコード上どこにも存在しません)。二重承認・二重
>   拒否・不明ID・キュー上限超過はいずれも正直なエラーになることを
>   単体テスト7件+実HTTP往復(curl/PowerShell)で確認済みです。
> - **TLS**: `RPoem`の既存rustls実装を再利用し、
>   `OPEN_ENGLISH_TLS_ENABLED=1`でオプトインの第2ポートを追加しました
>   (証明書未指定時は開発専用の自己署名証明書を生成)。実ハンドシェイク
>   ・証明書検証エラーの両方を実機`curl`で確認済み。既存の平文HTTPポート
>   は今回廃止していません。
> - **正直な開示**: 今回の検証はすべて単一マシン上のcurl/PowerShellに
>   よるものであり、**2台以上の実物理デバイス間でのクロスデバイス配布
>   (送信側の実装含む)はまだ一切行っていません**(Phase Cで着手予定)。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-25(続き13)HANDOFF参照。
>
> 📌 **更新(2026-08-25 続き12): ハードウェア検出→推奨LLMサイズ機能を
> 実機End-to-Endで再検証(既存実装、コード変更なし)**:
> - `aruaru-llm`側に既に実装済みの`GET /v1/recommend`
>   (`hardware.rs`のCPU/GPU/NPU検出)と、それに配線済みのopen-english
>   側UI(「⚙ Setup aruaru-llm.」パネル内「🧠 Recommend LLM / おすすめ
>   LLM」ボタン)を、実際に両サーバーを起動し実ブラウザで操作して
>   動作を確認しました。このマシンでは実際のCPU(AVX2+FMA3検出)を
>   反映し`GPT-2 (124M, default)`が推奨されました。
> - モデルの切替は`POST /v1/models/select`ボタンをユーザーが明示的に
>   押した場合のみ行われ、サイレントな自動切替はありません。
> - **正直な開示**: 現状の推奨ロジックはGPU VRAM容量のみの単純な
>   閾値判定で、CPUコア数・NPU有無・world-labでペアリングした他デバイス
>   のハードウェアは推奨結果に反映されません。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-25(続き12)HANDOFF参照。
>
> 📌 **更新(2026-08-27): open-cg-cad「図面操作」パネルを新設+実機検証済み**:
> - トップバーに「📐 open-cg-cad 図面操作(UPLOAD/合成/再設計)」パネルを
>   追加。半導体(CPU/NPU/GPU)・自動車/バイク/新幹線/リニア/航空機の
>   図面を、open-english画面から直接アップロード・複数図面の合成・
>   旧図面の再設計指示ができます(実データはopen-cg-cad側に保存)。
> - **実機検証済み**: aruaru-llmを実際に起動した状態で、open-english
>   →open-cg-cad→aruaru-llmの3段の経路を通した合成・再設計が実際に
>   成功することを確認済み。aruaru-llmの接続先を上書きする入力欄も
>   あります(既定はこのチャットと同じ`http://localhost:4600`)。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-27(続き17・18)HANDOFF参照。
>
> 📌 **更新(2026-08-25 続き10): open-cg-cadとの「ハイブリッド相互
> 機能」をインストーラー経由でも導入可能に**:
> - Windowsインストーラーに`open-cg-cad`も一緒にインストールする任意
>   タスク(既定未チェック)を追加しました。
> - **正直な開示**: 2026-08-25時点で`open-cg-cad`にはまだGitHub
>   Releasesのビルド済みバイナリが公開されていません。そのためこの
>   タスクは現時点では「まだ公開されていません、ソースからビルドして
>   ください」という正直なメッセージを表示するだけで、取得成功を
>   偽装しません。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-25(続き10)HANDOFF参照。
>
> 📌 **最新の更新(2026-08-25 続き5): GPU/NPU安全設計の再調査+Copilot
> API連携の見積もりをCLAUDE.mdへ記録(いずれも構想段階、未着手)**:
> - **GPU/NPU越境ディスパッチ**: `wasi:webgpu`(WASI公式提案、2026年
>   4月にwasmCloudで実働デモあり)を有望な候補として特定しました。
>   ただしまだ標準化の途上で、WGSLのメモリ安全性に関する既知の研究
>   指摘もあり、Phase 2のWASMサンドボックスと同列の成熟度には未達
>   ——引き続き未実装です。
> - **Microsoft 365 Copilot API連携**: delegated権限のみサポート
>   (固定APIキー方式は使えない)と判明。OAuth 2.0サインインフロー+
>   リフレッシュトークンの安全な保管を要する規模の実装で、利用者側の
>   Azure ADアプリ登録・Copilotライセンスが前提となるため、別スコープ
>   として設計方針のみ記録し、実装は見送りました。
> - 詳細は[CLAUDE.md](CLAUDE.md)の「将来構想」節参照。
>
> 📌 **更新(2026-08-25 続き4): バーチャルスクールへ「アメリカの
> 資格(擬似模擬)」トラックを追加**:
> - 米国の**データサイエンティスト**(単一の政府公認資格は無く、
>   代表的な民間資格を参考にしたオリジナル模擬問題であることを明記)、
>   **建築士登録試験(NCARB ARE)**(日本の一級建築士に相当する米国の
>   代表的試験)を、日英併記の模擬問題(各5問)として追加しました。
> - 既存のバーチャルスクール機構をそのまま再利用しており、新しい仕組み
>   は増やしていません。実機ブラウザで出題→選択肢シャッフルまで
>   確認済みです。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-25(続き3)HANDOFF参照。
>
> 📌 **更新(2026-08-25 続き3): セキュリティ監査で`wasmtime`の
> Critical脆弱性2件を発見・修正+吹き出しの文字色バグ修正**:
> - `cargo audit`による依存関係監査を実施し、world-lab Phase 2の
>   基盤である**`wasmtime`21.0.2にCritical(CVSS 9.0)のサンドボックス
>   脱出脆弱性が2件**含まれていたことを発見しました。`wasmtime`を
>   **48.0.1**へアップグレードして修正——21件あった脆弱性が1件
>   (上流未修正のため対処不能な既知issue)まで減りました。
> - **副産物**: 以前記録していた「fuel枯渇でホストプロセスが
>   クラッシュする」バグも、この更新で解消していることを実機で
>   確認しました(サブプロセス隔離という多層防御は引き続き維持)。
> - `russh`(SSH経由のVPS連携機能)にもHigh(CVSS 7.5)の脆弱性2件が
>   見つかり、0.63.1へアップグレードして修正しました。
> - トレーナーキャラクターの初回挨拶の吹き出しが、暗い背景に暗い
>   文字で読めなくなっていたバグ(ユーザー報告)も修正しました。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-25HANDOFF参照。
>
> 📌 **更新(2026-08-25 続き2): 一括ペアリング機能を追加**:
> - 企業・大きなお店等で大量にあるPC/タブレット/スマホを、1回の操作で
>   まとめて登録できる「🏢 一括ペアリング」機能(`POST /v1/world-lab/
>   pair/bulk`)を追加しました。デバイス名を改行区切りで貼り付けるだけ
>   です。
> - **原則は変わりません**: 正しいペアリングトークンを持つ人が明示的に
>   実行する必要があり、1件ごとに通常のペアリングと全く同じ検証を
>   通ります——自動発見・自動承認ではありません。1件失敗しても他の
>   成功分は失われません(件数上限は既定100件)。
> - 実機検証として模擬オフィスPC30台の一括ペアリングを実HTTP経由で
>   確認しました。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-25HANDOFF参照。
>
> 📌 **更新(2026-08-25 続き): WAN接続ラベル追加+自動ポート開放
> (UPnP)は明確に見送り+テストのフレーク2件追加発見・修正**:
> - 接続方式に`wan`(インターネット越し)ラベルを追加しましたが、
>   **自動ポート開放(UPnP)は実装しません**——UPnPによる自動ポート
>   開放はそれ自体が長年のルーター攻撃経路として問題視されており、
>   踏み台化防止を掲げるworld-labへ組み込むのは本末転倒と判断しました。
> - サーバーは既定で`127.0.0.1`(このPC自身)にのみ待受し、
>   `OPEN_ENGLISH_SERVER_BIND`環境変数を利用者が明示的に変更しない
>   限り外部到達不可——これが「手動設定のみで到達可能」という要件を
>   既に満たしています。実際にWAN公開する場合はTLS終端を自分で
>   用意することを状態パネルで案内します(現在のペアリングAPIは
>   平文HTTPのため)。
> - `local_agent.rs`に続き`vps_agent.rs`にも同種のテストフレーク
>   (環境変数の並行書き換えによる不安定な失敗)を発見・修正しました。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-25HANDOFF参照。
>
> 📌 **更新(2026-08-25): world-labにデバイス種別・自己申告
> ハードウェア対応(CPU/GPU/NPU)+関連ツール導線を追加、テストの
> フレークを発見・修正**:
> - **複数のスマホ/タブレット/PC接続**: ペアリング時にデバイス種別
>   (📱スマホ/📲タブレット/🖥PC/❓その他)と、自己申告のハードウェア
>   対応(CPU/GPU/NPU)を指定できるようにしました。状態パネルに
>   種別ごとの内訳(例「📱3 📲2 🖥1」)が表示されます。
> - **正直な開示**: CPU/GPU/NPU対応は接続側の自己申告であり検証して
>   いません。実際の計算タスクは現状すべてCPUで実行され、大企業の
>   オフィス等で遊んでいるPCのGPU/NPUへ実際に計算を飛ばす機能(越境
>   ディスパッチ)は**未実装**です——安全に実装する道筋(`open-cuda`/
>   `open-directx`活用案を含む)は[CLAUDE.md](CLAUDE.md)の「将来構想」
>   節に記録しましたが、Phase 2のWASMサンドボックスと同水準の安全設計が
>   GPU/NPU向けにはまだ無いため、機能だけ先に実装することは避けました。
> - **Microsoft Copilot/GitHub Copilot**: 「AIコーディング支援」パネルの
>   ツール選択肢に追加しました(公式サイトへの案内リンクのみ、本体との
>   API連携ではありません)。world-labパネルからも1タップで開けます。
> - **テストのフレークを発見・修正**: 既存の`local_agent.rs`テスト3件が
>   環境変数を並行して書き換え合い、稀に失敗することを発見し修正
>   しました(本番コード自体にバグは無し)。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-25HANDOFF参照。
>
> 📌 **更新(2026-08-24 続き9): world-labの残課題(UI配線・同時実行
> 上限・複数プロセス間E2E・root cause追跡)に着手**:
> - **UI**: 新規「🌐 world-lab (experimental)」パネルを追加。状態表示・
>   デバイスのペアリング/一覧/解除・上級者向けWASMタスク実行(.wasm
>   ファイルアップロード)を実ブラウザで操作できます。
> - **同時実行数の上限・キューイング**: 大量リクエストによるホスト
>   プロセス自体のリソース枯渇を防ぐため、`tokio::sync::Semaphore`で
>   同時実行数を、`AtomicUsize`でキュー長を制限しました(超過時は
>   即座に拒否)。
> - **セキュリティ再監査で新たな穴を発見・修正**: 「任意計算を受け付ける
>   エンドポイントなのに、ボディサイズの上限チェック前に無制限に
>   読み込んでしまう」という別のDoSの穴を発見し、ストリーム段階で
>   打ち切る専用の読み取り処理へ修正しました。
> - **root cause追跡**: `wasmtime`を21.0.2→27.0.0へ引き上げても同じ
>   クラッシュが再現することを確認し、特定バージョンの問題ではなく
>   より一般的な相性問題だと判明しました(サブプロセス隔離の対策自体は
>   引き続き有効)。
> - **複数デバイス間の検証(正直な開示)**: この開発環境に2台目の実機が
>   無いため、USB/Wi-Fi/Bluetooth/LANの4接続方式それぞれで模擬デバイスを
>   実HTTP経由でペアリングする形の検証にとどまり、文字通りの「別々の
>   物理デバイス間」検証はできていません。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-24(続き9)HANDOFF参照。
>
> 📌 **更新(2026-08-24 続き8): 「world-lab」Phase 2——WASM
> サンドボックスでの計算タスク実行を実装、実機テストでサーバー全体を
> 落とせる重大なクラッシュ問題を発見・サブプロセス隔離で修正**:
> - 使わなくなったスマホ・タブレット・PCの遊休CPU/GPU/NPUを、WASM
>   サンドボックス内で任意の計算タスクとして共有できるAPI
>   (`POST /openenglish.v1.WorldLab/TaskRun`)を実装しました。既定で無効
>   (2段階のオプトイン)、報酬・インセンティブ無しの相互扶助を前提と
>   しています。
> - **実機テストで、fuel(命令数)上限機構自体がサーバープロセス全体を
>   クラッシュさせてしまう重大な欠陥を発見しました**——「安全に
>   止めるはずの機構が、逆に1回のリクエストでサーバーを落とせるDoSの
>   穴になっていた」という致命的な問題です。この場でWASM実行を
>   **別プロセスへ隔離する設計に変更**し、実際に攻撃を打ち込んで
>   「子プロセスはクラッシュするがサーバー本体は生き残り、直後も
>   正常にサービスを提供し続けられる」ことを実HTTPで実証しました。
> - 通信の中継機能は引き続き一切実装していません(踏み台化防止の
>   方針は不変)。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-24(続き8)HANDOFF参照。
>
> 📌 **最新の更新(2026-08-24 続き6): 名言・ことわざ+モチベーション
> メッセージ+「話し方・質問の仕方」教材を追加**:
> - キャリアガイダンス欄(学年別・家庭教師コース/バーチャルスクール・
>   職業訓練校の全箇所)に、日英併記のことわざ・名言(「鉄は熱いうちに
>   打て / Strike while the iron is hot.」等8件)と、「就職できる、
>   転職できる、食っていける、どこに行っても通用する人に育つように」
>   という誇張しすぎないトーンのモチベーションメッセージを追加しました。
> - 新教科「🗣 話し方・質問の仕方 / Communication & Questioning Skills」
>   (中学・高校段階)を新設。曖昧な話・仮説的な話を建設的に切り出す
>   英語表現、問題点を指摘した上で意見を求める構造化された話法、
>   「大胆かつ繊細さ」の重要性を、**実際に使える英語フレーズの4択問題**
>   として教材化しました。
> - 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-24(続き6)HANDOFF参照。
>
> 📌 **最新の更新(2026-08-24 続き2): 学年別・家庭教師コースに
> 「キャリアガイダンス」機能を追加**:
> - 問題を解く画面に、出題中の教科について**「この内容をマスターすると
>   役立つかもしれない業界・職種」「さらに極めると目指せる可能性のある
>   上級職種」**を補足表示する🧭キャリアガイダンス欄を追加しました
>   (国語・算数・生活・理科・社会・英語・プログラミングの7教科分)。
> - 設計にあたり、ドイツの職業教育制度(デュアルシステム、Berufsschule・
>   IHK資格・Ausbildung)を実際に日英で調査し、「学習内容が具体的な
>   職業・上級資格と結びついている」という考え方を参考にしました
>   (出典: [IHK Darmstadt](https://www.ihk.de/darmstadt/en/productlabels/training/voctrain-2533080)、
>   [deutschland.de](https://www.deutschland.de/en/topic/business/how-germanys-dual-vocational-training-system-works)、
>   [Wikipedia: Dual education system](https://en.wikipedia.org/wiki/Dual_education_system))。
> - **正直な開示**: 「必ず就職できる」という断定表現は使わず、すべて
>   「〜かもしれません」「〜に役立つ可能性があります」という表現に
>   統一しています。表示は教科単位(学年×教科の問題1問ごとではなく)
>   で、全レッスンを網羅するものではありません。就職・資格取得を
>   保証するものでもありません。
> - 実機検証: 実際にサーバーを起動し、小学3年生の算数をインストール→
>   出題→採点後もキャリアガイダンス欄が正しく表示され続けることを
>   ブラウザで確認しました。
>
> 📌 **最新の更新(2026-08-24 続き): DUAL DBの自己修復(未反映キューの自動
> リトライ)+PostgreSQL接続のTLS対応+HTTP HEADメソッド対応**:
> - **DUAL DB自己修復**: これまで「未実装」と明記していたミラー書き込み失敗時の
>   自己修復を実装。ミラー書き込みに失敗した行はローカルSQLiteの`mirror_outbox`
>   テーブルへ記録され、60秒ごと(既定)のバックグラウンドタスクが自動的に
>   再送する。既定100回まで再試行し、それでも失敗した行は黙って捨てず
>   `give_up`件数として`POST /openenglish.v1.Db/Info`(`mirror_outbox_pending`/
>   `mirror_outbox_given_up`)で確認できる。**限界の正直な開示**: このプロセスが
>   書き込もうとして失敗した行のみが対象で、ミラー先で直接削除された行や
>   他経路で入った差分は検出できない。再送はINSERTのため、稀に重複行になり得る
>   (at-least-once)。
> - **TLS対応**: `tokio-postgres-rustls`を導入し、接続文字列の`sslmode`次第で
>   `sslmode=require`等のマネージドPostgreSQLへ接続できるようになった
>   (`sslmode=disable`〈既定〉なら従来どおり平文接続、既存の接続は壊れない)。
> - **HTTP HEADメソッド対応**: 静的ファイルサーバーが`HEAD`リクエストに正しく
>   応答するようになった(従来は404/405で、多くのHTTPクライアント・
>   ヘルスチェックツールがHEADを使うため実用上の影響が大きかった)。
>   共有基盤`RPoem`(`open-runo-poem-compat`)へ`MethodRouter::head`を追加した
>   上での対応(追加のみ、既存APIへの影響なし)。
> - **`/health`エイリアス新設**: `open-web-server`/`open-easy-web`側の
>   「分身の術」テナント登録パターンが汎用的に期待するヘルスチェック命名に
>   形状を揃えるため、既存`/healthz`と同一内容を返す`/health`を追加した
>   (既存の`/healthz`はそのまま維持)。open-english自体をopen-web-server経由で
>   公開したい場合、この2エンドポイントのどちらでも接続確認が通る。
> - `POST /openenglish.v1.Db/Info`が`rsync_available`(実際に`rsync --version`を呼んで
>   確認した結果)を返すようになった——`/openenglish.v1.Db/RsyncBackup`を試す前に
>   rsyncが使えるかどうかを1回のAPI呼び出しで確認できる。
> - 実機検証: `cargo build`/`cargo test`(18/18 green)に加え、実際に
>   バイナリを起動し`HEAD /`・`HEAD /app.js`が正しい`Content-Length`/
>   `Content-Type`かつ空ボディで200を返すこと、`GET /health`が
>   `{"ok":true}`を返すこと、`POST /openenglish.v1.Db/Info`に`rsync_available`が
>   含まれることを確認した。

> 📌 **最新の更新(2026-08-24): バーチャルスクール(高等教育)と
> バーチャルオンライン職業訓練校を新設**:
> - 画面上部の**「🏫 バーチャルスクール(高等教育)」**から、**専門学校・短期大学・
>   大学(学部)・大学院**の4区分を選び、その中の分野を選んでインストールすると、
>   入試・授業・校内テストを擬似的に想定した**オリジナル模擬問題**が出題・採点されます。
> - **「🛠 バーチャル職業訓練校」**では、産業・職業分野を選んでインストールすると、
>   その分野の基礎知識を問う**オリジナル問題**が出題・採点されます。
> - **いま実際に出題できるのは7分野・各5問です**: 大学=人文社会科学系/理工系、
>   専門学校=情報処理・IT、大学院=研究基礎(研究計画・研究倫理・面接)、
>   職業訓練校=IT・プログラミング基礎/簿記・経理基礎/接客・サービス業基礎。
> - **それ以外は「準備中」と正直に表示します**(医療事務、介護福祉、美容、調理・製菓、
>   建築・土木、**短期大学は4分野すべて**、医療・看護系、教育系、理工学研究科専門科目ほか)。
>   区分ボタンに「収録済み N/M 分野」と出るので、開く前に用意できている量が分かります。
> - 各分野に、学習の参考になりそうな**YouTube検索結果ページへのリンク**を添えています
>   (例「簿記3級 独学」)。**特定の動画を「これが正しい」と紹介するものではありません。**
> - **正直な開示**: 全問このアプリ用の書き下ろしオリジナルで、実際の入試問題・市販問題集・
>   教科書の転載は一切ありません。**小論文・面接・実技は自動採点になじまないため、
>   4択の知識問題として近似しているだけ**で、本物の小論文添削や面接練習の代わりには
>   なりません。合否や資格取得を予測・保証するものでもありません。
> - 採点結果は既存の学習履歴(`/openenglish.v1.Db/HistoryGet`)に保存されます(新しいAPIは追加していません)。
> 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-24 HANDOFF参照。

> 📌 **最新の更新(2026-08-23 続き6): 家庭教師コースを大幅拡張**:
> - **対応学年を保育園児・幼稚園児〜高3の13学年へ拡大**。保育園児・幼稚園児
>   向けのオリジナル問題(ことば/かず/かたち・いろ、計14問)を新規作成しました。
>   **年齢による選択制限はありません**——高校生でも社会人でも、最初から
>   保育園児・幼稚園児レベルを選べます。
> - **落ちこぼれ防止を「学年連動」方式へ再設計(回数の上限なし)**。まちがえると
>   まず**同じ学年の中で**用意されている易しい類題へ順に下がり、その学年ぶんを
>   使い切ったら**1つ下の学年**の同じ教科の問題へ切り替わります(問題が無い
>   学年は飛ばします)。**固定の回数制限はコード上に置いていません**——
>   用意されているデータがある限り下がり続け、**保育園児・幼稚園児が下限**です。
>   そこでも解けない場合は、正解を示して「トレーナーと復習」へ優しく案内します。
>   「🍼 もっとずっと易しい問題」で一番下の学年まで一気に下げることもできます。
> - **いつでも学年を変更できる**「🔁 学年を変更する」ボタンを追加しました。
> - **選んだ学年に問題が無くても使えます**——下の学年の問題まで遡って出題し、
>   「どの学年の問題を出しているか」を正直に表示します(高3で数学を選ぶと
>   高1の問題が出る、等)。
> - **学習履歴DBの事前セットアップを推奨する案内を追加**(aruaru-db **または
>   標準的なPostgreSQL**、DUAL構成、rsyncバックアップ、Googleドライブ、
>   レンタルサーバー/VPSへの同期)。**正直な開示**: 2つのDBへ同時書き込みする
>   機能は未実装(aruaru-db側の`DUAL_DATABASE_URL`経由でのみDUALが可能)、
>   接続はTLS非対応、Googleドライブ・VPSへの同期は利用者ご自身のセットアップが
>   必要で自動同期はしません。`open-easy-web`のrsync機構は実際に調べた結果
>   **存在しませんでした**(open-english内蔵のrsync機能をご利用ください)。
>   これらの案内は8言語版READMEにも翻訳して掲載しています。

> 📌 **最新の更新(2026-08-23 続き5): クイズを3問に増やし、「学年別・
> 家庭教師コース」を新設しました**:
> - **クイズが3問に**: 従来の「9を4つで10を作る」に加え、**カタツムリの
>   井戸**(深さ10mの井戸、昼に3m登り夜に2m滑り落ちる。答えは**8日目**、
>   図解つき)と**ニワトリの卵**(1羽半が1個半を1日半で産むなら、1羽が
>   1個産むのは何日?答えは**1日**)を追加し、依頼のたびにランダムで
>   1問出題します。**正直な但し書き**: 追加した2問の訳文は**日本語と
>   英語のみ**です(既存の1問目のes/fr/de/zh/ko訳は維持)。
> - **🎓 学生向け家庭教師コース**: 画面上部のボタンから、**小1〜高3の
>   12学年**を選び、その学年の教科(国語・算数/数学・理科・社会・英語等)を
>   個別に、または「全教科をインストール」でまとめて導入できます。
>   出題は**毎回ランダムに1問**、選択肢の並びも毎回シャッフルします。
> - **落ちこぼれ防止(最大5段階)**: まちがえた問題に「もう少し易しい類題」が
>   用意されていれば、採点後にそのまま挑戦でき、**まちがえるたびに最大5段階
>   まで段階的に易しく**なります。最終段階でもまちがえた場合は、正解を提示
>   して「トレーナーと復習」へご案内します(3段階目以降を無理に作らず、
>   丁寧な解説で締めくくる設計)。**正直な但し書き**: 段階は人手で書いた
>   静的な問題リスト(AI生成ではありません)で、用意できている段階数は
>   問題ごとに異なります——現在は**5段階が2問・2段階が16問・1段階が33問・
>   類題なしが20問(教科の練習問題71問)**、ほかにプログラミングの基礎問題
>   6問(うち1段階が3問)です。
> - **英語は小学3年生から**: 学習指導要領で小3から外国語活動が始まることに
>   合わせ、**小3の英語**(あいさつ・色・数・受け答えの入門レベル、
>   オリジナル5問)を追加しました。小1・小2でも国語・算数はご利用いただけます。
> - **プログラミング(新設、正直な但し書きつき)**: 小3以上の教科として
>   「プログラミング」を追加しました。まず
>   **「プログラミングの授業については、open-englishのAIエンジン(aruaru-llm)
>   単体では対応力が弱いため、CLAUDE CODE DESKTOPの有料版を合わせて
>   お申し込みいただくことをお勧めします。ご利用可能時間はご契約のプランに
>   よって変動いたします。」**というご案内を表示します。そのうえで、
>   open-english単体でも取り組める基礎教材として、**動くサンプルコード2本**
>   (じゃんけんゲーム、自己紹介ページ)と改造課題、HTML/CSS/JavaScriptの
>   基礎問題6問を用意しました。**AIがゼロからゲームやWEBサイトを生成する
>   わけではありません**——配布しているのは人手で書いた固定のサンプルと
>   固定の練習問題だけです。
> - **図解**: 井戸・円の面積・直方体・分数・数直線・直角三角形・放物線など、
>   図があると分かりやすい問題にインラインSVGの図解を付けました
>   (**全問には付いていません**——不要な問題には付けていません)。
> - **正直な但し書き**: 問題はすべて本アプリ用の**オリジナル**で、教科書・
>   問題集・入試問題の転載は一切ありません。また**問題を用意できているのは
>   小1・小3・小6・中1・中3・高1の6学年 ×(国語・算数/数学・英語)の
>   一部だけ**で、それ以外の学年・教科を選ぶと「**現在この学年・教科の
>   問題は準備中です**」と正直に表示します。採点結果はローカルDBへ保存し、
>   `OPEN_ENGLISH_DATABASE_URL`が設定されていればaruaru-dbへもミラーされ
>   ます(既存の`/openenglish.v1.Db/HistoryGet`の仕組みをそのまま利用)。快適にお使い
>   いただくため、**Google検索**と**aruaru-db**の併用を推奨する案内も
>   コース画面に表示しています。
>
> *English*: The built-in puzzle set is now **three puzzles** (four 9s, the
> snail in the well — answer: **day 8**, with a diagram — and the hen and the
> egg — answer: **one day**), asked at random; the two new ones are
> **Japanese + English only**. A new **🎓 student tutor course** asks which of
> the **12 grades** (elementary 1 – high school 3) you are in, lets you install
> subjects individually or all at once, and then asks **one randomly chosen
> question at a time**. If you miss a question that has an **easier version**,
> you can try that next (hand-written pairs, not AI-generated; only one step
> easier). **Inline SVG diagrams** are attached to the questions where a
> picture helps — not to every question. **Honest caveat**: every question is
> **original** to this app (nothing copied from textbooks or real exams), and
> only **6 grades × a few subjects** have questions so far; anything else
> honestly says "not ready yet". Scores are stored via the existing
> `/openenglish.v1.Db/HistoryGet` endpoint (local SQLite, mirrored to aruaru-db when
> `OPEN_ENGLISH_DATABASE_URL` is set).

> 📌 **最新の更新(2026-08-23 続き4): 作者オリジナルのクイズを出題できる
> ようにしました**: 「何か問題を出して」「クイズ出して」「問題ください」
> 等と話しかけると、本アプリの作者・**MASAHIRO ISHIZUKAさんのオリジナル問題**を
> 出題します。問題は「数字の9を4つ使い、`9 ◯ 9 ◯ 9 ◯ 9 = 10`の◯に
> `+` `-` `×` `÷` のいずれかを入れて(同じ記号を何度使ってもよく、必要
> なら括弧()で優先順位を変えてもよい)、結果を10にする」というもの。
> **トンチやひっかけではなく、電卓やそろばんでも解ける純粋な四則演算**
> です。これまでで最年少の正解者は小学一年生の子だったそうです。
> やり取りは**2段階**で、まず問題文だけをお見せし、「わからない」
> 「答えを教えて」と送っていただくと解答をお見せします。
> 出題は**既定で日本語と英語の併記**、加えて学習言語または母国語として
> スペイン語・フランス語・ドイツ語・中国語・韓国語を選んでいる場合は
> その言語の訳文を先頭に添えます。**正直な但し書き**: 訳文を用意して
> いるのはこの7言語のみで、対応130言語すべてを機械翻訳で埋めて
> 「全言語対応」に見せることはしていません(未収録の言語をお使いの方に
> は既定の日英併記で出題します)。なお出題・解答とも**AI推論を通さない
> 固定文**です——素のGPT-2に算数を生成させると計算の合わない答えを
> もっともらしく出してしまうため、意図的にそうしています。
>
> *English*: Ask for "a quiz" / 「問題を出して」 and the app now poses an
> **original puzzle by its creator, Masahiro Ishizuka**: using four 9s, fill
> `9 ◯ 9 ◯ 9 ◯ 9 = 10` with `+ - × ÷` (repeats allowed, parentheses
> allowed) so the result is exactly 10. It is **not a trick question** —
> pure arithmetic, checkable on a calculator or an abacus. The youngest
> solver so far was a first-grader. The exchange is **two-stage**: the
> question first, the answer only when you say you don't know. Output is
> **Japanese + English by default**, with es/fr/de/zh/ko added when that is
> your selected language. Honest caveat: only those 7 languages are
> translated — the other supported languages fall back to the ja+en default,
> and both question and answer are **hand-written fixed text, never AI
> generated** (a bare GPT-2 confidently gets arithmetic wrong).

> 📌 **最新の更新(2026-08-23 続き3): 666応答の言い回しを柔らかく調整
> (機能・制約は変更なし)**: 下記の666応答のうち「WWW=666」「バーコードの
> 都市伝説」「黙示録13:16-17と現代の買い物の符合」の3点について、
> **表現だけ**を軽妙で親しみやすいトーンへ書き直しました。従来の
> 「〜と断定するものではありません」「not as a claim that any prophecy has
> been fulfilled」といった硬い否定表現を、「話のタネとして」「真偽のほどは
> 分かりませんが、こういう見方をすると聖書の世界も少し身近に感じられる
> かもしれません」/ "take this as a fun bit of trivia rather than solid
> proof" のような言い回しへ置き換えています。
> **重要: 断定しないという制約自体は一切弱めていません**——古代の預言が
> 現代のAmazon・POSレジに対応しているという趣旨を事実として主張しないこと、
> バーコード666は技術的根拠のない都市伝説であると明記すること、Pythonの
> ヘビとの符合は偶然と明記すること、はいずれも従来どおり維持しています。
> 変えたのは文章の魅力・読みやすさだけです。
>
> *English*: The 666 answer was **reworded, not rescoped**. The WWW wordplay,
> the barcode legend, and the Revelation 13:16-17 aside now read in a lighter,
> friendlier voice ("take this as a fun bit of trivia rather than solid
> proof") instead of stiff disclaimers. **Every honesty guarantee is intact**:
> nothing is asserted as fulfilled prophecy, the barcode 666 is still stated
> plainly as an urban legend with no technical basis, and the Python
> coincidence is still labelled a coincidence.

> 📌 **最新の更新(2026-08-23 続き)**: **「666は悪魔・獣の印なのか」という
> 質問に、軽妙な豆知識として日英併記で答える**ようにしました。「666」
> 「獣の数字」「悪魔の数字」「mark of the beast」等を検出すると、AI推論を
> 通さず人手で書いた固定文を返します。内容は、(1) ヨハネの黙示録に
> 「獣の数字は666」という記述があり伝統的に額・右手の刻印として解釈されて
> きたという中立的な前提、(2) ヘブライ語のゲマトリアで文字ヴァヴ(ו)が
> 数値6であることから「666はWWW(World Wide Web)と読める」という
> **現代の語呂合わせ**、(3) 「バーコードに666が隠れている」という都市伝説と
> その技術的な種明かし、(4) WWWとバーコードスキャナーのおかげで買い物・通販が便利になった
> という現代への肯定的な着地、(5) Pythonのロゴはヘビだが名前の由来は
> 英コメディ番組「空飛ぶモンティ・パイソン」という余談。
> **正直な開示・含めた内容と含めなかった内容の区別**: (a) (2)のWWW説は
> **「そういう解釈をする人たちがいる」という紹介**であり、聖書の正式な
> 教義的解釈としては断定していません(1990年代以降ポップカルチャーで
> 語られてきた、という形で提示)。(b) (3)のバーコードの話は**都市伝説で
> あると明記した上で**紹介し、日英両方のWeb検索(Wikipedia「バーコード」・
> Snopesのファクトチェック等)で裏取りした技術的な種明かしを添えています
> ——両端と中央の少し長い線は読み取りの開始・終了・区切りを示す
> **ガードバー**であり、その見た目が偶然に数字6のパターンと似ているだけで、
> 技術的には**ガードバー(3モジュール幅)と数字(7モジュール幅)は異なる
> エンコード方式**、Snopes等でも**「FALSE(誤り)」と判定**されており、
> **オカルト的な意味も技術的根拠も無い**、という点まで明記しています。
> (c) (5)の「ヘビ=獣」との符合は**単なる偶然の一致・言葉遊びであると
> 明記**し、意味のある繋がりがあるかのようには書いていません。
> (d) 全体として特定の宗教的解釈への賛否は表明していません。
> **(e) 2026-08-23 追記**: 黙示録13章16〜17節に「刻印を持たない者は
> 売り買いができない」という趣旨の記述が実際にあること(この聖句の存在
> 自体は事実)と、現代ではバーコードやオンライン決済(Amazonなど)なしに
> 買い物が難しくなっていることを重ね合わせて語られることがある、という
> 「面白い符合」を1文追加しました。**これも断定ではなく「そう語られる
> ことがある」という可能性の紹介にとどめており、「預言が成就した」
> という趣旨の断定的な表現は使っていません**(本文中にもその旨を明記)。
> 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-23(続き2)HANDOFF参照。
>
> *English*: The tutor now answers **"is 666 the mark of the beast?"** with a
> light, bilingual piece of trivia (hand-written fixed text, no AI inference).
> It states the Revelation passage neutrally, then introduces the modern
> "666 = WWW" gematria wordplay **explicitly as a reading some people enjoy,
> not as doctrine**, flags the hidden-666-in-barcodes story **explicitly as
> an urban legend** and explains the actual engineering (the longer bars at
> each end and in the middle are **guard bars** marking start/end/midpoint;
> they merely *look* like the digit 6, and are a different encoding —
> 3 modules wide vs 7 — so Snopes rates the claim FALSE, with no occult
> meaning and no technical basis), lands on how nice it is that the Web and barcode
> scanners made shopping convenient without anyone needing a mark on their
> body, and closes with the Python-logo footnote — noting **explicitly that
> the snake/beast resemblance is pure coincidence and wordplay** with no
> meaningful connection. **Added 2026-08-23**: one more aside noting that
> Revelation 13:16-17 really does contain a passage saying no one without the
> mark can buy or sell, and that **some people note an interesting parallel**
> between this and how modern shopping increasingly relies on barcodes and
> online payment systems like Amazon — **offered strictly as a coincidence
> some find striking, never as a claim that a prophecy has been fulfilled**.

> 📌 **最新の更新(2026-08-23)**: **イスラム教・イラン(ペルシャ)・アラブの
> 歴史についての質問に、中立的・事実ベースの解説を日英併記で返す**ように
> しました。「イスラム教についてどう思いますか」「イランとアラブは違う文明
> だと知っているが、深い歴史やルーツを聞かせてほしい」といった質問を検出
> すると、AI推論を通さず、人手で書いた固定の解説を表示します。イスラム以前
> のアラビア半島のキリスト教共同体(ナジュラーン、ガッサーン朝)、クルアーン
> の成立が学術的には別個の独立した伝統として記述されること、イラン系文明と
> アラブ系文明の系統の違い、ゾロアスター教の影響をめぐる学説などを扱います。
> **正直な開示**: (1) これは固定文であってAIが生成した回答ではありません
> ——素のGPT-2に宗教史を語らせると事実でない内容を作ってしまうためです。
> (2) 作成時、ユーザーから「クルアーンは聖書の翻訳から成立した」
> 「ムハンマドの兄弟が翻訳者だった」という説を含めたいという相談が
> ありましたが、**現存する史料で裏付けが確認できなかったため、複数回の
> 確認を経て両方とも事実としては含めないことで合意し、除外しました**。
> (3) ゾロアスター教の影響については「一部の研究者が指摘している説」
> という留保付きで紹介し、断定していません。(4) 外部動画等への自動リンク
> 表示は行わず、「〜について調べてみてください」という中立的な案内に
> とどめています。(5) 追加のやり取りを経て、**聖書のアラビア語訳という史実
> 部分にのみ**「当時の翻訳は人の手によるもので、版ごとの揺れや誤差はあり得た
> だろう」という前近代の翻訳作業一般についての注記を加えました。これは
> **クルアーンの成立とは結びつけていません**(「翻訳ミスから生まれた」という
> 含意は持たせない、という線引きをユーザーと明確に合意しています)。
> (6) 末尾に「言語の壁は誤解の一因になり得る。自動翻訳が発展し世界中の人々が
> 多言語で対話できるようになれば、相互理解が深まり平和に近づく助けになる
> かもしれない」というメッセージを添えました。
> 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-23 HANDOFF参照。
>
> *English*: The tutor now answers questions about **Islam, Iran/Persia and
> the Arab world** with a neutral, fact-based summary in both Japanese and
> English. Honest disclosure: this is **hand-written fixed text, not an AI
> generation** — a bare GPT-2 would invent things, and the harm of doing that
> on religious history is high. Two claims the user originally wanted included
> (that the Qur'an was assembled from a Bible translation, and that a brother
> of Muhammad was the translator) **were deliberately excluded** after several
> rounds of checking, because the surviving sources do not support them. The
> Zoroastrian-influence hypothesis is presented as "some scholars argue this",
> not as settled fact, and no external video links are shown. A note that
> premodern translation was done by hand and inevitably carried some variation
> is attached **only to the historical fact of Bible translation into Arabic**,
> and is deliberately not connected to the origin of the Qur'an. The section
> closes with a message that better machine translation and everyday
> multilingual conversation may reduce misunderstanding between cultures.

> 📌 **最新の更新(2026-08-22 続き2)**: **AI応答(aruaru-llm連携)の実用性を改善**しました。
> - **実行基盤バッジ**: 画面下の接続状態の隣に「compute: CPU · <モデル名>」を表示します。
>   これはaruaru-llmの`GET /v1/runtime`が実際に報告した内容(`open-cuda`のデバイス
>   プールがCPUのみか、実GPUを含むか)をそのまま出すものです。**既定のビルドはCPUのみ
>   で、GPU高速化は効いていません**——`--features real-vulkan`でビルドし実GPUの初期化に
>   成功した場合のみGPUが使われます。独立リポジトリ`aon-co-jp/open-directx`はこの経路に
>   一切関与していません(誇張しない開示)。
> - **応答が返らないまま無限に待つ問題を解消**: 生成60秒・接続確認4秒・補助API 8秒の
>   タイムアウトを設け、超過時は「何が起きたか・次に何をすればよいか」を英日併記で
>   案内します(接続不可・HTTPエラーも区別して表示)。
> - **待っている間が見えるように**: 送信直後に経過秒数付きの「…thinking / 考え中…」を
>   表示し、応答後は実測の往復時間(例「last reply 8.6s」)を接続状態欄に残します。
>   **正直な開示**: 体感の改善であり生成自体は速くなりません。aruaru-llmの
>   `/v1/generate`は生成完了後に一括で返す設計のため、トークン単位のストリーミング
>   表示は実装できていません。
>
> 📌 **2026-08-22 の更新**: **設定の永続化・母国語の指定・表示順の
> カスタマイズ・話題ブリーフィング・対応言語一覧の130言語化**を追加しました。
> - **言語のインストール/アンインストール**: 「🌐 Languages」パネルのチェックを
>   入れる=その言語をインストール(追加)、外す=アンインストール(削除)。
>   **母国語(ネイティブ)を1つ指定**でき、母国語+学びたい言語で**合計最大6項目**
>   (英語・日本語は常時有効、追加は最大3言語+母国語1)を扱えます。130言語の
>   一覧は**言語名でも国名でも絞り込み検索**でき、各行に**国旗絵文字と国名**を併記します。
> - **表示・読み上げ順の指定**: ①数字を直接入力、②1〜6のラジオボタン、③▲▼ボタン
>   の3系統から指定でき、**どれを操作しても互いに連動**します。既に他の言語が使って
>   いる番号を選ぶと、その言語と順番を入れ替えます(重複しません)。
> - **設定はメンテナンス/自動アップデート後も保持**: ブラウザのlocalStorageと
>   ローカルSQLite DBへ二重保存し、localStorageが消えてもDBから復元します。
>   `auto-update.js`のバージョン変更時のデータ破棄処理からも、これらの設定キーを
>   明示的に除外しました。
> - **話題ブリーフィング**: 言語を選び終えると「情報を集めています(メンテナンス中)」
>   の進捗表示とともに、一番上に設定した言語圏の情報をまとめます。**ニュース見出しは
>   実際にインターネット(公開のGoogleニュースRSS)から毎回取得**し、首都・主要都市・
>   観光名所・名物・有名人・有名な会社(1〜2文の概要付き)は本アプリ用に書いた静的
>   データを表示します。最後に「この話題でAI講師と練習する」で会話練習へつながります。
> - **対応言語一覧を130言語へ拡大**: ただし**模擬問題を実際に書き下ろしてあるのは
>   40言語(英語・日本語+38言語)、詳細な地域データがあるのも同じ40言語**です。
>   残り90言語は一覧に名前・国旗・国名だけを載せた段階的拡大の途中で、UI上も
>   「問題未収録」「詳細データ未作成」と正直に表示します——**130言語に完全対応した
>   わけではありません**。言語別ドキュメントの置き場所として
>   [`docs/i18n/<言語コード>/`](docs/i18n/)に130言語ぶんのREADME/CLAUDE/PORTINGを
>   用意しましたが、こちらも**大半は未翻訳のプレースホルダー**です(機械翻訳を
>   翻訳済みのように貼り付けることはしていません)。
>
> *English*: Added persistent settings (kept across maintenance and auto-updates via
> localStorage **and** the local SQLite DB), a **native language** setting, three
> interlinked ways to set the display/read-aloud order (number input, radio buttons 1–6,
> ▲▼), a **topic briefing** that fetches **live news headlines from a public RSS feed**
> plus static background data (capital, major cities, sights, food, famous people,
> well-known companies with one-line summaries), country names and flag emoji in the
> language list with search by language *or* country, and an expansion of the language
> registry to **130 languages**. Honest disclosure: **only 40 of those 130 actually have
> practice questions and detailed background data**; the other 90 are listed by name,
> flag and country only and are labelled as such in the UI. The 130 per-language doc
> folders under [`docs/i18n/`](docs/i18n/) are mostly untranslated placeholders — no
> machine translation has been passed off as a real translation.

> 📌 **最新の更新(2026-08-22)**: **世界の言語の擬似模擬試験+言語選択UI+
> 多言語の連続表示・読み上げ**を追加しました。日本語・英語はこれまで通り
> 既定ですが、トップの案内バナー(日英併記)と「🌐 Languages / 言語を追加」
> パネルから、**38言語**(ヨーロッパ・中東・アジア・インド・アフリカ)の
> オリジナル模擬試験を有効化できます。既存の英検/TOEIC/TOEFL/JLPTと同じ
> 「採点→間違えた問題を持ってAI講師との会話練習へ」という導線が、
> 選んだ言語のトレーナーにもそのままつながります。あわせて、選択した
> **2〜5か国語**(英語・日本語を含む)で同じフレーズを順番に画面表示+
> 音声読み上げし、何度でも再生し直せる機能、表示文のコピー&ペースト・
> テキストファイル保存・ローカルSQLite DBへの保存を追加しました。
> **正直な開示**: 収録問題は本アプリ用に書き下ろしたオリジナル問題で、
> 実在の資格試験(DELE・DELF・Goethe-Zertifikat・HSK・TOPIK等)の過去問
> ではなく、それらの試験とは一切無関係・公認も受けていません。レベル
> 表記(A1〜C2)はCEFR風の大まかな目安に過ぎず、収録数も言語ごとに
> 不均一(3〜6問)です。読み上げはブラウザ内蔵のWeb Speech APIを使う
> ため、その言語の音声がOSに無い環境では表示のみになります。
> 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-22 HANDOFF参照。
>
> *English*: Added **world-language practice exams, a language-selection
> UI, and sequential multilingual display & read-aloud**. English and
> Japanese remain the defaults, but a bilingual banner and the
> "🌐 Languages" panel let you enable original practice sets for **38
> languages** (Europe, Middle East, Asia, India, Africa). Scoring flows
> into conversation practice with the tutor for that language, exactly
> like the existing Eiken/TOEIC/TOEFL/JLPT flow. You can also select
> **2–5 languages** (including English and Japanese) and have the same
> phrase displayed and read aloud in order, replayable as often as you
> like, with copy/paste, .txt download, and save-to-SQLite. Honest
> disclosure: these are original questions written for this app — not
> past questions from, and not affiliated with or endorsed by, any real
> certification exam. CEFR-style levels are loose approximations, item
> counts are uneven (3–6 per language), and read-aloud depends on the
> voices your browser/OS provides.

> 📌 **最新の更新(2026-08-20)**: 定期的な自動アップデートチェック
> (起動時に加え、起動直後の「メンテナンス表示中」フェーズは**30秒ごと**に
> 本体＋関連リポジトリ全て〈aruaru-llm・aruaru-db〉をチェックして自動
> バージョンアップ〈最大約3分/6回、環境変数
> `OPEN_ENGLISH_MAINTENANCE_FAST_TICKS`で調整可〉。以降は**30分ごと**。
> 2026-09-09に定常間隔を6時間→30分へ短縮、2026-09-10にメンテナンス中
> 30秒フェーズを追加)+手動
> ダウングレード機能を追加しました。
> 新バージョンに切り替えた後で不具合に気づいた場合、`GET /v1/updates/
> history`(現在バージョン+保持している旧バージョン一覧)・
> `POST /openenglish.v1.Updates/Downgrade`(open-english本体・aruaru-llm・
> aruaru-dbのいずれかを指定バージョンへ戻す)で、そのコンポーネント
> だけを個別に元へ戻せます。UIは「💾 Data & Model Storage」パネル内
> 「🔄 Updates & Rollback」節。**正直な開示**: 保持する世代数は
> ディスク容量への配慮から既定3世代——それより古いバージョンや、
> このマシンで一度も自動更新が発生していないバージョンへは戻せません。
> 詳細・実機検証結果は[CLAUDE.md](CLAUDE.md)の2026-08-20 HANDOFF参照。
>
> *English*: Added periodic automatic update checks (every 30 minutes, in
> addition to the startup check; shortened from 6 hours on 2026-09-09) and
> a manual downgrade feature. If a
> new version turns out to be buggy after a while, `GET /v1/updates/
> history` (current + retained previous versions) and `POST /v1/updates/
> downgrade` (roll back open-english itself, aruaru-llm, or aruaru-db
> individually to a specific version) let you revert just that one
> component. UI: the "🔄 Updates & Rollback" section inside the "💾 Data
> & Model Storage" panel. Honest disclosure: only the last 3 generations
> are retained by default (disk-space consideration) — you cannot roll
> back further, or to a version that was never actually applied on this
> machine. See the 2026-08-20 HANDOFF entry in [CLAUDE.md](CLAUDE.md).

> 📌 **追記(2026-08-19、続き8)**: 1日の利用回数上限(既定100回、
> クライアント側`localStorage`カウンタ)に到達した際、チャット上に
> 「本日の無料利用枠を超えました。有料版に切り替えますか？」+他の
> AIプロバイダ(Google検索/DeepSeek/ChatGPT/Gemini/Claude)の無料枠情報を
> 日英併記で表示するようにしました(`provider-free-tiers.json`を動的に
> 参照、ハードコードなし)。**正直な開示**: これは通知のみのクライアント側
> 実装で、実際の課金・アップグレード処理は行いません。詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-19(続き8)HANDOFF参照。
>
> *English*: When the daily usage counter (default 100, client-side
> `localStorage`) is reached, the chat now shows a bilingual notice —
> "You've exceeded today's free usage limit. Would you like to switch to
> a paid plan?" plus the free-tier info for other AI providers (Google
> Search/DeepSeek/ChatGPT/Gemini/Claude), read dynamically from
> `provider-free-tiers.json`. Honest disclosure: this is a notice-only,
> client-side implementation with no real billing/upgrade flow. See the
> 2026-08-19 (continued 8) HANDOFF entry in [CLAUDE.md](CLAUDE.md).

> 📌 **最新の更新(2026-08-19)**: Facebookしかアクセスできないスマホ
> 契約の利用者向けに、Facebookページ/Messengerで共有するリンク先
> `facebook.html`を新設しました。**正直な開示**: Facebookの
> 「Free Basics」等のゼロレーティングプログラムへの正式な提携・
> 登録は本プロジェクト単独ではできないため、「Facebook経由で完全
> 無料アクセス」自体は実現できていません——`facebook.html`は
> Facebookアプリ内蔵ブラウザから開けるリンク先として機能し、
> そこから既存のインストーラー(Windows/Linux/macOS/Android)への
> ダウンロード導線を案内するにとどまります。アプリ本体は変わらず
> 利用者端末上のローカルサーバー(`server/`)で動作します。詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-19 HANDOFF参照。
>
> *English*: Added `facebook.html`, an entry page meant to be shared as
> a link on a Facebook Page or in Messenger, for users whose mobile
> plan only allows Facebook access. Honest disclosure: true Facebook
> "Free Basics"-style zero-rated free access is not achievable without
> an official partnership with Meta, which this project does not have
> — `facebook.html` works as a normal page reachable from Facebook's
> in-app browser and points to the existing installers (Windows/Linux/
> macOS/Android); the app itself still runs on a local server on your
> own device (`server/`). See the 2026-08-19 HANDOFF entry in
> [CLAUDE.md](CLAUDE.md).

> 📌 **追記(2026-08-19)**: 上部のAI/検索無料枠バナーに、有料前提の
> Claude(Anthropic)を選択肢として追加しました(恒常的な無料枠は無く、
> 新規登録時のごく少額クレジットのみ、と正直に記載)。詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-19(続き5)HANDOFF参照。
>
> *English*: Added Claude (Anthropic) to the AI/search free-tier banner
> as a paid-by-default option (honestly noted as having no ongoing free
> tier, only a small signup credit if any). See the 2026-08-19
> (continued 5) HANDOFF entry in [CLAUDE.md](CLAUDE.md).

> 📌 **最新の更新(2026-08-11〜12、v0.6.0)**: Android/タブレットが
> PC/Linuxサーバー不要で単体動作するアプリになりました——AI応答
> エンジン(`aruaru-llm`)自体もAPKへ実際に同梱し、実機で両プロセスの
> 生存・`/healthz`・`/v1/chat`応答を確認済みです。あわせて英検1〜5級・
> TOEIC・TOEFL・JLPT N1〜N5・日本語検定1〜3級の資格試験対策コーナー
> (各10問、オリジナル問題)+採点後にAI講師との練習(JLPT/日本語検定は
> 「日本語教室」モードへ自動切替)へつなげる機能、「学びたい言語
> (英会話/日本語会話)」選択、Linux/macOS版インストーラー
> (`installer/unix/install.sh`)を追加しました。**正直な開示**:
> モデル重み(GPT-2系・埋め込みモデル)はAPKに同梱していないため、
> Android版でAI応答を使うには別途モデルを内部ストレージへ配置する
> 必要があります(自動ダウンロード機能は未実装)。詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-11(続き7〜10)HANDOFF参照。
>
> *English*: Android/tablet now runs fully standalone — no PC or Linux
> server required. The AI response engine (`aruaru-llm`) itself is now
> bundled into the APK; on-device verification confirmed both processes
> stay alive and respond to `/healthz`/`/v1/chat`. Also added: a
> certification exam-prep corner (Eiken 1-5, TOEIC, TOEFL, JLPT N1-N5,
> Nihongo Kentei 1-3, 10 original questions each) that hands missed
> questions to the AI trainer after scoring (auto-switching to a
> "Japanese classroom" mode for JLPT/Nihongo Kentei), a "which language
> to learn" selector, and Linux/macOS installers
> (`installer/unix/install.sh`). Honest disclosure: model weights
> (GPT-2 family, embedding model) are not bundled in the APK — using AI
> chat on Android still requires placing model files in internal storage
> manually (no auto-download yet). See the 2026-08-11 (continued 7-10)
> HANDOFF entries in [CLAUDE.md](CLAUDE.md).

> 📌 **最新の更新(2026-08-18)**: 会話履歴・設定の本格的なローカル
> データベース化に着手しました。**なぜSQLite単体ではないか**——SQLiteは
> 常時利用可能なローカルコピーとして必須の基盤にしつつ、`aruaru-db`
> (PostgreSQL)を設定すればそちらへも自動でミラー書き込みします。
> `aruaru-db`自身が持つ`DUAL_DATABASE_URL`(2つのPostgreSQLインスタンス
> 間の自己修復ミラーリング)機能と組み合わせることで、**片側のDBに
> 障害が起きてももう片側から自動修復し、データを守る**、SQLite単体より
> 安全性の高い構成になります。接続先未設定・接続失敗時はSQLiteのみで
> 動作を継続するため、可用性は損ないません。今回実装したのは会話履歴・
> 設定のSQLite永続化+`/v1/db/*`API+実HTTPでの動作確認まで
> (`server/src/db.rs`参照)——円グラフでの使用率表示・保存先選択
> (マイクロSD等)・外部rsyncバックアップ・複数端末間の同期は次の
> 増分で着手します。続けて保存先選択(`/openenglish.v1.Db/StoragePath`)・rsync
> バックアップ(`/openenglish.v1.Db/RsyncBackup`)・旧データ取り込み(`/v1/db/
> migrate-legacy`)も実装。rsyncが未導入の環境では「**RSyncを
> インストールしましょう！**」という案内が返り、`/openenglish.v1.Db/InstallRsync`
> でOS別パッケージマネージャ(Windows: winget/choco、Linux: apt-get/dnf/
> pacman、macOS: brew、Android: pkg)経由の自動インストール+成功直後の
> 自動バックアップ実行までを1回の呼び出しで行えます。
>
> *English*: Started building a proper local database for conversation
> history/settings. **Why not SQLite alone** — SQLite remains the
> always-available local baseline, but when `aruaru-db` (PostgreSQL) is
> configured, writes are also mirrored there automatically. Combined with
> `aruaru-db`'s own `DUAL_DATABASE_URL` feature (self-healing mirroring
> between two PostgreSQL instances), **if one database instance fails,
> the other automatically repairs it and protects your data** — a safer
> setup than SQLite alone. If no mirror is configured or the connection
> fails, the app keeps working on SQLite only, so availability is never
> sacrificed. This increment implements SQLite persistence for messages/
> settings plus the `/v1/db/*` API, verified over real HTTP (see
> `server/src/db.rs`). Also added: storage-location picker
> (`/openenglish.v1.Db/StoragePath`), rsync backup (`/openenglish.v1.Db/RsyncBackup`), and a
> generic legacy-data import endpoint (`/openenglish.v1.Db/MigrateLegacy`). If rsync
> isn't installed, the API replies with a bilingual **"Let's install
> RSync!"** prompt, and `/openenglish.v1.Db/InstallRsync` auto-installs it via the
> right package manager for the OS (winget/choco on Windows, apt-get/dnf/
> pacman on Linux, brew on macOS, pkg on Android) and immediately retries
> the backup on success. Usage pie chart display and multi-device sync
> are still planned for the next increment.

> 📌 **旧更新(2026-08-11、続き3)**: 起動時に自動でGitHubの最新版を
> 確認し、新しいバージョンがあれば自動でアンインストール→自動で
> インストールする機能を追加(Windowsのみ、`server/src/self_update.rs`)。
> **正直な開示**: 現時点でGitHub Releaseがまだ1件も無いため、実際の
> 自動更新の一気通貫の動作確認はまだできていない(バージョン比較ロジック・
> 「リリース無し時に正直に継続する」動作は実機確認済み)。詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-11(続き5)HANDOFF参照。
>
> *English*: Added an automatic self-update feature (Windows only) that
> checks GitHub for the latest release at startup and, if newer,
> automatically uninstalls the old version and installs the new one.
> Honest disclosure: no GitHub Release exists yet, so the full
> uninstall→install flow hasn't been end-to-end verified yet (version-
> comparison logic and the "no release found, continue safely" path
> have been). See the 2026-08-11 (continued 5) HANDOFF entry in
> [CLAUDE.md](CLAUDE.md).

> 📌 **旧更新(2026-08-11、続き2)**: 就職・転職・観光の話題を検出し、
> aruaru.tokyo(AI駆動開発 CLAUDE CODE DESKTOP)・audiocafe.tokyo/aruaru
> (IT・建築系求人)・audiocafe.tokyo/aruaru-lady(女性向け求人)・
> nasa.tokyoへのリンクを日英併記で案内する機能を追加(通常チャット・
> 研修モード両方で動作)。実機でも実際にリンク表示を確認済み。詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-11(続き4)HANDOFF参照。
>
> *English*: Added detection for job-hunting/career-change/tourism
> topics that introduces aruaru.tokyo, audiocafe.tokyo/aruaru,
> audiocafe.tokyo/aruaru-lady, and nasa.tokyo in both English and
> Japanese (works in both normal chat and training mode). Verified
> live. See the 2026-08-11 (continued 4) HANDOFF entry in
> [CLAUDE.md](CLAUDE.md).

> 📌 **旧更新(2026-08-11、続き)**: 日本47都道府県・米国50州・主要
> 世界首都(観光名所・名物料理・お土産)のDBと連携し、自己紹介研修の
> 話題を動的化。富士山が話題になると安全上の注意(スキーウェア・
> ヘルメット着用、山小屋の事前予約推奨)・山小屋/登山バス/登山用品店
> 一覧・観光ツアーのオンライン予約検索を日英併記で案内する機能を追加。
> 年齢層(乳幼児〜シニア)・レベル(超初心者〜ネイティブ)・ビジネス
> 英会話追加選択のUIも追加。実際に`aruaru-llm`+配信サーバーを起動し
> ブラウザで検証済み(発見した3件の実バグも修正済み)。詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-11の各HANDOFF参照。
>
> *English*: Linked to a new geo/tourism database (all 47 Japanese
> prefectures, 50 US states, major world capitals with landmarks/food/
> souvenirs) to make the self-introduction training dynamic. When Mount
> Fuji comes up, the app now shows a bilingual safety advisory (wear
> ski gear + a helmet, reserve a mountain hut in advance) plus real hut/
> bus/gear-shop info and a tour-booking search. Added age-group/level/
> business-English selection UI. Verified live against a real running
> `aruaru-llm` + static server (found and fixed 3 real bugs in the
> process). See the 2026-08-11 HANDOFF entries in [CLAUDE.md](CLAUDE.md).

> 📌 **旧更新(2026-08-11)**: ブラウザから直接Google検索APIキー・
> 検索エンジンIDを保存できる設定パネルを追加(`POST /v1/settings/
> google-search`、メモリ上保持のみ)。Windowsインストーラー
> (`installer/windows/`)を実際にビルド・インストール・起動・
> アンインストールまで実機検証済み(Inno Setup、UAC不要)。
> 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-11 HANDOFF参照。
>
> *English*: Added a settings panel for saving your Google Search API
> key/cx directly from the browser (`POST /v1/settings/google-search`,
> in-memory only). The Windows installer (`installer/windows/`) has
> now been actually built, installed, launched, and uninstalled on
> real hardware (Inno Setup, no admin rights required). See the
> 2026-08-11 HANDOFF entry in [CLAUDE.md](CLAUDE.md).

> 📌 **旧更新(2026-08-10、続き5)**: Google Custom Search JSON API
> によるブリッジ式検索補強(`POST /v1/generate-with-search`、ユーザー
> 自身のAPIキーが必要・未設定時は自動フォールバック)+「Google search
> boost」トグルをUIに追加。Android WebViewアプリ(`android/`、タブレット
> でも同一アプリで動作)・Windowsインストーラー(`installer/windows/`、
> Inno Setup)に着手(実機/実ビルド検証は一部次回持ち越し、詳細は
> [CLAUDE.md](CLAUDE.md)の2026-08-10(続き5)HANDOFF参照)。
>
> *English*: Added a bridge-style Google Custom Search JSON API
> integration (`POST /v1/generate-with-search`, requires your own API
> key, falls back automatically when unset) + a "Google search boost"
> UI toggle. Started an Android WebView app (`android/`, same app works
> on tablets) and a Windows installer (`installer/windows/`, Inno
> Setup) — some real-device/build verification is carried over to next
> time, see the 2026-08-10 (continued 5) HANDOFF entry in
> [CLAUDE.md](CLAUDE.md).

> 📌 **最近の更新(2026-08-10、続き)**: (1) 既定モデルを`gpt2`(124M)から
> `distilgpt2`(82M)へ切替(約42%高速化、詳細は`aruaru-llm/CLAUDE.md`
> 参照)。(2) フロントエンドJSのRust/WASM移植は「性能上のメリットが無く
> `SpeechRecognition`は非標準APIで手書きFFIが必要」と判断し見送り、
> 代わりに**配信サーバー側をRust化**(新規`server/`、RPoem
> `open-runo-poem-compat`ベース、`python3 -m http.server`依存を解消)。
> (3) 日本語で話しかけてもハイブリッド(英日併記)応答を必ず返すよう
> 改善(`app.js`の`ensureHybridReply`——モデルが日本語を含む応答を
> 生成できなかった場合はフロントエンド側で日本語の一言を自動補完し、
> 「英日併記」という構造を保証する。機械翻訳の質を偽って主張はしない)。
> (4) バージョン管理機能(`version.json`にセマンティックバージョン追加+
> 画面下部に表示)と、旧バージョンの自動クリーンアップ
> (`auto-update.js`——新バージョン検出時にこのアプリ専用の
> localStorageを破棄しキャッシュ破棄付きで再読み込み。ネイティブ
> インストーラーではない静的Webアプリのため「旧ファイルの自動削除」は
> 安全性の観点から行わず、ブラウザ側の痕跡クリーンアップに限定)。
> 詳細は[CLAUDE.md](CLAUDE.md)の2026-08-10(続き3)HANDOFF参照。
>
> *English*: (1) Switched the default model from `gpt2` (124M) to
> `distilgpt2` (82M), ~42% faster (see `aruaru-llm/CLAUDE.md`).
> (2) Decided **against** porting the frontend JS to Rust/WASM (no
> performance benefit, and `SpeechRecognition` has no standard web-sys
> binding) — instead **ported the local file server to Rust**
> (new `server/` crate, built on RPoem's `open-runo-poem-compat`,
> removing the `python3 -m http.server` dependency). (3) Improved
> Japanese input handling so hybrid (English+Japanese) replies are
> always guaranteed (`app.js`'s `ensureHybridReply` — if the model's
> reply contains no Japanese, the frontend appends a short honest
> Japanese note itself; it does not fake machine-translation quality).
> (4) Added version management (`version.json` now has a semantic
> `version` field, shown in the footer) and automatic cleanup of old
> versions' browser-side traces (`auto-update.js` clears this app's own
> `localStorage` and does a cache-busting reload on update — since this
> is a static web app with no native installer, "uninstalling old
> versions" is scoped to browser-side leftovers only, not disk files).
> See the 2026-08-10 (continued 3) HANDOFF entry in
> [CLAUDE.md](CLAUDE.md) for details.

> 📌 **最近の更新(2026-08-10)**: CORS対応(`aruaru-llm`側に
> `.with_cors()`実装)、GPT-2貪欲デコードの反復ループ根本解決
> (`open-cuda`側`GptModel::generate_with_repetition_penalty`、既定
> `penalty=1.3`)、風天のトラさんキャラクターの見た目調整(カバン・
> わらじサンダル)+切替時ジングル+研修モード名乗り修正、実際の秋葉原
> メイドカフェ(@ほぉ～むカフェ)の接客技法を研修モードへ追加、日本文化
> ブーム(アニメ・漫画・アニソン・ゲーム・日本語学習者・御朱印・温泉旅館・
> 日本食)を日英でWeb調査し研修内容へ反映、Windows/Mac/Linux/Android/
> iPhone/iPad向けランチャーアイコン一式(`icons/`+`launchers/`+
> `manifest.json`)、自動更新機能(`auto-update.js`、`version.json`
> ポーリング)を追加。詳細は[CLAUDE.md](CLAUDE.md)の2026-08-10 HANDOFF
> 参照。
>
> *English*: Added CORS support (`.with_cors()` on the `aruaru-llm`
> side), fixed the root cause of GPT-2 greedy-decode's degenerate
> repetition loop (`open-cuda`'s `GptModel::generate_with_repetition_
> penalty`, default `penalty=1.3`), tweaked the Tora-san character's
> look (bigger light-brown bag, straw-sandal-style feet) + added a
> switch-in jingle + fixed his self-introduction, added a training step
> based on a real Akihabara maid cafe's (@ほぉ～むカフェ) actual
> customer-service technique, researched (in Japanese and English) and
> added a step covering the current overseas boom in Japanese culture
> (anime/manga, anime songs, games, Japanese-language learners, goshuin
> stamp collecting, onsen ryokan tourism, Japanese food), added launcher
> icons for Windows/Mac/Linux/Android/iPhone/iPad
> (`icons/`+`launchers/`+`manifest.json`), and added an auto-update
> mechanism (`auto-update.js` polling `version.json`). See the
> 2026-08-10 HANDOFF entry in [CLAUDE.md](CLAUDE.md) for details.

PC・タブレット・スマートフォンで動く英会話学習Webアプリ(Phase 0)。
「メイドカフェ・イングリッシュ」のような雰囲気で、超初心者から上級者まで
自由に対応する英会話トレーナーを、魔法少女メイドキャラクター
(`sample-maid`と同じ独自デザインの流れを汲む、アニメーション付き)が
担当する。

## アーキテクチャ(ユーザー指示、2026-08-10)

- **Linux(VPS)側**: 配布用のダウンロードサーバーのみ(このアプリ自体の
  実行環境ではない)。アプリ管理は
  [`open-easy-web`](https://github.com/aon-co-jp/open-easy-web)が担う。
- **利用者の端末(PC/タブレット/スマホ)側**: このリポジトリの静的Web
  フロントエンド(HTML/CSS/JS、ブラウザで動く)+
  [`aruaru-llm`](https://github.com/aon-co-jp/aruaru-llm)のローカル常駐
  サーバー(ネイティブ実行ファイル、`open-directx`/`open-cuda`の推論基盤を
  内部で利用)を利用者自身の端末にダウンロード・実行してもらい、ブラウザは
  `http://localhost:4600`(aruaru-llmの既定ポート)へオンライン/オフライン
  問わずローカル接続する「ハイブリッド」構成。

## 関連リポジトリ: クライアント(PC/タブレット/モバイル)

利用者端末で動くクライアント実装(デスクトップ Windows/Linux/macOS、
タブレット、モバイル)は
[`open-english-pc`](https://github.com/aon-co-jp/open-english-pc)へ分離集約中
(`pc/` `tablet/` `mobile/` のモノレポ)。

- リポジトリ: https://github.com/aon-co-jp/open-english-pc
- 最新リリース: https://github.com/aon-co-jp/open-english-pc/releases/latest

## 現在のスコープ(Phase 0)・正直な開示

- **AI応答の品質について**: `aruaru-llm`の`/v1/generate`はGPT-2(124M〜
  1.5B、英語中心・対話特化のファインチューニング無し)による自己回帰的
  テキスト生成であり、`aruaru-llm`自身のCLAUDE.mdに「応答品質は不安定」
  と明記されている。本アプリのAI応答にも同じ注意書きを画面上に表示する
  ——「流暢な会話ができる」という誇張はしない。
- **CORSについて**: `aruaru-llm`のHTTPサーバーにはCORSヘッダの設定が
  無いため、このフロントエンドを`aruaru-llm`とは別オリジン
  (別ポート/別ホスト)で配信すると、ブラウザから直接`fetch`できない
  (ブロックされる)。Phase 0では、利用者が`file://`または
  `aruaru-llm`と同一オリジンでこのフロントエンドを開く運用を前提とする
  ——恒久対応(`aruaru-llm`側へのCORS対応追加)は別リポジトリの変更を
  伴うため、ユーザー確認の上で別途対応する。
- **レベル別対応**: 超初心者〜上級者のレベル選択UIはこのPhase 0でも
  実装しているが、実際にレベルに応じて応答の難易度を変える機能は
  プロンプトへの簡単な指示文の付加のみ(GPT-2側で確実にレベルを
  守った応答をする保証は無い、正直な開示)。
- **多言語対応の拡張(2026-08-25、正直な開示・最重要)**: 「学びたい
  言語」(`#learn-target`)・「応答言語」(`#reply-lang`)にドイツ語・
  フランス語・スペイン語・イタリア語・ロシア語・アラビア語・
  ペルシャ語(Farsi)・ヘブライ語を追加した。UI選択肢としては
  配線済みだが、**実機検証の結果、これらの言語ではaruaru-llm
  (英語中心の小型GPT-2)がプロンプトの言語指示を完全に無視し、
  何度試しても常に英語のみで応答した**(ロシア語・アラビア語・
  ペルシャ語・ヘブライ語のいずれも対象スクリプトの文字が生成結果に
  1文字も含まれなかった)。日本語向けの`ensureHybridReply`と同じ
  「構造的な保証」パターンを踏襲し、ロシア語/アラビア語/ペルシャ語/
  ヘブライ語(`containsCyrillic`/`containsArabicScript`/
  `containsHebrewScript`によるUnicodeスクリプト判定)については
  対象文字が1文字も生成されなかった場合に、その旨を正直に告げる
  定型の英日併記ノートを自動追記する(`ensureScriptGuaranteedReply`、
  `app.js`)。ドイツ語・フランス語・スペイン語・イタリア語は英語と
  同じラテン文字のため機械的な生成失敗検出はできず、UIの言語選択欄
  直下に「実機検証で品質が低いことを確認済み」という注記のみを表示
  している。**結論として、これら8言語は「選択肢としては使えるが、
  実用的な会話練習の役には立たない」状態であり、機能として完成した
  とは主張しない。** アラビア語・ペルシャ語・ヘブライ語はRTL(右書き)
  スクリプトのため、該当言語選択時はチャット吹き出し単体に
  `dir="rtl"`を設定する(アプリ全体のLTRレイアウトは維持)。
- **アニメーション**: メイドキャラクターはCSSアニメーション(口の
  開閉ループ)で「喋っている」演出をするプレースホルダー。実際の
  音声合成(TTS)・リップシンクは未実装(次回以降のロードマップ)。

## 必要なインストーラー一覧(2026-08-17新設)

open-englishを動かすには、以下2つのソフトをダウンロード・インストール
する必要があります(ソースからのビルドが不要な、ワンタップに近い方法)。

| # | 何か | Windows | Linux | Android/タブレット |
|---|---|---|---|---|
| 1 | **open-english本体**(このリポジトリ、静的フロントエンド+配信サーバー) | [open-english-installer.exe](https://github.com/aon-co-jp/open-english/releases/latest/download/open-english-installer.exe) | [tar.gz](https://github.com/aon-co-jp/open-english/releases/latest)(`open-english-installer-<os>.tar.gz`) | [APK](https://github.com/aon-co-jp/open-english/releases/latest)(スマホ版`open-english-android-phone.apk`・タブレット版`open-english-android-tablet.apk`) |
| 2 | **aruaru-llm**(AI応答エンジン、必須——無いとチャット機能が動きません) | [aruaru-llm-installer.exe](https://github.com/aon-co-jp/aruaru-llm/releases/latest/download/aruaru-llm-windows-x86_64-installer.exe) | [tar.gz](https://github.com/aon-co-jp/aruaru-llm/releases/latest) | Android版は同梱済み(open-englishのAPK内に含まれる、別途インストール不要) |

**インストール後の起動方法(2026-08-27追記、ユーザーからの質問への
回答)**: インストーラー(`installer/windows/open-english.iss`)の
アプリ名・スタートメニューのグループ名・ショートカット名は、いずれも
**「open-english」**という文字列で統一されています。デスクトップ
アイコンのダブルクリックでも、Windows検索(画面左下の検索欄)に
「open-english」と入力してもアプリが見つかり起動できます(既定で
デスクトップアイコンも「open-english」という名前で作成されます、
インストール時に「デスクトップアイコンを作成」を選んだ場合)。<br />
**How to launch it after installing (added 2026-08-27, in response to a
user question)**: the app name, Start Menu group name, and shortcut
name in the installer (`installer/windows/open-english.iss`) are all
the same string, **"open-english"**. You can launch it either by
double-clicking the desktop icon or by typing "open-english" into
Windows Search (bottom-left search box) — both find the same app (the
desktop icon, if you chose to create one during install, also uses the
same "open-english" name).

なお、インストーラー本体(`open-english-installer.exe`)はGitHubリポジトリ
内の[`installer/windows/open-english-installer.exe`](installer/windows/open-english-installer.exe)
にも直接コミットされています(通常はGitHub Releasesの最新版リンクを
推奨しますが、リポジトリ内から直接辿りたい場合の分かりやすい場所として)。<br />
The installer binary (`open-english-installer.exe`) is also committed
directly in the GitHub repository at
[`installer/windows/open-english-installer.exe`](installer/windows/open-english-installer.exe)
(the GitHub Releases "latest" link below is still the recommended way
to get it, but this is a clear, discoverable spot if you'd rather
browse the repo directly).

**正直な開示**: 上記の表の「latest」リンクはGitHub Releasesの最新版を指す
自動追従リンクです(タグを固定した特定バージョンが欲しい場合は
[Releasesページ](https://github.com/aon-co-jp/open-english/releases)から
個別に選んでください)。macOS向けの`aruaru-llm`ビルド済み配布は現時点で
まだ無く(`open-english`側はLinux/macOS両対応のtar.gzがありますが、
`aruaru-llm`はLinux/Windowsのみ)、macOSで動かす場合は`aruaru-llm`を
ソースからビルドする必要があります。

Windows/Linux/macOS版はインストール後、起動時に自動アップデート機能
(`server/src/self_update.rs`、2026-08-19にmacOSへも対応)がGitHub Releasesを
確認し、新しいバージョンがあれば自動でアップデートします(ユーザー操作
不要、Windowsはアンインストール→インストール、Linux/macOSは実行中の
バイナリ自身をその場で置き換える方式)。新バージョン適用時は現在の
バイナリを退避した上で、新バージョン起動後に`/healthz`エンドポイントへの
ヘルスチェックが一定時間以内に成功するかを確認し、失敗した場合は自動的に
退避しておいた旧バージョンへロールバック(ダウングレード)します。
**正直な開示**: Android/iPhone/iPadはOSの制約上(APKの完全サイレント
自動インストールが許可されない)、この自動アップデート・自動ロール
バック機構の対象外です——引き続きアプリ内の更新通知からユーザー自身が
タップして手動でダウンロード・インストール(旧バージョンへ戻す場合も
手動)する運用のままです。

## 実行方法

1. [`aruaru-llm`](https://github.com/aon-co-jp/aruaru-llm)を
   `cargo run --release`で起動(既定`http://localhost:4600`、既定モデルは
   `distilgpt2`)。
2. `server/`ディレクトリで`cargo run --release`を実行し、このリポジトリの
   静的フロントエンドを`http://127.0.0.1:4601/`で配信する(RPoemベース、
   `python3 -m http.server`は不要になった——`OPEN_ENGLISH_SERVER_BIND`
   環境変数でポート変更可)。
3. ブラウザで`http://127.0.0.1:4601/`を開く。`file://`で直接開くことも
   可能だが、一部ブラウザは`fetch()`をブロックし自動更新機能が無効化
   されるため、上記手順2のサーバー経由を推奨する。

## 資格試験対策コーナー(2026-08-11)

英検1〜5級・TOEIC・TOEFLのレベル別擬似模擬試験機能(「📝 Exam Prep /
資格対策」ボタン)。**すべてオリジナルの練習問題**(実際の過去問は
著作権保護対象のため未使用)。採点後、間違えた問題を「トレーナーと
練習する」ボタンでチャットへ引き継ぎ、AI講師との会話練習につなげられる。

## Android版(単体動作、2026-08-11更新、記述の古さを2026-08-17に修正)

`android/`は、**PC/LinuxのWEBサーバー無しでスマホ単体で動作する**
Androidアプリ。`open-english-server`(静的フロントエンド配信)に加え、
AI応答エンジン`aruaru-llm`本体も`libaruarullm.so`としてAPKへ同梱済み
(2026-08-11)——両方とも端末上の`127.0.0.1`限定で自己完結して起動する
設計で、**同じWi-Fi内のPCへ接続する必要は無い**(このREADMEに以前
あった「PC上のIPアドレスを入力して接続」という説明は、aruaru-llm同梱前
〈2026-08-11当日の早い時点〉の古い状態を指しており、実態と乖離した
まま更新漏れしていたものです。訂正します)。

**正直な開示(このAndroid版固有の制約)**: 実際の応答生成に必要な
モデル重み(GPT-2系〈数百MB〉・multilingual-e5-small)はAPKには同梱
していません(サイズ・ライセンスの都合、PC版と同じ制約)。現時点では
ユーザー自身が端末の内部ストレージへモデルファイルを手動配置する
必要があり、自動ダウンロード機能はまだ実装していません——「サーバーが
端末内で起動すること」「静的UIが表示されること」までは単体で完結
しますが、実用的な応答品質を得るにはこのモデル配置手順が別途必要です。
詳細・実機検証結果は`CLAUDE.md`のHANDOFFを参照してください。

## 次にすべきこと

1. ~~`aruaru-llm`側へのCORS対応~~ **完了(2026-08-10)**。
2. ~~GPT-2貪欲デコードの反復ループ~~ **根本解決済み(2026-08-10、
   繰り返しペナルティ実装)**。
3. ~~既定モデルの高速化~~ **完了(2026-08-10、distilgpt2切替、約42%
   高速化)**。
4. ~~日本語入力時のハイブリッド応答保証~~ **完了(2026-08-10)**。
5. ~~配信サーバーのRust化~~ **完了(2026-08-10、`server/`crate)**。
   フロントエンドJS自体のRust/WASM移植は性能上のメリットが無いと判断し
   見送り(調査結果は`CLAUDE.md`参照)。
6. 音声合成(TTS)・リップシンクアニメーションの追加。
7. レベル別カリキュラム(文法・単語リスト等)の実装。
8. **(ユーザー指示、2026-08-10)** `open-directx`/`open-cuda`/
   `aruaru-llm`をブラウザ単体(WASM/WebGPU)でも動作させ、
   `RPoem`(GraphQL Federationプラットフォーム)とも連携させる構想。
   現在のPhase 0(ローカル常駐サーバー+localhost接続)とは別方向の
   大規模なアーキテクチャ変更(WASMコンパイル・WebGPU移植)を伴うため、
   MVP完成後に別途スコープを切って着手する。
9. 東芝SBM・DeepSeek系技術の適用可否調査(未着手)。
10. ~~自動UPDATE機能を全関連リポジトリ(aruaru-llm/aruaru-db)対応に
    拡張~~ **完了(2026-08-19)**。同梱コンポーネントの自動アップデート
    はaruaru-llm・aruaru-db(任意)のみ対応——macOS向けリリースアセットが
    まだ両リポジトリのCIに存在しないため、macOSでは「対応アセットなし」
    としてスキップされる(詳細は`CLAUDE.md`同日HANDOFF・
    `PORTING.md`4h節参照)。

## 追記(2026-08-24 続き): バーチャル職業訓練校へのキャリアガイダンス拡張+表示バグ修正

- キャリアガイダンス機能をバーチャルスクール/職業訓練校
  (`VSCHOOL_FIELDS`、23分野)へも拡張(分野選択画面に表示)。家庭教師
  コース側との重複表示バグ(セッション分岐により2つの実装が並行して
  作られたことが原因)を実機で発見・修正済み。
- **緊急バグ修正**: 明るい背景色に文字色を指定していない要素
  (チャット入力欄、多言語連続表示、話題ブリーフィング等)で、白文字が
  白背景と同化して読めなくなっていた問題を解消。「JP」等の言語コード
  表記や「(default / 既定)」のような日英併記部分のフォントサイズが
  不揃いだった点も統一。
- 学習履歴DBの案内文にあった「TLS非対応」という記述が、実際には
  2026-08-24付ですでにTLS対応(`tokio-postgres-rustls`)済みだったのに
  古いまま残っていたため、実態に合わせて修正。この開発機に`cargo`/
  `psql`/Dockerが無く実機検証はできていない旨は正直に明記した。

## 追記(2026-08-24続き2): AndroidでのPWAワンタップインストール対応

Service Worker(`sw.js`)を新設し、`manifest.json`(既存)と組み合わせて
Android版ChromeでのPWAインストール(ホーム画面への「ワンタップ追加」)に
対応した。**正直な開示**: この開発機に`cargo`が無いため`server`を
再ビルドできず、`/sw.js`が実際に配信されること・インストールバナーが
実機で出ることは検証できていない(次回`cargo`が使える環境で要検証)。
既存のネイティブAPK(`android/`、Android SDKあり)は今回のセッションでは
再ビルドしていない。

## 追記(同日、さらなる更新)

老後資金・年金問題への意見トピックと、eガバメント議論トピックの
どちらにも追加の論点(小さな政府・税収不足対策・オバマ元大統領の
発言の具現化)を追記し、いずれも学びたい言語として14言語(スペイン語・
フランス語・ドイツ語・ポルトガル語・ロシア語・中国語簡体字/繁体字・
韓国語・ヒンディー語・アラビア語・ヘブライ語・ペルシャ語・
ウクライナ語・イタリア語)を選択している場合に、その言語への訳文が
追加表示されるようになった。詳細は本CLAUDE.mdの2026-08-27付
HANDOFFを参照。

## 2026-09-21の更新 / Update 2026-09-21

- **AIの選び方**: ローカルLLMのON/OFFと、クラウドAI(Gemini・Groq・Mistral・OpenRouter・Cloudflare AI)0〜3個を独立して選択(下部ドック「⚙ 選ぶ」)。 / Independent choice of the local LLM (on/off) and 0-3 cloud AIs (dock "⚙ Choose").
- **スマホのNPU計算と診断(v0.8.13候補)**: NNAPIの加速器を列挙し、CPUより速く品質を満たす場合だけ採用。「おすすめLLM」画面の「📱 この端末のCPU・GPU・NPU診断」で確認可能(実機OPPO Reno11 Aで一括計算が6〜7倍)。 / Phone NPU compute and diagnosis (v0.8.13 candidate): enumerates NNAPI accelerators and uses them only when faster than CPU and quality gates pass (6-7x on batched compute on a real OPPO Reno11 A).
- **読み上げ改善・話題ガイド・多言語Q&A** / TTS improvements, topic guides, multilingual Q&A.

## 2026-09-22の更新 / Update 2026-09-22

- **AIの優先順位番号付け(管理者専用)** / Admin-only priority numbering for the AI picker (#1-#3).
- **AI選択パネルに保存ボタンを追加**(自動保存は従来どおり、見た目での明示) / Added a visible Save button to the AI picker (auto-save was already there; now it's visible).
- **四つの9の問題(9◯9◯9◯9=10)の自動採点**: 演算子・括弧の全角半角/日本語表記ゆれを同一視、正解・半分正解・不正解を判定 / Automatic grading for the four-nines puzzle: normalizes fullwidth/halfwidth and Japanese-word operator variants, grades correct/half-correct/wrong.

## HANDOFF追記(2026-09-22、本日後半のまとめ・多言語) / HANDOFF addendum (2026-09-22, later today, multilingual)

**日本語**: 本日追加した機能: (1) 管理者専用のAI優先順位番号付け(#1-3)、(2) 四つの9パズルの自動採点(演算子・括弧の全角半角/日本語表記ゆれを正規化、括弧忘れのみ半分正解、÷9丸ごと忘れは不正解)、
(3) 自分のAPIキー設定時はWEB版共有AIと併用しない(自分の鍵を優先・排他利用)、(4) タイ語・ベトナム語・フィリピン語・ミャンマー語・クルド語・トルコ語・ロマンシュ語を学習言語に追加(文化・敬語の豆知識つき)、
(5) 学びたい言語・応答言語・レベルの保存(PC/スマホ/タブレット共通)、(6) 話題ガイドにGoogle画像検索リンク追加、(7) 文字入力/音声入力/翻訳/AI自身の知識に自信が無い時のGoogle検索自動裏取り(3つの理由を利用者へ開示)、
(8) 3〜4ヶ国語同時ハイブリッド表示(hybrid3/hybrid4)、(9) 「今日のニュースは?」が公開WEB版で常に失敗していた不具合修正(`/openenglish.v1.News/For?country=...`、質問言語で国を判定)、
(10) ニュースダイジェストの国別DATABASE化(TTL3時間、`data/news_by_country.json`)+日付記録(検索日時・記事取得日時、`retrieved_at_unix`)、(11) 8日以上前のニュースを生きているDBから追い出しMarkdownへアーカイブする仕組み
(`prune_and_archive_stale_news`、GitHubへの実際のpushは今回未実装——常時稼働プロセスへ書き込み資格情報を持たせないための意図的な判断、実際のpushは今後Claude Code経由で手動実施)、
(12) 「もっと簡単に」「難しい」発言でレベルを自動的に1段下げる機能+ネイティブ表現アドバイスの指示、(13) 「最新の情報が欲しい」ニュアンス検出でGoogle検索・GitHub調査を自動的に有効化。
**未着手**: 実際のGitHubアーカイブpush、GitHub Actionsやスケジュールタスクとしての定期実行の自動化(`news_prune_archive`エンドポイントは実装済みだが、呼び出しの自動化・cron化は未着手)。

**English**: Features added today: (1) admin-only AI priority numbering (#1-3), (2) automatic grading for the four-nines puzzle, (3) own API key now excludes the shared web AI (exclusive use), (4) added Thai/Vietnamese/Filipino/Burmese/Kurdish/Turkish/Romansh as learn languages (with cultural tips),
(5) persisted learn-target/reply-lang/level across PC/phone/tablet, (6) Google Images links in topic guides, (7) automatic Google-search grounding when text/voice/translation/AI-knowledge confidence is low (with a visible reason), (8) 3/4-language simultaneous hybrid mode,
(9) fixed "today's news" always failing on the public web version, now picks the country from the question's language, (10) per-country news digest database (3h TTL) with retrieval timestamps on each item, (11) archiving of news older than 8 days out of the live DB into a local Markdown file
(actual GitHub push not yet automated — deliberately not giving the always-running server process write credentials; the real push will be done manually via Claude Code), (12) auto level step-down on "too difficult/simpler please", (13) auto-enabling Google/GitHub search on "latest info" phrasing.
**Not done yet**: actually pushing the archive to GitHub, and scheduling/cron automation for `news_prune_archive`.

## HANDOFF追記(2026-09-22、多言語版) / Multilingual handoff addendum

**简体中文**: 今天新增的功能:(1)管理员专用的AI优先级编号(#1-3),(2)"四个9"数学谜题自动评分(标准化全角/半角运算符及日语表达,只忘记括号记为半对,完全忘记÷9记为错误),
(3)设置自己的API密钥后不再与网页版共享AI并用(优先且排他使用自己的密钥),(4)新增泰语、越南语、菲律宾语、缅甸语、库尔德语、土耳其语、罗曼什语作为学习语言(附文化及敬语小知识),
(5)学习语言/回复语言/等级设置可跨PC、手机、平板保存,(6)话题指南中新增Google图片搜索链接,(7)当文字输入/语音输入/翻译/AI自身知识置信度低时自动通过Google搜索核实(并向用户说明三种触发原因),
(8)支持3~4种语言同时混合显示(hybrid3/hybrid4),(9)修复了公开网页版"今天的新闻"功能一直失败的问题(新增`/openenglish.v1.News/For?country=...`,根据提问语言判断国家),
(10)按国家分类的新闻摘要数据库(TTL 3小时,`data/news_by_country.json`)并记录检索/发布日期(`retrieved_at_unix`),(11)将8天以上的旧新闻从活跃数据库中清除并归档为Markdown文件
(实际推送到GitHub的部分本次尚未实现——刻意不给常驻运行的服务器进程赋予GitHub写入权限,实际推送将来通过Claude Code手动完成),
(12)当用户说"简单一点"或"太难了"时自动降低一级难度,并附带母语者表达建议,(13)检测到"想要最新信息"的语气时自动启用Google搜索与GitHub调查。
**尚未完成**: 实际推送新闻归档到GitHub、以及`news_prune_archive`的定时/自动化执行。

**繁體中文**: 今天新增的功能:(1)管理員專用的AI優先順序編號(#1-3),(2)「四個9」數學謎題自動評分(標準化全形/半形運算子及日語表達,只忘記括號記為半對,完全忘記÷9記為錯誤),
(3)設定自己的API金鑰後不再與網頁版共用AI並用(優先且排他使用自己的金鑰),(4)新增泰語、越南語、菲律賓語、緬甸語、庫德語、土耳其語、羅曼什語作為學習語言(附文化及敬語小知識),
(5)學習語言/回覆語言/等級設定可跨PC、手機、平板保存,(6)話題指南中新增Google圖片搜尋連結,(7)當文字輸入/語音輸入/翻譯/AI自身知識信心度低時自動透過Google搜尋核實(並向使用者說明三種觸發原因),
(8)支援3~4種語言同時混合顯示(hybrid3/hybrid4),(9)修復了公開網頁版「今天的新聞」功能一直失敗的問題(新增`/openenglish.v1.News/For?country=...`,依提問語言判斷國家),
(10)依國家分類的新聞摘要資料庫(TTL 3小時,`data/news_by_country.json`)並記錄檢索/發布日期(`retrieved_at_unix`),(11)將8天以上的舊新聞從活躍資料庫中清除並歸檔為Markdown檔案
(實際推送到GitHub的部分本次尚未實作——刻意不給常駐運行的伺服器行程賦予GitHub寫入權限,實際推送將來透過Claude Code手動完成),
(12)當使用者說「簡單一點」或「太難了」時自動降低一級難度,並附帶母語者表達建議,(13)偵測到「想要最新資訊」的語氣時自動啟用Google搜尋與GitHub調查。
**尚未完成**: 實際推送新聞歸檔到GitHub、以及`news_prune_archive`的排程/自動化執行。

**Français**: Fonctionnalités ajoutées aujourd'hui : (1) numérotation de priorité IA réservée aux admins (#1-3), (2) notation automatique du puzzle des « quatre 9 » (normalisation des opérateurs pleine/demi-chasse et des expressions japonaises ; oubli des parenthèses seul = à moitié correct, oubli complet de ÷9 = incorrect),
(3) l'utilisation de sa propre clé API exclut désormais l'IA partagée du site web (usage exclusif de sa propre clé), (4) ajout du thaï, vietnamien, philippin, birman, kurde, turc et romanche comme langues d'apprentissage (avec notes culturelles),
(5) persistance des préférences (langue cible, langue de réponse, niveau) sur PC/mobile/tablette, (6) liens de recherche d'images Google dans les guides thématiques, (7) recherche Google automatique lorsque la confiance dans la saisie texte/vocale/traduction/connaissance de l'IA est faible (raison affichée à l'utilisateur),
(8) mode hybride 3/4 langues simultané (hybrid3/hybrid4), (9) correction du bug où « les nouvelles du jour » échouaient toujours sur le site public (nouvelle route `/openenglish.v1.News/For?country=...`, pays déterminé par la langue de la question),
(10) base de données d'actualités par pays (TTL 3h, `data/news_by_country.json`) avec horodatage de récupération (`retrieved_at_unix`), (11) archivage des actualités de plus de 8 jours vers un fichier Markdown local
(le push GitHub réel n'est pas encore automatisé — décision délibérée de ne pas donner d'identifiants d'écriture GitHub au processus serveur permanent ; le push sera fait manuellement via Claude Code), (12) rétrogradation automatique du niveau sur demande explicite (« plus simple », « trop difficile ») avec conseils de formulation naturelle,
(13) activation automatique de la recherche Google/GitHub sur détection d'une intention « informations les plus récentes ».
**Non terminé** : push réel de l'archive vers GitHub, automatisation planifiée de `news_prune_archive`.

**Deutsch**: Heute hinzugefügte Funktionen: (1) nur für Admins sichtbare KI-Prioritätsnummerierung (#1-3), (2) automatische Bewertung des „Vier-Neunen"-Rätsels (Normalisierung von Voll-/Halbbreiten-Operatoren und japanischen Ausdrücken; nur vergessene Klammern = halb richtig, komplett vergessenes ÷9 = falsch),
(3) eigener API-Schlüssel schließt die gemeinsame Web-KI nun aus (exklusive Nutzung des eigenen Schlüssels), (4) Thailändisch, Vietnamesisch, Filipino, Birmanisch, Kurdisch, Türkisch und Rätoromanisch als Lernsprachen hinzugefügt (mit kulturellen Hinweisen),
(5) Speicherung von Zielsprache/Antwortsprache/Niveau geräteübergreifend (PC/Handy/Tablet), (6) Google-Bildersuche-Links in Themenführern, (7) automatische Google-Suchabsicherung bei geringer Konfidenz bei Text-/Spracheingabe/Übersetzung/KI-Wissen (Grund wird dem Nutzer angezeigt),
(8) gleichzeitiger 3/4-Sprachen-Hybridmodus (hybrid3/hybrid4), (9) Fehlerbehebung: „heutige Nachrichten" funktionierten auf der öffentlichen Website nie (neue Route `/openenglish.v1.News/For?country=...`, Land wird anhand der Fragesprache bestimmt),
(10) länderspezifische Nachrichten-Datenbank (TTL 3h, `data/news_by_country.json`) mit Abrufzeitstempel (`retrieved_at_unix`), (11) Archivierung von Nachrichten älter als 8 Tage aus der Live-DB in eine lokale Markdown-Datei
(tatsächlicher GitHub-Push noch nicht automatisiert — bewusste Entscheidung, dem dauerhaft laufenden Serverprozess keine GitHub-Schreibrechte zu geben; der eigentliche Push erfolgt später manuell über Claude Code), (12) automatische Niveau-Herabstufung bei „einfacher bitte"/„zu schwer" mit Hinweisen zu natürlicher Ausdrucksweise,
(13) automatische Aktivierung der Google-/GitHub-Suche bei erkannter „aktuellste Informationen"-Absicht.
**Noch nicht erledigt**: tatsächlicher Push des Archivs zu GitHub, geplante/automatisierte Ausführung von `news_prune_archive`.

**ภาษาไทย**: ฟีเจอร์ที่เพิ่มวันนี้: (1) การจัดลำดับความสำคัญ AI แบบใส่หมายเลข (#1-3) สำหรับผู้ดูแลระบบเท่านั้น (2) การให้คะแนนอัตโนมัติสำหรับปริศนา "เลข 9 สี่ตัว" (ปรับเครื่องหมายเต็ม/ครึ่งความกว้างและคำภาษาญี่ปุ่นให้เท่ากัน ลืมเฉพาะวงเล็บ = ถูกครึ่งหนึ่ง ลืม ÷9 ทั้งหมด = ผิด)
(3) เมื่อตั้งค่าคีย์ API ของตนเองแล้ว จะไม่ใช้ AI ที่แชร์บนเว็บร่วมด้วย (ใช้คีย์ของตนเองแบบเอกสิทธิ์) (4) เพิ่มภาษาไทย เวียดนาม ฟิลิปปินส์ พม่า เคิร์ด ตุรกี และโรมันช์ เป็นภาษาที่เรียนได้ (พร้อมข้อมูลวัฒนธรรม)
(5) บันทึกการตั้งค่าภาษาที่เรียน/ภาษาตอบกลับ/ระดับ ข้ามอุปกรณ์ PC/มือถือ/แท็บเล็ต (6) ลิงก์ค้นหารูปภาพ Google ในคู่มือหัวข้อ (7) เปิดใช้การค้นหา Google อัตโนมัติเมื่อความมั่นใจในการพิมพ์/เสียง/การแปล/ความรู้ของ AI ต่ำ (แสดงเหตุผลให้ผู้ใช้เห็น)
(8) โหมดผสมหลายภาษาพร้อมกัน 3-4 ภาษา (hybrid3/hybrid4) (9) แก้ไขบั๊กที่ฟีเจอร์ "ข่าววันนี้" ใช้งานไม่ได้เลยบนเว็บสาธารณะ (เพิ่มเส้นทาง `/openenglish.v1.News/For?country=...` เลือกประเทศตามภาษาของคำถาม)
(10) ฐานข้อมูลข่าวสรุปรายประเทศ (TTL 3 ชั่วโมง `data/news_by_country.json`) พร้อมบันทึกเวลาดึงข้อมูล (`retrieved_at_unix`) (11) เก็บถาวรข่าวที่เก่ากว่า 8 วันออกจากฐานข้อมูลไปเป็นไฟล์ Markdown
(ยังไม่ได้ทำการ push ไปยัง GitHub จริง — เป็นการตัดสินใจโดยเจตนาที่จะไม่ให้สิทธิ์เขียน GitHub แก่โพรเซสเซิร์ฟเวอร์ที่ทำงานตลอดเวลา การ push จริงจะทำผ่าน Claude Code ในภายหลัง) (12) ลดระดับความยากอัตโนมัติเมื่อผู้ใช้พูดว่า "ง่ายกว่านี้" หรือ "ยากเกินไป" พร้อมคำแนะนำสำนวนแบบเจ้าของภาษา
(13) เปิดใช้การค้นหา Google/GitHub อัตโนมัติเมื่อตรวจพบความต้องการ "ข้อมูลล่าสุด"
**ยังไม่เสร็จ**: การ push คลังข่าวจริงไปยัง GitHub และระบบอัตโนมัติ/ตั้งเวลาสำหรับ `news_prune_archive`

## 2026-09-29の更新: チャット入力欄の複数行化+AI先生プログラミング講座+VS Code companion拡張機能

- **チャット入力欄**: `<input>`(1行)から`<textarea rows="3">`へ変更。Enter単体で送信、Shift+Enterで改行(Claude等と同じ操作感)。
- **AI先生プログラミング講座**: チャットで「Pythonを学びたい」のように言語/フレームワーク名+学習意図を書くと、AI先生として変数・クラス・for文・代表的なアルゴリズム10種(線形探索・二分探索・バブルソート・クイックソート・マージソート・再帰・フィボナッチ・BFS・DFS・FizzBuzz)・グローバル変数を避ける理由(メリデメ両方)・言語自体のメリデメを解説します。内容はaruaru-llmの生成に頼らず人手で確認済みの固定テキストを使用し、Google検索(設定済みの場合)で公式サイト・入門ブログ・GitHubへの参考リンクを安全に添えます(対応言語: Python/JavaScript/TypeScript/Rust/Go/Java、今後拡充予定)。
- **新規 `vscode-extension/`(open-english Companion)**: VS Code内でレッスン音声を再生でき、ローカルの[open-audio-sr](https://github.com/aon-co-jp/open-audio-sr)サービスへ送って高音質化もできる薄いクライアント拡張機能。Microsoft Live Shareを同梱し、AI先生/生徒の色分け編集ビジュアライザ(誰がどこを書いたか・次に編集予定のエリア・今編集中のエリアを色分け表示)も搭載。詳細は[vscode-extension/README.md](vscode-extension/README.md)を参照。型検査のみ確認済みで、VS Code拡張機能開発ホストでの実クリック確認・Marketplace公開はこの環境では未実施です。

詳細な経緯はCLAUDE.mdのHANDOFF(2026-09-29)を参照してください。

## 2026-09-29続きの更新: 相談型開発機能(希望者のみ)+maidcafe-programming-school新設

- **相談型開発(希望者のみ)**: チャットで、ニュース記事・フリーランス案件などの長文またはURLを貼り、「一緒に開発したい」のように明示的に意思表示すると、AI先生が一緒にアプリ/サイトの企画を考えるたたき台を提示します(意思表示が無ければ発火しません=常に希望した場合のみ)。URL先の本文はブラウザの制約上自動取得できないため、その旨を伝えた上で本文の貼り付けをお願いする設計です。
- **[aon-co-jp/maidcafe-programming-school](https://github.com/aon-co-jp/maidcafe-programming-school)を新規作成**: open-englishと連携するプログラミング×語学学習スクールの構想と、コーセラを参考にしたデータサイエンティスト育成カリキュラムの資料をまとめています。

詳細はCLAUDE.mdのHANDOFF(2026-09-29続き)を参照してください。

## 2026-09-29続き2の更新: maidcafe-programming-schoolカリキュラムの自動接続

- **データサイエンティスト育成カリキュラムの自動案内**: チャットで「データサイエンティストになりたい」のように書くと、[aon-co-jp/maidcafe-programming-school](https://github.com/aon-co-jp/maidcafe-programming-school)のカリキュラムデータ(Coursera参考の主要プログラム+実務3領域)を自動で案内し、Python基礎講座も続けて提示します(以前は資料のみで未接続でしたが、実際に接続しました)。
- VS Code拡張機能(open-english Companion)に、日本語言語パック・Prettier(整形ショートカット`Ctrl+Shift+I`付き)をおすすめ同梱として追加しました。

詳細はCLAUDE.mdのHANDOFF(2026-09-29続き2)を参照してください。

## 2026-09-30の更新: 基本的なWEBサイト開発コース新設

- **基本的なWEBサイト開発コース**: チャットで「Laravelを学びたい」「FastAPIを学びたい」「Rust + Poemを学びたい」のように書くと、[aon-co-jp/maidcafe-programming-school](https://github.com/aon-co-jp/maidcafe-programming-school)のカリキュラムデータ(PHP+Laravel / Python+FastAPI / Rust+Poem・RPoemの3スタック)を自動で案内します。スタック名を書かず「webサイト開発を学びたい」と書くと3択の概要を案内します。いずれも共通のフロントエンド(HTML5+CSS3+TypeScript)とデータベース(aruaru-db)を組み合わせます。

詳細はCLAUDE.mdのHANDOFF(2026-09-30)を参照してください。

## 2026-09-30続き3の更新: 非公開アーカイブリポジトリのローテーション機構

DATABASEに蓄積するデータ(ニュースDB・aruaru-db実データ)が溢れる前に、非公開のGitHubリポジトリを予測的にローテーションする仕組み(`scripts/archive-rotate.mjs`)を新設しました。既定800MBの80%に達したら次のリポジトリを先行作成、100%に達したら実際に切り替えます。新規に[aon-co-jp/open-english-news-archive](https://github.com/aon-co-jp/open-english-news-archive)(非公開)を作成しました。詳細はCLAUDE.mdのHANDOFF(2026-09-30続き3)を参照してください。

## 2026-09-30続き4の更新: ニュースアーカイブの実push処理+GitHub容量制限の毎朝クロール

DATABASEに蓄積するデータが溢れる前に非公開GitHubリポジトリへ退避する仕組みを、実際に動くところまで実装しました。

- `scripts/archive-news-to-github.sh`: 8日超の古いニュースを[aon-co-jp/open-english-news-archive](https://github.com/aon-co-jp/open-english-news-archive)(非公開)へ実際にpushします。VPS上で`news-archive-push.timer`により毎日03:15に自動実行されます。
- `scripts/fetch-github-limits.sh`: GitHub公式の容量制限を毎朝06:00に自動クロールし、`github-limits.json`(ローテーション閾値の根拠)が古くなっていないか確認します(VPS上の`github-limits-check.timer`)。

実機テスト済み(擬似データでの実際のpush・ファイル作成まで確認)。詳細・正直な開示(gh CLI認証失効への対応、ドキュメントクロールの既知の限界)はCLAUDE.mdのHANDOFF(2026-09-30続き4)を参照してください。

## お引越し(VPS・PCの作り直し) / Migration (rebuilding a VPS or PC)

**日本語**: アプリ(PC/スマホ/タブレット)をアンインストールしても、知識データはWEB側(VPS)とGitHub(`data/knowledge/knowledge.json`)に残り、再インストール後の初回起動で自動的に戻ります。VPSを作り直す場合も、aruaru-llmがGitHubから知識を復元します。手順は[`PORTING.md`](PORTING.md)「お引越し」節。

**English**: Uninstalling the PC / phone / tablet app loses nothing: the knowledge data stays on the web side (VPS) and in GitHub (`data/knowledge/knowledge.json`), and returns automatically on the first launch after reinstalling. If the VPS is rebuilt, aruaru-llm restores it from GitHub. Steps: "Migration" in [`PORTING.md`](PORTING.md).

## JSON処理の使用方針: `parse_secure_sonic`(速い型+安全)と`sonic-rs`は使える所では全て使う(2026-10-14、ユーザー指示)
正本は[`RS-JSON`](https://github.com/aon-co-jp/RS-JSON)(`README.md`・`PORTING.md`)。

**方針**: JSONを読む所は、使える所では**全て** `rust-json`(RS-JSON)の `parse_secure_sonic`(`fast`機能、結果は`sonic_rs::Value`)を使う。
`sonic-rs` を直接使える所(型付き構造体への読み込みなど)も同様。使えない所は `parse_secure`(結果は`serde_json::Value`)を使う。
外部から来る信頼できない入力(HTTP本文・ネットワーク越しのファイル・アップロード)は、**必ずサイズ・深さ・重複キーの上限つき**で読む。

**実測(7 MB・4万件)**: `serde_json` 200 ms / `parse_secure` 217 ms / **`parse_secure_sonic` 83 ms(約2.4倍速い、防御込み)** / `sonic-rs`そのまま 33 ms(約6倍、防御なし)。
`serde_json::Value`に読む限りSIMDでもほぼ速くならない(188 ms)。**速さの源は、結果を連続した領域に詰め込む値の型**。

**使える所 / 使えない所**
- ✅ 読み取り中心で、JSONを大きく・頻繁に読む所(キャッシュJSON、設定、APIの応答、ログ、インデックス)。
- ✅ 外部からの入力の入口(速さより防御が目的。`parse_secure`でも可)。
- ⚠️ `serde_json::Value`を関数間で受け渡している既存コードは、型を`sonic_rs::Value`に直す書き換えが要る(`JsonValueTrait`/`JsonContainerTrait`のメソッド)。書き換えずに`serde_json::Value`へ読むと速くならない。
- ❌ WASM(`rust_json::light`、依存ゼロ)、PHP/JavaScript側のJSON処理(Rustの部品は使えない)。
- 注意: 依存先の`sonic-rs`は内部で`unsafe`を使う(自前コードに`unsafe`は無い)。小さなJSON(数KB)では体感差が出ない。速度目的の書き換えは、実測で効く所から。

**導入**: `Cargo.toml`に `rust-json = { path = "../RS-JSON", features = ["fast"] }`。使用例は`RS-JSON/README.md`。

**このリポジトリでの適用状況**: 未適用(方針のみ)。コードの切り替えは、JSONを大きく・頻繁に読む所から実測して順に行う。

---

作者 / Author: MASAHIRO ISHIZUKA (https://github.com/aon-co-jp)

## API 方針: REST 全廃・gRPC / Connect へ (2026-11-04)

### 日本語
- **REST は全廃する。新しい API は REST で作らない。** ブラウザや `curl` から呼ぶ API は **Connect の単純呼び出し**(`POST /<パッケージ>.<Service>/<Method>`、`content-type: application/json`、本文は JSON)、サービス間は **gRPC / gRPC-web**(RPoem の管理API `open_runo.admin.v1.Admin` と同じ流儀)。ストリーミングは、必要になってから。
- **既存の REST は、触るときに順に移す。** 移したら旧 REST の経路は消す。移行が終わるまで残るが、**新規には追加しない**。
- **JSON は RS-JSON に統一**する(読み込みは `from_str_secure` / `parse_secure` でサイズ・深さ・重複キーの上限つき、書き出しは `rust_json::fast`)。ブラウザの WASM に `prost` は入れない(サイズが増えるため)。
- **例外(自分たちの API ではなく、相手の規格が決めているもの)**: ACME、OAuth/OIDC のコールバック、第三者(GitHub など)からの Webhook、ヘルスチェック、静的ファイル配信、OTLP など。これらは規格どおりの HTTP を受ける。
- 参考実装: `RPoem`(`open_runo.admin.v1.Admin`)、`open-easy-web`(`server/src/connect.rs`、`proto/open_easy_web/admin/v1/admin.proto`)。
- ※ このリポジトリのコードが既に方針どおりかどうかは、各リポジトリの現状による。この節は方針の記録であり、コードの変更を意味しない。

### English
- **REST is being abolished. New APIs are not built as REST.** APIs called from browsers or `curl` use **Connect unary calls** (`POST /<package>.<Service>/<Method>`, `content-type: application/json`, JSON body); service-to-service calls use **gRPC / gRPC-web** (the same style as RPoem's admin API `open_runo.admin.v1.Admin`). Streaming only when it is actually needed.
- **Existing REST endpoints are migrated one by one, when they are touched.** The old REST route is removed once migrated. Until migration is finished they remain, but **no new ones are added**.
- **JSON is unified on RS-JSON**: reading with `from_str_secure` / `parse_secure` (size, depth and duplicate-key limits), writing with `rust_json::fast`. `prost` is not put into browser WASM (it would grow the binary).
- **Exceptions (shapes dictated by someone else's standard, not our own API)**: ACME, OAuth/OIDC callbacks, webhooks from third parties (e.g. GitHub), health checks, static file serving, OTLP, and so on. These accept plain HTTP as the standard requires.
- Reference implementations: `RPoem` (`open_runo.admin.v1.Admin`) and `open-easy-web` (`server/src/connect.rs`, `proto/open_easy_web/admin/v1/admin.proto`).
- Note: whether the code in a given repository already follows this policy depends on that repository. This section records the policy; it does not mean the code has been changed.

### Deutsch (KI-Übersetzung, redaktionell überarbeitet; noch nicht von Muttersprachlern geprüft)
- **REST wird vollständig abgeschafft; neue APIs entstehen nicht mehr als REST.** APIs, die aus dem Browser oder per `curl` aufgerufen werden, verwenden **unäre Connect-Aufrufe** (`POST /<Paket>.<Service>/<Methode>`, `content-type: application/json`, JSON-Body). Zwischen Diensten kommen **gRPC bzw. gRPC-web** zum Einsatz, im selben Stil wie die Admin-API von RPoem (`open_runo.admin.v1.Admin`). Streaming wird erst ergänzt, wenn es tatsächlich gebraucht wird.
- **Bestehende REST-Endpunkte werden schrittweise umgestellt, und zwar immer dann, wenn man ohnehin an ihnen arbeitet.** Sobald ein Endpunkt umgestellt ist, wird die alte REST-Route entfernt. Bis zum Abschluss der Migration bleiben die übrigen bestehen, es werden aber **keine neuen mehr hinzugefügt**.
- **JSON wird einheitlich über RS-JSON verarbeitet**: Gelesen wird mit `from_str_secure` bzw. `parse_secure` (mit Obergrenzen für Größe, Verschachtelungstiefe und doppelte Schlüssel), geschrieben mit `rust_json::fast`. `prost` wird nicht in das Browser-WASM aufgenommen, da es die Datei vergrößern würde.
- **Ausnahmen (Schnittstellen, deren Form ein fremder Standard vorgibt und die nicht zu unserer eigenen API gehören)**: ACME, OAuth/OIDC-Callbacks, Webhooks von Drittanbietern (z. B. GitHub), Health-Checks, die Auslieferung statischer Dateien, OTLP und Ähnliches. Diese nehmen, wie vom jeweiligen Standard verlangt, gewöhnliches HTTP entgegen.
- Referenzimplementierungen: `RPoem` (`open_runo.admin.v1.Admin`) und `open-easy-web` (`server/src/connect.rs`, `proto/open_easy_web/admin/v1/admin.proto`).
- Hinweis: Ob der Code eines einzelnen Repositorys diese Richtlinie bereits erfüllt, hängt vom jeweiligen Repository ab. Dieser Abschnitt dokumentiert lediglich die Richtlinie; er besagt nicht, dass der Code schon angepasst wurde.

### Русский (перевод выполнен с помощью ИИ и отредактирован; носителями языка пока не проверен)
- **От REST мы полностью отказываемся; новые API больше не создаются в стиле REST.** API, к которым обращаются из браузера или через `curl`, используют **унарные вызовы Connect** (`POST /<пакет>.<Service>/<Method>`, `content-type: application/json`, тело запроса — JSON). Для взаимодействия между сервисами применяются **gRPC и gRPC-web** — в том же стиле, что и административный API RPoem (`open_runo.admin.v1.Admin`). Потоковая передача данных добавляется лишь тогда, когда в ней действительно возникает необходимость.
- **Существующие REST-эндпоинты переводятся поэтапно — по мере того, как с ними приходится работать.** После перевода старый REST-маршрут удаляется. Пока миграция не завершена, оставшиеся эндпоинты сохраняются, но **новые не добавляются**.
- **Работа с JSON унифицирована на основе RS-JSON**: чтение — через `from_str_secure` или `parse_secure` (с ограничениями на размер, глубину вложенности и повторяющиеся ключи), запись — через `rust_json::fast`. `prost` в браузерный WASM не включается, поскольку это увеличило бы размер файла.
- **Исключения (интерфейсы, форму которых определяет чужой стандарт, а не наш собственный API)**: ACME, обратные вызовы OAuth/OIDC, вебхуки сторонних сервисов (например, GitHub), проверки работоспособности, раздача статических файлов, OTLP и тому подобное. Такие интерфейсы принимают обычный HTTP, как того требует соответствующий стандарт.
- Эталонные реализации: `RPoem` (`open_runo.admin.v1.Admin`) и `open-easy-web` (`server/src/connect.rs`, `proto/open_easy_web/admin/v1/admin.proto`).
- Примечание: соответствует ли код конкретного репозитория этой политике, зависит от самого репозитория. Данный раздел лишь фиксирует политику и не означает, что код уже изменён.

## API 方針の補足: 用語の整理と使い分け (2026-11-04)

### 日本語
**1つに統一するものではなく、別の層の話です。** 「REST の代わり」になるのは Connect・gRPC・GraphQL だけで、WASM は画面を作る技術です。

| 用語 | 何か | REST の代わりか |
|---|---|---|
| REST | URL と HTTP メソッドで操作を表す API の作り方 | 全廃する側 |
| **Connect** | `POST /サービス名/メソッド名` に JSON を送る形式。`curl` でもブラウザの `fetch` でも呼べる | はい(**採用**) |
| **gRPC** | 同じ「サービス/メソッド」の考え方を、バイナリ(protobuf)と HTTP/2 で行う形式。速く、ストリーミングも得意 | はい(**サービス同士に採用**) |
| gRPC-web | gRPC のブラウザ向けの変形版 | はい(必要なら) |
| GraphQL | 欲しい項目を問い合わせる形式 | 一部だけ(**問い合わせ(読み取り)専用**) |
| WASM | Rust をブラウザの中で動かす仕組み | いいえ(画面を作る技術) |

- **ブラウザの画面や `curl` から呼ぶ API は Connect**(POST、JSON を RS-JSON で読み書き)。ブラウザの WASM は素の gRPC を話せず、Connect なら `fetch` のままで、`prost` を足さずに済む(画面のサイズも増えない)。
- **サービス同士の通信(サーバー間、重い処理、ストリーミング)は gRPC。** 多くは Connect で足りるので、ストリーミングが必要になった所だけ gRPC に上げる。
- **GraphQL は、まとめて問い合わせたいときの読み取り専用。** 書き込み(操作)には使わない。
- **WASM は画面を作る技術として、そのまま使う。** 画面から呼ぶ API が Connect になっただけ。
- 外部の規格が形を決めるもの(ACME、OAuth のコールバック、第三者の Webhook、ヘルスチェック、静的ファイル、OTLP)は、規格どおりの HTTP のまま。
- **迷ったら Connect。**

### English
**These are not alternatives to unify; they sit at different layers.** Only Connect, gRPC and GraphQL can replace REST; WASM is a way to build the UI.

| Term | What it is | Replaces REST? |
|---|---|---|
| REST | API style that expresses operations through URLs and HTTP methods | The thing being abolished |
| **Connect** | `POST /Service/Method` with a JSON body; callable from `curl` and from a browser `fetch` | Yes (**adopted**) |
| **gRPC** | The same service/method idea over binary (protobuf) and HTTP/2; fast, good at streaming | Yes (**for service-to-service**) |
| gRPC-web | A browser-friendly variant of gRPC | Yes (if needed) |
| GraphQL | A query language: ask for exactly the fields you want | Partly (**read-only queries**) |
| WASM | Runs Rust inside the browser | No (a UI technology) |

- **APIs called from browser screens or `curl` use Connect** (POST, JSON read and written with RS-JSON). Browser WASM cannot speak plain gRPC; with Connect it stays a `fetch`, and `prost` is not needed (the binary does not grow).
- **Service-to-service calls (server to server, heavy work, streaming) use gRPC.** Connect is enough in most places; move a call to gRPC only where streaming is actually needed.
- **GraphQL is read-only**, for queries that gather several pieces of data. It is not used for writes (operations).
- **WASM stays as the way to build the UI.** The API it calls simply became Connect.
- Interfaces whose shape an outside standard dictates (ACME, OAuth callbacks, third-party webhooks, health checks, static files, OTLP) stay plain HTTP.
- **When in doubt, use Connect.**

### Deutsch (KI-Übersetzung, sprachlich überarbeitet; noch nicht von Muttersprachlern geprüft)
**Es geht nicht darum, eine einzige Technik auszuwählen – die Begriffe liegen auf unterschiedlichen Ebenen.** Als Ersatz für REST kommen nur Connect, gRPC und GraphQL in Frage; WASM dagegen ist eine Technik, mit der die Benutzeroberfläche gebaut wird.

| Begriff | Was ist das? | Ersatz für REST? |
|---|---|---|
| REST | Ein API-Stil, bei dem Operationen über URLs und HTTP-Methoden ausgedrückt werden | wird abgeschafft |
| **Connect** | `POST /Dienst/Methode` mit JSON im Body; aufrufbar mit `curl` ebenso wie mit `fetch` im Browser | ja (**gewählt**) |
| **gRPC** | Dasselbe Prinzip aus Dienst und Methode, aber über binäres protobuf und HTTP/2; schnell und gut für Streaming geeignet | ja (**zwischen Diensten**) |
| gRPC-web | Eine für den Browser angepasste Variante von gRPC | ja (bei Bedarf) |
| GraphQL | Abfragesprache, mit der man genau die benötigten Felder anfordert | teilweise (**nur für lesende Abfragen**) |
| WASM | Führt Rust-Code direkt im Browser aus | nein (Technik für die Oberfläche) |

- **APIs, die von Browseroberflächen oder per `curl` aufgerufen werden, verwenden Connect** (POST; JSON wird mit RS-JSON gelesen und geschrieben). WASM im Browser kann kein reines gRPC sprechen. Mit Connect bleibt es bei einem gewöhnlichen `fetch`, und `prost` ist nicht nötig – die WASM-Datei wird dadurch nicht größer.
- **Für die Kommunikation zwischen Diensten (Server zu Server, rechenintensive Aufgaben, Streaming) wird gRPC eingesetzt.** In den meisten Fällen reicht Connect aus; auf gRPC wird nur dort umgestellt, wo Streaming tatsächlich gebraucht wird.
- **GraphQL dient ausschließlich lesenden Abfragen**, wenn mehrere Informationen gebündelt abgefragt werden sollen. Für Schreibzugriffe (Operationen) wird es nicht verwendet.
- **WASM bleibt die Technik für die Oberfläche.** Geändert hat sich lediglich, dass die aufgerufene API nun auf Connect beruht.
- Schnittstellen, deren Form durch einen externen Standard festgelegt ist (ACME, OAuth-Callbacks, Webhooks von Drittanbietern, Health-Checks, statische Dateien, OTLP), bleiben gewöhnliches HTTP.
- **Im Zweifel: Connect.**

### Русский (перевод выполнен с помощью ИИ и литературно отредактирован; носителями языка пока не проверен)
**Это не варианты, из которых нужно выбрать один, а технологии разных уровней.** Заменить REST могут только Connect, gRPC и GraphQL; WASM же — это способ создания пользовательского интерфейса.

| Термин | Что это | Заменяет REST? |
|---|---|---|
| REST | Стиль построения API, при котором операции выражаются через URL и HTTP-методы | отменяется |
| **Connect** | `POST /Сервис/Метод` с телом в формате JSON; вызывается как из `curl`, так и из браузерного `fetch` | да (**выбран**) |
| **gRPC** | Тот же принцип «сервис — метод», но поверх двоичного формата protobuf и HTTP/2; работает быстро и хорошо подходит для потоковой передачи | да (**для связи между сервисами**) |
| gRPC-web | Адаптированный для браузера вариант gRPC | да (при необходимости) |
| GraphQL | Язык запросов: клиент запрашивает ровно те поля, которые ему нужны | частично (**только запросы на чтение**) |
| WASM | Позволяет выполнять код на Rust прямо в браузере | нет (технология для интерфейса) |

- **API, которые вызываются из браузерных интерфейсов или через `curl`, строятся на Connect** (POST; JSON читается и записывается через RS-JSON). Браузерный WASM не умеет работать с «чистым» gRPC. С Connect достаточно обычного `fetch`, а `prost` не требуется — размер WASM-файла не увеличивается.
- **Для обмена между сервисами (сервер — сервер, ресурсоёмкие задачи, потоковая передача) применяется gRPC.** В большинстве случаев достаточно Connect; на gRPC переходят только там, где потоковая передача действительно необходима.
- **GraphQL используется только для чтения**, когда нужно получить сразу несколько связанных данных. Для записи (операций) он не применяется.
- **WASM по-прежнему остаётся технологией для интерфейса.** Изменилось лишь то, что вызываемый им API теперь построен на Connect.
- Интерфейсы, форма которых задана внешним стандартом (ACME, обратные вызовы OAuth, вебхуки сторонних сервисов, проверки работоспособности, статические файлы, OTLP), остаются обычным HTTP.
- **Если есть сомнения — выбирайте Connect.**


## 世界情勢Q&A: 類義語と学習 / News Q&A: similar words and learning (2026-11-19)

**日本語**: 保存した記事に合うものが無いとき、「戦争」と「紛争」のような**似た言葉**で探し直します。見つかったときは、そう書いてお知らせします。回答できなかった質問から辞書を育てる**学習機能**もありますが、**初期設定はOFF**です。ONにできるのは、インストールした本人のPCだけです。保存するのは言葉と回数だけで、質問の文は保存しません。公開サーバーでは動きません。

**English**: If no saved news article matches your question, the app tries **similar words**, like "war" and "conflict". When it finds something this way, it tells you. There is also a **learning feature** that grows the word list from questions the app could not answer. It is **off by default**. Only the person who installed the app on their own PC can turn it on. It saves only words and counts, never your question. It does not run on public servers.
> 📌 **aruaru-llm 呼び出しの Connect 化(2026-11-05)**: aruaru-llm の REST 全廃に合わせ、呼び出しを `POST /aruaru_llm.v1.Llm/<Method>`(JSON)へ変更。詳細は [CLAUDE.md](CLAUDE.md) 末尾・[PORTING.md](PORTING.md) 末尾。VPS 反映は aruaru-llm の main マージと同時(片方だけだと 404)。Kotlin(PhoneAccelWorker)は`gradlew :app:compilePhoneDebugKotlin`でコンパイル成功(2026-11-05、実機は未確認)。

## 引き継ぎ・再開 / Hand-off and resume (2026-11-15)

**日本語**: メイド/執事の先生の応対と知識の自動復元の本体は`aruaru-llm`側。このリポジトリは`web/app.js`の`personaPromptText()`と、`/openenglish.v1.Persona/Prompt`・`/openenglish.v1.Knowledge/Export`の中継(v0.8.14以降、Android/PC版は`v*`タグでリリース)。再開用メッセージは[`PORTING.md`](PORTING.md)末尾。
**English**: The persona and the automatic knowledge restore live mostly in `aruaru-llm`. This repo holds `personaPromptText()` in `web/app.js` and the relays for `/openenglish.v1.Persona/Prompt` and `/openenglish.v1.Knowledge/Export` (v0.8.14 onward; Android/PC builds ship via `v*` tags). Resume message: end of [`PORTING.md`](PORTING.md).
**日本語(追記)**: Windowsインストーラーの実機試験とaruaru-llm v0.2.5の公開(Connect版)を完了。詳細・再開手順は[`PORTING.md`](PORTING.md)末尾。
**English (addendum)**: The Windows installer was tested on a real PC and aruaru-llm v0.2.5 (Connect build) was published. Details and resume steps: end of [`PORTING.md`](PORTING.md).

---

## 引っ越し用メモ(2026-11-18)/ Hand-off for moving accounts
- **リポジトリ名 / Repository names**: 正式名は [`aon-co-jp/maid-cafe-english`](https://github.com/aon-co-jp/maid-cafe-english)。旧名 [`aon-co-jp/open-english`](https://github.com/aon-co-jp/open-english) も永久に残り、**リリースのタグは旧 `open-english` に push**(CI が新リポジトリへミラー)。作業クローンは `F:\open-english-connect`(`F:\open-english` には触れない)。 / Canonical name is `maid-cafe-english`; the old `open-english` is kept forever and **release tags are pushed to the old `open-english`** (CI mirrors them). Working clone: `F:\open-english-connect`.
- **到達点 / Done**: aruaru-llm 呼び出し(web・mobile・server・scripts)は全て Connect 化。古い画面は自動再読み込み。VPS は自動更新あり。v0.8.16 の APK は CI が Android ネイティブ(.so)を毎回ビルドして検証。 / All aruaru-llm callers are on Connect; stale pages auto-reload; VPS auto-update is on; CI builds and verifies the Android native .so on every run (v0.8.16).
- **未了 / Open**: 全てCIでビルドしたタグ(例 v0.8.17)の本番通し確認、`/open-english/demo/` の静的404(設定の確認)、`Cargo.lock` が環境依存、実機のデバッグ署名版 `tokyo.runo.openenglish` のアンインストール。 / End-to-end proof of an all-CI tag (e.g. v0.8.17), demo static 404, environment-dependent `Cargo.lock`, uninstall the debug-signed app on the phone.
- 再開用メッセージは [`PORTING.md`](PORTING.md) 末尾。 / Resume message: end of PORTING.md.


## データ保存とバックアップ / Saving data and backups
**日本語**: 会話の記録と設定は、まず手元のSQLiteに保存します。aruaru-db / PostgreSQL をつなぐと同じ内容を写し、片方が壊れてももう片方から直せます。保存場所は選べます。rsyncでバックアップでき、rsyncが無いときは「RSyncをインストールしましょう!」と案内して自動で入れます。昔のデータの取り込み口もあります。詳しくは `CLAUDE.md` の「HANDOFF 2026-11-19」へ。

**English**: Your chats and settings are saved first in a small file on your own computer (SQLite). If you connect aruaru-db / PostgreSQL, a copy is kept there too, so if one side breaks, the other side can repair it. You can choose where to save. You can back up with rsync, and if rsync is missing the app says "Let's install RSync!" and installs it for you. There is also a door for importing old data. See "HANDOFF 2026-11-19" in `CLAUDE.md` for details.


## 2026-11-20 融合の記録: maid-cafe.tokyo / Fusion record
**日本語**: このリポジトリ(英会話・学習)は、データ分析の realdata.pro と融合して **maid-cafe.tokyo** になりました。融合後の入口・配備の正本は [`maid-cafe-tokyo`](https://github.com/aon-co-jp/maid-cafe-tokyo) です。ここのコードは、融合後も英会話・学習の部品(open-english-server)として使われ続けます。リリースやミラーの手順は変えていません(コード自体の統合は、配備を壊さないよう別途、試験してから行います)。
**English**: This repository (English learning) has been fused with data analysis (realdata.pro) into **maid-cafe.tokyo**. The entrance and deployment source of truth after the fusion is [`maid-cafe-tokyo`](https://github.com/aon-co-jp/maid-cafe-tokyo). The code here keeps serving as the English-learning part (open-english-server). Release and mirror steps are unchanged; merging the code itself will be done separately, after tests, so as not to break deployment.

## 2026-11-22 追記: 翻訳の高速化の知見を関連リポジトリで共有 / Sharing the translation-speed findings (日本語・English)

### 日本語
**共有する相手(同時に開発する)**: `open-tv-chat`(音声翻訳の本体)、`maid-cafe-english`(`maid-cafe.tokyo` の英語学習。翻訳・音声)、`maid-cafe-tokyo`(`https://maid-cafe.tokyo` の運用先)、`aruaru-llm`・`open-cuda`・`open-cpu`・`open-directx`(推論の土台)。なお、`open-maid-cafe` という名前のリポジトリは `aon-co-jp` に**存在しません**(あるのは `maid-cafe-tokyo`・`maid-cafe-english`・`maid-cafe-se`・`maid-cafe-programming-school`)。
**実測(CPU のみ、Ryzen 9 3950X・WSL・GPU は GT 730 2GB で実質使えない)**: 翻訳モデル MADLAD-400 3B(q4k、約1.65GB)を candle の quantized-t5 例で実行。
- 読み込みに約30秒かかるため、**常駐させて1回だけ読み込む**(標準入力から1行ずつ訳す形に改造、環境変数 `MT_TOKIENIZER` でトークナイザーを指定)。
- **短い文ごとに訳す**と、1文あたり約3〜8秒(2.7語/秒)。長い文をまとめるより、前半が落ちにくい。
- `RUSTFLAGS="-C target-cpu=native"` で語速が約2.3→2.7語/秒(約15%向上)。
- 音声認識(`rs-whisper` tiny、11秒の音声で約10.5秒)と合わせても、**そのままではリアルタイムに届かない**。次の候補は、小さい翻訳モデル、`open-cuda-llm` への T5 追加と比較、`open-cuda-whisper` との音声認識の比較、音声合成(Piper/Kokoro)。
**取り込み方針**: maid-cafe-english の翻訳・音声(AI回答や聞き取り)は、常駐+文ごと+native ビルドをまず適用する。新しい REST は作らず Connect/gRPC で呼ぶ。VPS は4コアで遅いので、**測定・開発は手元PC**、VPS は配備と確認だけ。
**未了**: (1)`open-cuda-llm` への T5 実装と candle との比較、(2)`open-cuda-whisper` と `rs-whisper` の比較、(3)GPU(Vulkan/DirectX)の実測(この PC の GT 730 は古く効果は期待薄)、(4)各リポジトリのコードへの実際の反映(今回は文書のみ)。

### English
**Who shares this (developed together)**: `open-tv-chat` (the voice-translation app), `maid-cafe-english` (English learning for `maid-cafe.tokyo`: translation and voice), `maid-cafe-tokyo` (the site running at `https://maid-cafe.tokyo`), and `aruaru-llm`, `open-cuda`, `open-cpu`, `open-directx` (the inference base). Note: there is **no** repository named `open-maid-cafe` in `aon-co-jp` (the existing ones are `maid-cafe-tokyo`, `maid-cafe-english`, `maid-cafe-se` and `maid-cafe-programming-school`).
**Measured (CPU only; Ryzen 9 3950X, WSL; the GT 730 2 GB GPU is effectively unusable)**: the MADLAD-400 3B translation model (q4k, about 1.65 GB) run with candle's quantized-t5 example.
- Loading takes about 30 s, so **keep it resident and load once** (patched to translate one line at a time from stdin; the tokenizer path comes from env `MT_TOKENIZER`).
- **Translating short sentences one by one** takes about 3 to 8 s each (2.7 tokens/s) and drops the first half less often than long input.
- `RUSTFLAGS="-C target-cpu=native"` raised speed from about 2.3 to 2.7 tokens/s (about 15%).
- Even with speech recognition (`rs-whisper` tiny, about 10.5 s for 11 s of audio) it is **still not real time**. Next candidates: a smaller translation model, adding T5 to `open-cuda-llm` and comparing, comparing `open-cuda-whisper` for recognition, and speech synthesis (Piper/Kokoro).
**Adoption policy**: apply resident + sentence-by-sentence + native build first to maid-cafe-english's translation and voice (AI answers and listening). No new REST; call over Connect/gRPC. The VPS has 4 slow cores, so **measure and develop on the local PC**; use the VPS only to deploy and verify.
**Open**: (1) T5 in `open-cuda-llm` and a comparison with candle; (2) `open-cuda-whisper` vs `rs-whisper`; (3) GPU (Vulkan/DirectX) measurements (this PC's GT 730 is old, little gain expected); (4) real code changes in each repository (this round is documentation only).

### 再開用メッセージ(2026-11-22、翻訳高速化・関連リポジトリ共有) / Resume message
**日本語**: 前の続きです。`F:\runo\PORTING.md` 末尾の「翻訳の高速化の知見を関連リポジトリで共有」を読んでから、`open-tv-chat`・`maid-cafe-english`・`maid-cafe-tokyo`(`open-maid-cafe` という名前のリポジトリは存在しません)・`aruaru-llm`・`open-cuda`・`open-cpu`・`open-directx` の未了を、確認なしで自動で進めてください。順番: (1)常駐+文ごと翻訳を maid-cafe-english のコードへ反映、(2)`open-cuda-llm` に T5 を追加して candle と比較、(3)`open-cuda-whisper` と `rs-whisper` の比較、(4)GPU 実測。作業は手元PC(WSL)、VPS は配備と確認のみ。決まり: 本物で確認してから完了、秘密は書かない、新しいRESTは作らない、返答は日本語のみ。
**English**: Continuing from before. Read "Sharing the translation-speed findings" at the end of `F:\runo\PORTING.md`, then keep working through the open items of `open-tv-chat`, `maid-cafe-english`, `maid-cafe-tokyo` (there is no repository named `open-maid-cafe`), `aruaru-llm`, `open-cuda`, `open-cpu` and `open-directx` without asking. Order: (1) apply resident + sentence-by-sentence translation to maid-cafe-english's code; (2) add T5 to `open-cuda-llm` and compare with candle; (3) compare `open-cuda-whisper` with `rs-whisper`; (4) GPU measurements. Work on the local PC (WSL); use the VPS only to deploy and verify. Rules: verify on real systems before saying done, never write secrets, no new REST.

## Versionless API の方針 / Versionless API policy (2026-11-25)
**日本語**: このリポジトリのAPIは **Versionless**(URL・パッケージ名に `v1` 等を付けず、互換性を壊さず足すだけで進化させる)。欄は足すだけ・足す欄は省略可能・知らない欄は無視・名前変更は新名を足して旧を非推奨に(期限は既定で6か月以上、使用0を確認してから削除)・enumは未知の値を許容・安全上の緊急修正は例外。既存の `.v1` は呼び出し側を壊さないよう当面残し、版なしの別名を追加して段階的に畳む。詳細・出典は [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md) 末尾。適用はこれから順に行う。
**English**: This repository's APIs are **Versionless**: no `v1` in URLs or package names; evolve by adding only, without breaking compatibility. Only add fields, new fields are optional, ignore unknown fields, rename by adding the new name and deprecating the old (default deadline 6 months or more, remove only after confirming zero use), tolerate unknown enum values, emergency security fixes are the exception. Existing `.v1` names stay for now so callers do not break; a versionless alias is added and `.v1` is retired in stages. Details and sources: the end of [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md). Rollout is step by step.

## 完成まで作り切る方針 / Finish everything policy (2026-11-27)
**日本語**: 全リポジトリで、**未確認は自動で確認し、未実施は実施し、未了は完成させる**(確認を求めず進める)。使用頻度が低いと判断される機能や、**1から作り直す大規模開発になる内容でも、やめずに最後まで開発・TEST・DEBUGする**(別の方式で済ませない、後回しにしない)。進め方: 調査(英語・日本語の検索とGitHub) → 設計 → 実装 → 実機/実データで確認 → 失敗は原因を直して再試験 → README・CLAUDE・PORTING・POLICY を日英で更新 → push。「できた」と書くのは実測した範囲だけ、確認できなかった所は「未確認」と正直に書く。例外(確認を取る): 元に戻せない削除、秘密の公開、所有者の認証・決済・実機操作が要るもの、利用者のシステム設定の変更。
**English**: In every repository, **verify what is unverified, do what is not yet done, and finish what is unfinished** automatically, without asking. Even features that look rarely used, or work that means **a large rewrite from scratch, are developed, tested and debugged to the end** (no substituting another approach, no postponing). Method: research (English and Japanese search plus GitHub) -> design -> implement -> verify on real devices or data -> fix causes and retest on failure -> update README, CLAUDE, PORTING and POLICY in Japanese and English -> push. Write "done" only for what was measured, and say "unverified" honestly for the rest. Exceptions that still need confirmation: irreversible deletions, publishing secrets, anything needing the owner's authentication, payment or real-device actions, and changes to the user's system settings.
**English**: In every repository, **verify what is unverified, do what is not yet done, and finish what is unfinished** automatically, without asking. Even features that look rarely used, or work that means **a large rewrite from scratch, are developed, tested and debugged to the end** (no substituting another approach, no postponing). Method: research (English and Japanese search plus GitHub) -> design -> implement -> verify on real devices or data -> fix causes and retest on failure -> update README, CLAUDE, PORTING and POLICY in Japanese and English -> push. Write "done" only for what was measured, and say "unverified" honestly for the rest. Exceptions that still need confirmation: irreversible deletions, publishing secrets, anything needing the owner's authentication, payment or real-device actions, and changes to the user's system settings.
## 2026-11-27 maid-cafe.tokyo の無料AI入口(ログイン必須・メモリー監視つき) / Free AI gate on maid-cafe.tokyo

**日本語**
- VS Code 拡張 maid-cafe-vsc が既定の `https://maid-cafe.tokyo` で無料AI(aruaru-llm の Translate / Generate / Ocr)を使えるよう、open-english サーバー(maid-cafe.tokyo の前面の裏、127.0.0.1:8104)に版なしConnectの門 `POST /openenglish.AiGate/<Method>` を追加した(`server/src/ai_gate.rs`)。新しいRESTは無し。aruaru-llm(127.0.0.1:4600)は外へ出さず、門を通した3メソッドだけ転送する(`/aruaru_llm.Llm/*` を前面から呼ぶと404)。
- ログイン: `RequestOtp {email}` → メールのコード → `VerifyOtp {email, code}` → AI専用トークン(7日、`Authorization: Bearer`)。発行・検証は既存 `auth.rs` を再利用(管理者限定のチェックだけ外した `request_otp_any`)。通常のログインセッションは発行しないので管理者2段階認証の迂回にならない。トークンはメモリ保持で、サーバー再起動で消える(再ログインが要る)。
- 入場制限: `/proc/meminfo` の MemAvailable を2秒ごとに測り、10秒ごとに同時実行上限を自動調整(空き<350MBで半減、>700MBかつ上限まで使用・応答60秒未満で+1、最大4)。空き<200MBは新規を即503+Retry-After、上限超えは待ち行列(8人・20秒)、あふれたら503。**「AI」と呼べるのはこの規則ベースの自動制御(AIMD)までで、機械学習ではない**。aruaru-llm 側の公平キューには `x-tenant: maid-cafe-vsc` で参加。環境変数 `AI_GATE_*` で変更可。
- 翻訳ワーカー: M2M100 418M int8(MIT)を `aruaru-translate.service`(127.0.0.1:4620、2スレッド、MemoryMax=900M)で常駐させ、aruaru-llm に drop-in `30-translate.conf` で `ARUARU_TRANSLATE_URL` を設定。実測: ワーカーRSS約670MB、導入後の空き約730〜1000MB、1文約1.5秒。
- 本番実測(2026-11-27): 未ログイン4メソッド401、偽トークン401、`.v1`404、前面から `aruaru_llm.Llm/*` 404、各ドメインの応答は入れ替え前と同一、エラーログ0。ログイン後の通し(OTP→トークン→Translate が「こんばんは。天気はかわいい。」を返す、Generate 200、空のOcr 400、空きメモリ閾値で503+Retry-After、上限1・待ち1で4同時→503×3/200×1)は、同じバイナリをVPSの127.0.0.1だけで一時起動し、SMTP未設定時だけ働く開発用のコード表示で確認。**実メールでのOTP受信は人の操作が要るため未確認**。旧バイナリは `open-english-server.before-aigate-20261127`。
- 注意(事故の記録): 一時起動を `/root` 直下で行ったところ、組み込みの部品自動更新(`component_update.rs`)が `/root/aruaru-llm`(リポジトリへのリンク)を自分の部品と見なし、本番 aruaru-llm を3回停止させた(systemdが自動再起動、ファイルの上書きは無し、一時ファイルは削除済み)。試験用の起動は部品フォルダーの無い専用フォルダーで行うこと。

**English**
- To let the VS Code extension maid-cafe-vsc use the free AI (aruaru-llm Translate / Generate / Ocr) at the default `https://maid-cafe.tokyo`, the open-english server (behind the maid-cafe.tokyo front, 127.0.0.1:8104) gained a versionless Connect gate `POST /openenglish.AiGate/<Method>` (`server/src/ai_gate.rs`). No new REST. aruaru-llm (127.0.0.1:4600) stays private; only these three methods are forwarded through the gate (`/aruaru_llm.Llm/*` from the front is 404).
- Login: `RequestOtp {email}` → e-mailed code → `VerifyOtp {email, code}` → an AI-only token (7 days, `Authorization: Bearer`). Issuing and checking reuse `auth.rs` (`request_otp_any` only drops the admin-only check). It never issues a normal login session, so it cannot bypass the admin two-step login. Tokens live in memory and vanish on restart (log in again).
- Admission: MemAvailable from `/proc/meminfo` every 2 s; every 10 s the concurrency limit adapts (halve below 350 MB free; +1 above 700 MB when saturated and responses are under 60 s; max 4). Below 200 MB new requests get 503 + Retry-After at once; over the limit they queue (8 people, 20 s) and overflow gets 503. **The "AI" part is only this rule-based feedback control (AIMD), not machine learning.** It joins aruaru-llm's fair queue with `x-tenant: maid-cafe-vsc`. Tunable via `AI_GATE_*`.
- Translate worker: M2M100 418M int8 (MIT) runs as `aruaru-translate.service` (127.0.0.1:4620, 2 threads, MemoryMax=900M); aruaru-llm gets `ARUARU_TRANSLATE_URL` via drop-in `30-translate.conf`. Measured: worker RSS about 670 MB, free memory afterwards about 730-1000 MB, about 1.5 s per sentence.
- Production checks (2026-11-27): 401 for all four methods without login, 401 with a fake token, `.v1` 404, `aruaru_llm.Llm/*` from the front 404, every domain answers exactly as before the swap, no error logs. The logged-in flow (OTP → token → Translate returned a real Japanese translation, Generate 200, empty Ocr 400, 503 + Retry-After at the memory threshold, limit 1 / queue 1 with 4 concurrent → 503×3 / 200×1) was verified with the same binary run temporarily on the VPS loopback only, using the dev code print that works only when SMTP is not configured. **Receiving a real OTP e-mail needs a person and is unverified.** Old binary: `open-english-server.before-aigate-20261127`.
- Incident note: the first temporary run from `/root` let the built-in component updater (`component_update.rs`) treat `/root/aruaru-llm` (a link to the repo) as its own component and stop production aruaru-llm three times (systemd restarted it; no files were overwritten; temp files removed). Run test instances from a dedicated folder without component folders.

## 2026-11-27 AI入口のトークンを再起動後も有効に / AiGate tokens survive restarts
**日本語**: `/openenglish.AiGate/*` のログイントークンはメモリだけに保存され、サーバー再起動で消えていた。トークンの **SHA-256 だけ**を JSON(DB と同じ `data/` の `ai-gate-tokens.json`、権限600、一時ファイル→置き換えで保存)へ書き、起動時に期限内のものだけ読み込むよう修正(期限7日は従来どおり、平文はディスクに書かない、`OPEN_ENGLISH_AI_GATE_TOKENS` で場所を変更可)。試験を追加(ハッシュのみ保存・権限600・読み直し・期限切れは読まない)、あわせて未宣言だった AiGate ルートを API 文書へ追加し `cargo test` 111件成功。本番(`open-english`・`open-english-demo`)へバックアップ `open-english-server.before-tokenpersist-20261127` 付きで入れ替え、未ログイン/不正トークン401・各ドメインの応答が入れ替え前と同じ・エラーログ0を実測。**未確認**: 実際にOTPでログインして再起動後もトークンが使えることの本番での通し(本人のOTPが要る)。
**English**: `/openenglish.AiGate/*` tokens lived only in memory and were lost on restart. Now only the token's **SHA-256** is written to JSON (`ai-gate-tokens.json` in the same `data/` as the DB, mode 600, atomic temp-file rename) and unexpired entries are loaded at startup (7-day TTL unchanged, no plaintext on disk, path overridable with `OPEN_ENGLISH_AI_GATE_TOKENS`). Tests added (hash-only, mode 600, reload, expired skipped); the undeclared AiGate routes were added to the API docs; `cargo test` 111 pass. Deployed to `open-english` and `open-english-demo` with backup `open-english-server.before-tokenpersist-20261127`; measured unauthenticated/bad-token 401, unchanged responses on each domain, zero error logs. **Unverified**: an end-to-end production login via OTP surviving a restart (needs the owner's OTP).
