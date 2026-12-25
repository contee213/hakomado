# Hakomado プライバシーポリシー / Privacy Policy

[日本語](#日本語) | [English](#english)

最終更新 / Last updated: 2026-12-25

---

## 日本語

Hakomado (以下「この拡張機能」) は、YouTube・Twitch の配信・動画を 1 つの画面に並べて同時に視聴するための Chrome / Edge 拡張機能です。
個人が作った非公式のツールです。この拡張機能は、開発者が運営するサーバーとは通信しません。

### 集める情報

開発者は、利用者の情報を集めません。アクセス解析・広告・利用状況の送信はしていません。

枠のバーの「CC」(字幕) で字幕を出した枠 (「文A」で声の言語を選んだ枠も) の声は、Chrome の端末の中の音声認識で文字にして、その枠に重ねるだけです。音も文字も保存せず、どこにも送りません (端末の中で使えないときは字幕を出さず、サーバーの音声認識は使いません)。音声認識の言語のデータは Chrome 自身が落とし、Chrome の中に置きます。

「訳す先」を選んだ枠の字幕は、Chrome の端末の中の翻訳で訳して、元の文字の下に出します。訳した文字も保存せず、どこにも送りません。訳すためのデータは Chrome 自身が落とし、Chrome の中に置きます。

設定の実験的機能「いまの話題を出す」を ON にすると (はじめは OFF)、字幕を出した枠の字幕の文字と配信のタイトルを、Chrome の中の AI に渡して 1 行にまとめ、その枠に重ねて出します。AI は PC の中で動き、渡した文字もできた話題も保存せず、どこにも送りません。AI のデータは Chrome 自身が落とし、Chrome の中に置きます。

### ブラウザの中に保存する情報

次の情報は、利用者のブラウザの中 (拡張機能の保存領域) にだけ保存します。開発者や第三者には送りません。

- 枠の並び・レイアウト・設定 (弾幕・チャット・自動再生など)
- 追加したチャンネル、ピックアップ、読み込んだチャンネルパック
- 視聴履歴・あとで見る・再生リスト (見た位置・同期のずれを含む)
- 📊 統計 (日ごと・チャンネルごとの、見た時間・音を出していた時間・枠に入れた数と、チャンネルのアイコンの URL。ライブラリの「📊 統計」に出し、自動再生と 🎲 おまかせで、よく見るチャンネルを選びやすくするのに使います。動画の題名は残しません。自分で削除するまで残ります)
- 同時視聴で決めた、動画ごとの本編の位置
- ⚾ ドラフトの指名の答えと、同時に配信中の登録チャンネルのどちらを長く聞いたかの 1 日ごとの記録 (ドラフトの上位・中位・下位を出すためだけに使います。分数は日が変わったら捨て、どちらが上かだけを残します。上限を超えたら古いものから消えます)
- 配信状況を調べるために YouTube・Twitch から読んだもの (チャンネルごとの新しい配信・動画の ID と題名・日時、配信の状態と実際の開始・終了、枠に入れた Twitch の VOD・クリップの題名・チャンネル名など。取り直せる一時的な保存で、古いものは自動で消えます)
- ライブラリの 🤝 (コラボの判定) の判定の記録 (当たっているかを確かめるため。8 日で消えます)
- 通信のメーターの記録 (YouTube などとの通信の回数と受け取った量・YouTube から制限された時刻。10 秒ごとの数字だけで、宛先や中身は残しません。7 日で消えます)
- 動画ごとの音の大きさ (🎚 音量ミキサーの「聞こえる大きさをそろえる」と、コラボ再生の帯の「〰 波形」・✨ 自動補正・🎵 同じ曲の聞き比べのため。0.1 秒ごとの数字だけで、音そのものは残しません。100 本まで)
- この拡張機能のスクリプトで起きたエラーの記録 (新しい順に最大 100 件。7 日たつと消えます)
- 枠にドロップした動画ファイルの場所 (開き直したときに同じファイルを再生するため。ファイルの中身は保存も送信もしません)
- Hakomado PR (空いている枠や、最後まで再生して止まった枠に、ときどき流す作者の動画) の一覧 (作者の再生リストの動画の ID と、読んだ日時。取り直せる一時的な保存です)
- 「📲 スマホから入れる」の QR コードの合言葉と、QR コードを読んだスマホ (20 台まで) の、スマホで入れた名前・ブラウザーの種類 (User-Agent)・そのスマホに許す操作・最後に来た時刻 (PC の画面に「つないだ人」として並べ、スマホのリモコンで何をさせるかを決めるためだけに使います。バックアップには入れません)

### 通信する相手と内容

この拡張機能が通信するのは次の相手だけです。どれも、表示に必要な情報を取りに行くためのもので、上の保存情報は送りません (「📲 スマホから入れる」で受け付けている間に、家の中のスマホへ一覧を見せるときを除きます。下の「利用者のスマホ」)。

| 相手 | 内容 |
| --- | --- |
| YouTube (`www.youtube.com`, `i.ytimg.com`, `yt3.googleusercontent.com`, `yt3.ggpht.com`) | 配信・動画・チャンネル・再生リストの情報とサムネイル・チャンネルのアイコン、プレイヤーとライブチャットの表示。「あとで見る」に入れた動画は、日付と長さを出すために、動画のページを 1 本ずつ読みます (日付と長さはブラウザの中に保存します)。Hakomado PR のために、作者の限定公開の再生リストのページを 1 日 1 回まで読みます (動画の ID だけをブラウザの中に保存します)。「📺 チャンネル」の「➕ 追加」のタブで「YouTube の登録チャンネル」を開いたときと、使い方ツアーで「YouTube の登録チャンネルから選ぶ」を選んで「次へ」を押したときだけ、登録チャンネルの一覧を読みます (選んだチャンネルだけをブラウザの中に保存し、一覧はどこにも送りません)。そうして追加したチャンネルがあるときは、登録チャンネルのフィードを読み (そのチャンネルに 📌 ピックアップがあれば 3 分、無ければ 15 分ごと。設定で長くできます。「⟳ 更新」を押したときも 2 分に 1 回まで)、配信中・配信予定を調べます (配信の ID・チャンネル ID・開始予定だけをブラウザの中に一時保存します)。メンバー限定配信も見られるように、ブラウザでログインしている YouTube の Cookie が付きます (YouTube を普通に見るときと同じです)。コラボ再生の帯を出している間 (帯の 🔒 の編集ロックを外しているときだけ)、帯の「〰 波形」のために、枠に入れたアーカイブの視聴ページを画面の外で音を出さずに開き、音の大きさをブラウザの中で読みます (枠と同じく YouTube のアカウントで開きます。読んだものは送りません) |
| ホロジュール (`schedule.hololive.tv`) | ホロライブの配信予定 (そのグループのチャンネルが一覧にあり、Chrome でこのサイトを許可している間だけ。許可は、使い方ツアーか「➕ 追加」の「グループ」でそのグループを入れるときに確かめます。「➕ 追加」では、許可しなくてもチャンネルは入ります)。Cookie は送りません |
| にじさんじ公式サイト (`www.nijisanji.jp`) | にじさんじのライブスケジュール (そのグループのチャンネルが一覧にあり、Chrome でこのサイトを許可している間だけ。許可は、使い方ツアーか「➕ 追加」の「グループ」でそのグループを入れるときに確かめます。「➕ 追加」では、許可しなくてもチャンネルは入ります)。Cookie は送りません |
| ぶいすぽっ!のスケジュールサイト (`www.vspo-schedule.com`。有志による非公式のサイト) | ぶいすぽっ!の配信スケジュール (そのグループのチャンネルが一覧にあり、Chrome でこのサイトを許可している間だけ。許可は、使い方ツアーか「➕ 追加」の「グループ」でそのグループを入れるときに確かめます。「➕ 追加」では、許可しなくてもチャンネルは入ります)。Cookie は送りません |
| STPR の配信予定のサイト (`schedule.stpr.com` と、このサイトが使っているデータの置き場所 `schedule-share-json.s3.ap-northeast-1.amazonaws.com`) | STPR の公式の配信予定 (そのグループのチャンネルが一覧にあり、Chrome で schedule.stpr.com を許可している間だけ。0.4.0 までにデータの置き場所のほうを許可していた場合は、その許可のまま読みます。許可は、使い方ツアーか「➕ 追加」の「グループ」でそのグループを入れるときに確かめます。「➕ 追加」では、許可しなくてもチャンネルは入ります)。Cookie は送りません |
| Twitch (`www.twitch.tv`, `player.twitch.tv`, `clips.twitch.tv`, `gql.twitch.tv`, `static-cdn.jtvnw.net`) | 枠に Twitch の URL を入れたときだけ、Twitch の公式の埋め込みプレイヤー (クリップはクリップ用の埋め込み) とチャットを表示します。チャンネル一覧に Twitch のチャンネルを登録したときは、そのチャンネルの公開ページを読み、名前・アイコン・配信中かどうか・最近の VOD を調べます (1 チャンネル 2 分に 1 回まで)。枠に入れた VOD は、枠の情報・枠の名前・視聴履歴に出すために (コラボ再生でそろえるためにも)、VOD の公開ページから題名・チャンネル名・配信の開始時刻を読みます。あとで見るに入れた VOD は、日付を出すために、同じページから配信の開始時刻を読みます。枠に入れたクリップは、同じ目的で、クリップの公開ページから題名・チャンネル名・サムネイルを読みます。枠の Twitch のライブを共有・あとで見る・再生リストに入れるときだけ、その配信の VOD の番号を `gql.twitch.tv` に聞きます (送るのはチャンネルの名前だけです)。自動再生・▶ 順に再生・枠の視聴予約で Twitch の VOD を流すとき、設定の「メンバー限定・サブスク限定」が「流さない」なら入れる前に、「見られるものだけ流す」(と順に再生・視聴予約) なら枠のプレイヤーが VOD を読み込めなかったときに、その VOD がサブスク限定かを `gql.twitch.tv` に聞きます (送るのは VOD の番号だけです)。弾幕を ON にしたチャンネルのライブでは、埋め込みチャット欄に出たコメントを読んで枠の中に流します (保存も送信もしません)。VOD の枠で弾幕か 💬 チャット欄を ON にしている間だけ、その VOD のチャットを再生位置に合わせて `gql.twitch.tv` から読み、弾幕とチャット欄に出します (送るのは VOD の番号と再生位置だけです。読んだコメントは保存も送信もしません)。チャンネルのアイコン・サムネイル・チャットのスタンプの画像を表示します。この拡張機能からの取得では Cookie を送りません (埋め込みプレイヤーとチャット欄は、Twitch のページを開くのと同じく、ブラウザでログインしている Twitch アカウントのまま表示されます) |
| Twitch の公式の API (`id.twitch.tv`, `api.twitch.tv`) | 「📺 チャンネル」の「➕ 追加」の「Twitch のフォロー」で「Twitch にログインして選ぶ」を押し、Twitch の画面でログインして許可したときだけ、フォローしているチャンネルの名前とアイコンを読みます (Twitch に求める許可は、フォローを読むこと (`user:read:follows`) だけです)。Twitch から受け取った鍵 (アクセストークン) は読み終えたらすぐ無効にし、保存しません。読んだ一覧は画面に出すだけで、選んだチャンネルだけをチャンネル一覧に入れます。Cookie は送りません |
| GitHub (`api.github.com`) | 新しい版が出ていないかの確認 (1 日 1 回まで。Chrome ウェブストアから入れた版では行いません)。Cookie は送りません |
| GitHub (`raw.githubusercontent.com`) | 「📺 チャンネル」の「➕ 追加」のタブで「グループ」を開いたときに、チャンネルパックの一覧と、一覧にあるパック (チャンネルの顔を並べるため)。インストール直後の使い方ツアーの「見たいチャンネルを選ぶ」で、ホロライブのほかのグループを選んで「次へ」を押したときに、そのグループのパック。一覧から追加したパック (初めから入っているホロライブを含む) の自動更新のため、Hakomado の画面を開いている間 1 日 1 回くらい、チャンネルパックの一覧と、更新されたパック。それ以外では通信しません。読むだけで、送るものはありません。Cookie は送りません |
| 利用者のスマホ (同じ Wi-Fi) | 上部バーの「📱 スマホで見る」で映している間だけ、このタブの枠の並びの映像と音を、家の中のネットワークで利用者のスマホのブラウザー (QR コードを読んだスマホなら何台でも) へ直接送ります (インターネットには出ず、中継のサーバーも使いません)。つなぐための情報は、利用者が PC に入れたアプリ Hakomado Link とやり取りし、アプリがスマホのページに渡します。スマホのページは、PC の画面に出した QR コードの合言葉が無いと開けません。設定で「PC で許可するまで映さない」にしていると、PC で許可するまで映像も音も送りません。許可して映したスマホには、つなぎ直したときに聞き直さないための使い切りの鍵を、映像と同じ暗号化された道で渡します (スマホのブラウザーのそのタブを閉じると消えます)。映像も音も保存しません。映している間は、スマホの画面のリモコン (一時停止・戻す・送る・聞く枠を替える) の操作を受け取り、聞いている枠の名前と再生の時刻を返します。「📲 スマホから入れる」で受け付けている間は、QR コードを読んだスマホに、登録チャンネルの配信・動画とあとで見るの一覧 (題名・チャンネル名・時刻・サムネイルの URL) と、枠の並びと様子 (枠の名前・サムネイルの URL・再生の時刻など) を渡し、スマホで選んだもの・スマホで入れた名前・ブラウザーの種類・利用者が PC で許したリモコンの操作を受け取ります (これも PC の中の Hakomado Link を通る家の中だけのやり取りで、合言葉が無いと開けません)。Hakomado Link は動いている間、スマホが名前で PC を見つけられるよう、家の中のネットワークに名前 (home.hakomado.local) を名乗り、同じネットワークの機械に聞かれたら PC の家の中の住所を答えます (インターネットには出ません。合言葉は名乗りません) |
| 利用者が指定した URL | 利用者が URL を入れて読み込んだチャンネルパックや画像。Cookie は送りません |
| 利用者が URL の枠に入れたサイト | そのページを枠の中に表示します (ブラウザでそのサイトを開くのと同じ通信で、ログインの Cookie はブラウザが付けます)。枠の中でもブラウザのログインのまま見られるように、利用者が URL の枠で許可したサイトの Cookie だけを読み、その写しを、この拡張機能の画面の中の、そのサイトのページにだけ見せます (元の Cookie の設定は変えません。写しは、マルチビュー画面をすべて閉じたときに消します。サイトの許可を外したあとに残っていた写しと、枠の中のページが書いた Cookie の一部は、ブラウザを閉じるまで、この拡張機能の画面の中専用の場所に残ります。シークレット ウィンドウの Cookie は扱いません)。枠の中のページが書いた Cookie は、そのサイトの Cookie として書き戻します。Cookie の中身を拡張機能の保存場所に入れたり、外部へ送ったりはしません。そのサイトのページの内容も、読んだり送ったりしません |

設定の「マルチビュー画面を閉じている間も新着を確かめておく」を ON にすると (はじめは OFF)、マルチビュー画面を閉じている間も、ブラウザが動いていれば、上の表の YouTube・Twitch・配信予定のサイトを同じ内容で読んで新着を確かめます。

配信予定のサイトについて: ホロジュールの許可は、「📺 チャンネル」が空のときの「初期データのチャンネルを戻す」でも確かめます。0.4.0 までの版の設定で「にじさんじ」「ぶいすぽっ!」「STPR (すとぷり)」を ON にしていた場合は、更新したあとも、そのグループのチャンネルが一覧にいなくても読みます (1 人ずつ追加したチャンネルの配信予定のため)。やめるには、Chrome の拡張機能の管理画面で、そのサイトへのアクセスを外してください。OFF にしていたサイトは、許可し直すまで読みません。

「不具合の報告」で「GitHub で報告」を押すと、エラーの記録と環境 (版・ブラウザ・OS) を書き込んだ GitHub の Issue 作成画面を新しいタブで開きます。
この拡張機能からは送信しません。送るかどうか・何を送るかは、利用者が GitHub の画面で確かめて決めます。

共有画面の「𝕏 に投稿」を押すと、X (`x.com`) の投稿画面を新しいタブで開き、共有画像・名前・取り込み用リンクを入れます。
画像を入れるために、初めて押したときに `x.com` へのアクセスの許可を求めます (許可しなくても、画像を貼り付けて使えます)。
この拡張機能は投稿しません。投稿するかどうか・何を投稿するかは、利用者が X の画面で確かめて決めます。

共有画面の「📮 サイトに投稿」を押すと、共有用のサイト Hakomado (`hakomado.contee.net`。開発者が運営) の投稿画面を新しいタブで開き、そのセットのコードを入れます。
コードは URL の「#」の後ろに入れるので、開いただけではサイトに送られません。投稿するかどうかは、利用者がサイトの画面で確かめて決めます (投稿にはログインが要ります)。
共有画面と起動画面の「みんなのセットを見る」を押すと、このサイトのセットの一覧を新しいタブで開きます。
「📥 インポート」に貼った画像の QR が、このサイトのセットのページ (`https://hakomado.contee.net/s/…`。サイトのセットのページの「𝕏 で共有」で作った画像) のときは、そのページを新しいタブで開きます。
どちらもブラウザでそのページを開くのと同じで、サイトにはそのページへのアクセスが届きます。この拡張機能がサイトからセットを読んだり、サイトへ何かを送ったりはしません。
サイトの、コラボ配信か「▶ 順に見る」のセットのページには「🔖 あとで見る」のボタンがあります。押すと、そのセットの共有リンクを新しいタブで開き、この拡張機能がそのタブを、セットを「あとで見る」に入れるこの拡張機能のページに切り替えます (題名の分からない動画は、YouTube の公開の情報 (oEmbed) を 1 本ごとに読んで足します)。
そのページで「このサイトで直接入れられるようにする」を押して、Chrome でこのサイトへのアクセスを許可すると、次からはセットのページの上でそのまま入れる・外すができます。このときはブラウザの中でのやり取りで、この拡張機能がページに返すのは、そのセットが「あとで見る」に入っているかと、入れられなかった人数や理由 (中の動画が別のカードに入っている・いっぱい) だけです。ほかの「あとで見る」の中身は渡しません。どちらの場合も、サーバーには何も送りません。
サイトでの情報の扱いは、[サイトのプライバシーポリシー](https://hakomado.contee.net/privacy) に書いています。

これらのサービスでの情報の扱いは、それぞれのプライバシーポリシーに従います
([Google](https://policies.google.com/privacy) / [GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) / [X](https://x.com/ja/privacy))。

### 第三者への提供

利用者の情報を、販売・譲渡・共有することはありません。

### 消し方

- 視聴履歴・統計・エラーの記録・再生リストなどは、それぞれの画面から消せます
- ⚙ 設定 ›「データ」で、保存している情報をファイルに書き出せます
- この拡張機能を削除すると、ブラウザの中に保存した情報はすべて消えます

### このポリシーの変更

情報の扱いを変えるときは、このページを更新し、上の「最終更新」の日付を直します。変更の履歴は [GitHub のコミット履歴](https://github.com/contee213/hakomado/commits/main/docs/privacy.md) で見られます。

### 問い合わせ

[GitHub の Issues](https://github.com/contee213/hakomado/issues) からお願いします。

---

## English

Hakomado ("the extension") is a Chrome / Edge extension for watching several YouTube and Twitch streams and videos side by side on one screen.
It is an unofficial tool made by an individual. The extension does not connect to any server run by the developer.

### Information we collect

The developer collects no information about you. The extension has no analytics, no ads, and sends no usage data.

When you turn captions on for a tile with "CC" (or pick a caption language with "文A"), that tile's speech is turned into text by Chrome's on-device speech recognition and shown over the tile. The audio and the text are not stored and are not sent anywhere (if on-device recognition is not available, no captions are shown; server-side speech recognition is never used). Chrome itself downloads the speech recognition language data and keeps it inside Chrome.

When you pick a language to translate to, that tile's captions are translated by Chrome's on-device translation and shown under the original text. The translation is not stored and is not sent anywhere either. Chrome itself downloads the translation data and keeps it inside Chrome.

When you turn on the experimental "Show the current topic" in Settings (off by default), the caption text and the stream title of tiles with captions on are given to the AI built into Chrome, which sums them up in one line shown over the tile. The AI runs on your PC; neither the text given to it nor the topic is stored or sent anywhere. Chrome itself downloads the AI data and keeps it inside Chrome.

### Information stored in your browser

The following is stored only inside your browser (the extension's storage). It is never sent to the developer or to third parties.

- Tile arrangement, layout and settings (danmaku, chat, auto play, etc.)
- Channels you added, picked-up channels, and channel packs you loaded
- Watch history, Watch later and playlists (including watched positions and sync offsets)
- 📊 Stats (per day and channel: time watched, time with sound on, and how many streams and videos went into tiles, plus the channel icon URL; shown in the library's “📊 Stats” tab and used to let auto play and 🎲 favor the channels you watch most. Video titles are not kept. They stay until you delete them)
- The feature position of each video that you set for watch-along viewing
- Your picks in the ⚾ draft, and a daily record of which of two channels in your list that were live at the same time you listened to longer (used only to place channels in the upper, middle or lower part of the draft results; the minutes are discarded when the day changes and only which one was longer is kept; the oldest records are deleted once the limit is reached)
- What was read from YouTube and Twitch to check stream status (recent stream and video IDs, titles and dates per channel, each stream's state and actual start/end times, and the titles and channel names of Twitch VODs and clips in tiles; a temporary cache that can be fetched again, and old entries are deleted automatically)
- A record of how the library's 🤝 (collab) grouping judged each pair (to check its accuracy; deleted after 8 days)
- The network meter's record (the number of requests and the amount of data received from YouTube and others, and when YouTube limited requests; only numbers per 10 seconds, no addresses or contents; deleted after 7 days)
- Each video's loudness (for the 🎚 Volume mixer's "Even out how loud tiles sound" and the collab strip's 〰 waveforms, ✨ auto-correct and 🎵 same-song matching; only numbers every 0.1 s, never the sound itself; up to 100 videos)
- A record of errors raised by the extension's own scripts (up to 100 entries, newest first; each is deleted after 7 days)
- The location of video files you dropped into tiles (so the same file plays when you reopen the screen; the file's contents are never stored or sent)
- The list for Hakomado PR (the developer's videos played now and then in empty tiles and in tiles that played to the end): the video IDs in the developer's playlist and when it was read (a temporary cache that can be fetched again)
- The code in the QR code of “📲 Add from phones”, and for each phone that scanned it (up to 20): the name entered on the phone, the browser type (User-Agent), the controls you allow for it, and when it last connected (used only to list the people connected on your PC and to decide what each phone's remote can do; not included in backups)

### Who the extension talks to

The extension only connects to the following. Each connection fetches what is needed for display; none of the stored information above is sent (except when “📲 Add from phones” shows your lists to phones on your home network; see “Your phone” below).

| Destination | What |
| --- | --- |
| YouTube (`www.youtube.com`, `i.ytimg.com`, `yt3.googleusercontent.com`, `yt3.ggpht.com`) | Information and thumbnails for streams, videos, channels and playlists, and channel icons; showing the player and live chat. For videos in Watch later, the video page is read one at a time to show the date and length (both are saved in your browser). For Hakomado PR, the developer's unlisted playlist page is read at most once a day (only the video IDs are saved in your browser). Only when you open "Your YouTube subscriptions" on the "➕ Add" tab of "📺 Channels", or choose to pick from your YouTube subscriptions in the first-run tour and press Next, your subscriptions list is read (only the channels you pick are saved in your browser; the list is not sent anywhere). While such channels are in your list, your subscriptions feed is read to find live and upcoming streams (every 3 minutes if one of those channels is a 📌 pick, otherwise every 15 minutes; you can make this longer in settings; even when you press "⟳ Refresh", at most once every 2 minutes) (only video IDs, channel IDs and start times are kept in your browser, temporarily). Requests carry the cookies of the YouTube account you are signed in to in the browser, so members-only streams work (the same as visiting YouTube normally). While the collab strip is shown and its 🔒 edit lock is off: for the strip's 〰 waveforms, the watch pages of archives in your tiles are opened off screen without sound, and their loudness is read inside the browser (opened with your YouTube account, like the tiles; nothing read is sent) |
| Holodule (`schedule.hololive.tv`) | The hololive stream schedule (only while channels of that group are in your list and you have allowed access to this site in Chrome; you are asked when you add the group in the first-run tour or under “Groups” on the “➕ Add” tab, and on the “➕ Add” tab the channels are added even if you don’t allow it). No cookies are sent |
| NIJISANJI website (`www.nijisanji.jp`) | The NIJISANJI live schedule (only while channels of that group are in your list and you have allowed access to this site in Chrome; you are asked when you add the group in the first-run tour or under “Groups” on the “➕ Add” tab, and on the “➕ Add” tab the channels are added even if you don’t allow it). No cookies are sent |
| VSPO! schedule site (`www.vspo-schedule.com`, an unofficial fan site) | The VSPO! stream schedule (only while channels of that group are in your list and you have allowed access to this site in Chrome; you are asked when you add the group in the first-run tour or under “Groups” on the “➕ Add” tab, and on the “➕ Add” tab the channels are added even if you don’t allow it). No cookies are sent |
| STPR schedule site (`schedule.stpr.com` and `schedule-share-json.s3.ap-northeast-1.amazonaws.com`, where the site keeps its data) | The official STPR stream schedule (only while channels of that group are in your list and you have allowed access to schedule.stpr.com in Chrome; if you allowed access to the data location in 0.4.0 or earlier, that permission keeps working; you are asked when you add the group in the first-run tour or under “Groups” on the “➕ Add” tab, and on the “➕ Add” tab the channels are added even if you don’t allow it). No cookies are sent |
| Twitch (`www.twitch.tv`, `player.twitch.tv`, `clips.twitch.tv`, `gql.twitch.tv`, `static-cdn.jtvnw.net`) | Only when you put a Twitch URL into a tile: shows Twitch's official embedded player (the clip embed for clips) and chat. For Twitch channels you add to the channel list: reads the channel's public page to get its name, icon, whether it is live and its recent VODs (at most once every 2 minutes per channel). For VODs in tiles: reads the VOD's public page for its title, channel name and stream start time (to show them in tile info, the tile name and watch history, and to line them up for collab play). For VODs in Watch later: reads the stream start time from the same page to show the date. For clips in tiles: reads the clip's public page for its title, channel name and thumbnail, for the same purposes. Only when you share a Twitch live tile, save it to Watch later or add it to a playlist: asks `gql.twitch.tv` for the VOD number of that stream (only the channel name is sent). When autoplay, ▶ Play in order or a tile's “up next” list plays a Twitch VOD: asks `gql.twitch.tv` whether that VOD is subscriber-only — before adding it if the “Members-only / subscriber-only” setting is “Don’t play”, or when the tile’s player could not load it if the setting is “Play only what I can watch” (and in Play in order and “up next”) (only the VOD number is sent). With danmaku on for a live channel: reads the comments shown in the embedded chat and scrolls them in the tile (not stored or sent anywhere). Only while danmaku or the 💬 chat panel is on for a VOD tile: reads that VOD's chat from `gql.twitch.tv` in step with the playback position and shows it as danmaku and in the chat panel (only the VOD number and the playback position are sent; the comments are not stored or sent anywhere). Shows channel icons, thumbnails and chat emotes. The extension's own requests send no cookies (the embedded player and chat appear with the Twitch account you are signed in to in the browser, the same as opening Twitch) |
| Twitch's official API (`id.twitch.tv`, `api.twitch.tv`) | Only when you press “Sign in to Twitch and pick” under “Your Twitch follows” on the “➕ Add” tab of “📺 Channels” and sign in and allow it on Twitch's page: reads the names and icons of the channels you follow (the only permission asked of Twitch is to read your follows, `user:read:follows`). The key Twitch gives back (an access token) is revoked as soon as the list is read and is not stored. The list is only shown on screen; only the channels you pick are added to your channel list. No cookies are sent |
| GitHub (`api.github.com`) | Checking for a newer version (at most once a day; not done in the version installed from the Chrome Web Store). No cookies are sent |
| GitHub (`raw.githubusercontent.com`) | When you open "Groups" on the "➕ Add" tab of "📺 Channels": the list of channel packs and the packs in it (to show their channels’ icons). When you pick a group other than hololive in “Pick the channels you watch” in the first-run tour and press Next: that group’s pack. To auto-update the packs you added from the list (including the built-in hololive channels), about once a day while a Hakomado page is open: the list of channel packs and the packs that were updated. Not contacted otherwise. It only reads; nothing is sent. No cookies are sent |
| Your phone (same Wi-Fi) | Only while “📱 Watch on phone” on the top bar is on: the video and sound of the tiles in this tab go straight to the browser of your phone (any number of phones that scanned the QR code) over your home network (not over the internet, and through no relay server). The connection details are exchanged with the Hakomado Link app you installed on your PC, which passes them to the phone page. The phone page cannot be opened without the code in the QR code shown on your PC. If you turn on “New phones show nothing until allowed on this PC” in the settings, nothing is sent until you allow the phone on your PC; a phone you allowed gets a one-time key over the same encrypted connection as the video, so it can reconnect without asking again (it is forgotten when that browser tab on the phone is closed). Neither the video nor the sound is stored. While it is on, the extension receives the phone's remote controls (pause, rewind, skip, change the tile you hear) and returns the name and playback time of the tile you are listening to. While “📲 Add from phones” is accepting phones, phones that scanned the QR code get the list of your channels' streams and videos and Watch later (titles, channel names, times and thumbnail URLs) and the state of your tiles, and the extension receives what they pick, the name they enter, the browser type and the remote controls you allow. This also stays on your home network. While it runs, Hakomado Link announces a name (home.hakomado.local) on your home network so that phones can find your PC by name, and tells devices on the same network that ask for it the PC’s home network address (not over the internet; the code is not announced) |
| URLs you enter | Channel packs or images you load from a URL. No cookies are sent |
| Sites you put in URL tiles | The page is shown inside the tile (the same traffic as opening that site in the browser; the browser adds your sign-in cookies). So that you stay signed in inside the tile, the extension reads the cookies of sites you have allowed for URL tiles only, and shows copies of them only to that site's page inside this extension's screen (the original cookies' settings are not changed; the copies are removed when you close every multiview screen. Copies left after you revoke a site's access, and some cookies the page itself wrote inside the tile, stay in the storage that only this extension's screen can see until you close the browser. Cookies of incognito windows are not handled). Cookies the page writes inside the tile are saved back as that site's cookies. Cookie contents are not stored in the extension's storage or sent anywhere. The extension does not read or send that site's page content |

If you turn on “Keep checking for new videos while the multiview page is closed” in the settings (off by default), the extension also reads YouTube, Twitch and the schedule sites in the table above, in the same way, while the multiview page is closed and the browser is running.

About the schedule sites: access to Holodule is also asked for when you press the button that restores the initial channels while “📺 Channels” is empty. If you had turned on NIJISANJI, VSPO! or STPR in the settings of version 0.4.0 or earlier, that site is still read after updating even when no channel of that group is in your list (for channels you added one by one). To stop it, remove access to the site on Chrome’s extension management page. Sites you had turned off are not read until you allow them again.

When you press "Report on GitHub" under "Report a problem", the extension opens GitHub's new-issue page in a new tab with the error record and your environment (version, browser, OS) filled in.
The extension itself sends nothing; you review the page on GitHub and decide whether and what to submit.

When you press "𝕏 Post" on the share screen, the extension opens X's (`x.com`) post screen in a new tab and fills in the share image, the name and the import link.
To add the image, it asks for permission to access `x.com` the first time you press it (without it, you can still paste the image yourself).
The extension never posts; you review the post on X and decide whether and what to post.

When you press "📮 Post to the site" on the share screen, the extension opens the post screen of the sharing site Hakomado (`hakomado.contee.net`, run by the developer) in a new tab with that set's code filled in.
The code is placed after the "#" in the URL, so opening the page does not send it to the site. You review it on the site and decide whether to post (posting requires signing in).
When you press "Browse shared sets" on the share screen or the start screen, the extension opens the site's list of sets in a new tab.
When the QR in an image you paste into "📥 Import" is a set page on this site (`https://hakomado.contee.net/s/…`, made with "𝕏 Share" on the site's set page), the extension opens that page in a new tab.
Either way, this is the same as opening the page in your browser, so the site receives the visit to that page. The extension does not read the set from the site or send anything to it.
The page of a collab or "▶ Play in order" set on the site has a "🔖 Watch later" button. Pressing it opens the set's share link in a new tab, and this extension turns that tab into its own page that adds the set to Watch later (for videos whose titles are unknown, it reads YouTube's public information (oEmbed) once per video).
If you press "Add directly on the site" on that page and allow access to the site in Chrome, from then on you can add and remove sets right on the set's page. That happens inside your browser: the extension only tells the page whether that set is in your Watch later and, if something could not be added, how many people did not fit or why (a video in it is already in another card, or storage is full), and it does not share anything else in your Watch later. Either way, nothing is sent to a server.
How the site handles information is described in [the site's privacy policy](https://hakomado.contee.net/privacy).

Information on those services is handled under their own privacy policies
([Google](https://policies.google.com/privacy) / [GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) / [X](https://x.com/en/privacy)).

### Sharing with third parties

We never sell, transfer or share your information.

### Deleting your data

- Watch history, stats, the error record, playlists and so on can be cleared from their own screens
- ⚙ Settings › "Data" exports the stored information to a file
- Removing the extension deletes everything it stored in your browser

### Changes to this policy

If the way information is handled changes, this page will be updated along with the "Last updated" date above. The history of changes is in the [GitHub commit history](https://github.com/contee213/hakomado/commits/main/docs/privacy.md).

### Contact

Please use [GitHub Issues](https://github.com/contee213/hakomado/issues).
