# Hakomado プライバシーポリシー / Privacy Policy

[日本語](#日本語) | [English](#english)

最終更新 / Last updated: 2026-12-16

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
- 同時視聴で決めた、動画ごとの本編の位置
- ⚾ ドラフトの指名の答えと、同時に配信中の登録チャンネルのどちらを長く聞いたかの 1 日ごとの記録 (ドラフトの上位・中位・下位を出すためだけに使います。分数は日が変わったら捨て、どちらが上かだけを残します。上限を超えたら古いものから消えます)
- 配信状況を調べるために YouTube・Twitch から読んだもの (チャンネルごとの新しい配信・動画の ID と題名・日時、配信の状態と実際の開始・終了、枠に入れた Twitch の VOD・クリップの題名・チャンネル名など。取り直せる一時的な保存で、古いものは自動で消えます)
- ライブラリの 🤝 (コラボの判定) の判定の記録 (当たっているかを確かめるため。8 日で消えます)
- 動画ごとの音の大きさ (🎚 音量ミキサーの「聞こえる大きさをそろえる」と、コラボ再生の帯の「〰 波形」(合わせる作業入りの版だけ) のため。0.1 秒ごとの数字だけで、音そのものは残しません。100 本まで)
- この拡張機能のスクリプトで起きたエラーの記録 (新しい順に最大 100 件。7 日たつと消えます)
- 枠にドロップした動画ファイルの場所 (開き直したときに同じファイルを再生するため。ファイルの中身は保存も送信もしません)

### 通信する相手と内容

この拡張機能が通信するのは次の相手だけです。どれも、表示に必要な情報を取りに行くためのもので、上の保存情報は送りません。

| 相手 | 内容 |
| --- | --- |
| YouTube (`www.youtube.com`, `i.ytimg.com`, `yt3.googleusercontent.com`, `yt3.ggpht.com`) | 配信・動画・チャンネル・再生リストの情報とサムネイル・チャンネルのアイコン、プレイヤーとライブチャットの表示。「⚙ チャンネルの管理」の「YouTube の登録チャンネル」の「選んで追加」を押したときだけ、登録チャンネルの一覧を読みます (選んだチャンネルだけをブラウザの中に保存し、一覧はどこにも送りません)。そうして追加したチャンネルがあるときは、アドオン「YouTube の登録チャンネル」(設定 › 新着の確認 の「配信予定サイト」で OFF にできます) が登録チャンネルのフィードを読み (そのチャンネルに 📌 ピックアップがあれば 3 分、無ければ 15 分ごと。設定で長くできます。「⟳ 更新」を押したときも 2 分に 1 回まで)、配信中・配信予定を調べます (配信の ID・チャンネル ID・開始予定だけをブラウザの中に一時保存します)。メンバー限定配信も見られるように、ブラウザでログインしている YouTube の Cookie が付きます (YouTube を普通に見るときと同じです)。⏱ アーカイブ同期を入れた版 (実験的な機能。Chrome ウェブストアの版には入っていません) だけ、同期の調整の「〰 波形」や 🎬 同時視聴の画面のタイマー探しのために、枠に入れたアーカイブの視聴ページを画面の外で音を出さずに開き、音の大きさや画面のタイマーをブラウザの中で読みます (枠と同じく YouTube のアカウントで開きます。読んだものは送りません) |
| ホロジュール (`schedule.hololive.tv`) | 初期データのチャンネルの配信予定 (設定 › 新着の確認 の「配信予定サイト」で ON のときだけ。初期値は ON)。Cookie は送りません |
| にじさんじ公式サイト (`www.nijisanji.jp`) | にじさんじのライブスケジュール (設定 › 新着の確認 の「配信予定サイト」で「にじさんじ」を ON にしたときと、インストール直後の使い方ツアーの「見たいチャンネルを選ぶ」でそのグループを選んで「次へ」を押したときだけ。初期値は OFF)。Cookie は送りません |
| ぶいすぽっ!のスケジュールサイト (`www.vspo-schedule.com`。有志による非公式のサイト) | ぶいすぽっ!の配信スケジュール (設定 › 新着の確認 の「配信予定サイト」で「ぶいすぽっ!」を ON にしたときと、インストール直後の使い方ツアーの「見たいチャンネルを選ぶ」でそのグループを選んで「次へ」を押したときだけ。初期値は OFF)。Cookie は送りません |
| STPR の配信予定のデータ (`schedule-share-json.s3.ap-northeast-1.amazonaws.com`。schedule.stpr.com が使っているもの) | STPR の公式の配信予定 (設定 › 新着の確認 の「配信予定サイト」で「STPR (すとぷり)」を ON にしたときと、インストール直後の使い方ツアーの「見たいチャンネルを選ぶ」でそのグループを選んで「次へ」を押したときだけ。初期値は OFF)。Cookie は送りません |
| Twitch (`www.twitch.tv`, `player.twitch.tv`, `clips.twitch.tv`, `gql.twitch.tv`, `static-cdn.jtvnw.net`) | 枠に Twitch の URL を入れたときだけ、Twitch の公式の埋め込みプレイヤー (クリップはクリップ用の埋め込み) とチャットを表示します。チャンネル一覧に Twitch のチャンネルを登録したときは、そのチャンネルの公開ページを読み、名前・アイコン・配信中かどうか・最近の VOD を調べます (1 チャンネル 2 分に 1 回まで)。枠に入れた VOD は、枠の情報・枠の名前・視聴履歴に出すために (コラボ再生でそろえるためにも)、VOD の公開ページから題名・チャンネル名・配信の開始時刻を読みます。枠に入れたクリップは、同じ目的で、クリップの公開ページから題名・チャンネル名・サムネイルを読みます。枠の Twitch のライブを共有・あとで見る・再生リストに入れるときだけ、その配信の VOD の番号を `gql.twitch.tv` に聞きます (送るのはチャンネルの名前だけです)。弾幕を ON にしたチャンネルのライブでは、埋め込みチャット欄に出たコメントを読んで枠の中に流します (保存も送信もしません)。VOD の枠で弾幕か 💬 チャット欄を ON にしている間だけ、その VOD のチャットを再生位置に合わせて `gql.twitch.tv` から読み、弾幕とチャット欄に出します (送るのは VOD の番号と再生位置だけです。読んだコメントは保存も送信もしません)。チャンネルのアイコン・サムネイル・チャットのスタンプの画像を表示します。この拡張機能からの取得では Cookie を送りません (埋め込みプレイヤーとチャット欄は、Twitch のページを開くのと同じく、ブラウザでログインしている Twitch アカウントのまま表示されます) |
| GitHub (`api.github.com`) | 新しい版が出ていないかの確認 (1 日 1 回まで。Chrome ウェブストアから入れた版では行いません)。Cookie は送りません |
| GitHub (`raw.githubusercontent.com`) | ⚙ チャンネルの管理の「チャンネルパック」の「一覧を表示」を押したときに、チャンネルパックの一覧と選んだパック。インストール直後の使い方ツアーの「見たいチャンネルを選ぶ」で、ホロライブのほかのグループを選んで「次へ」を押したときに、そのグループのパック。一覧から追加したパック (初めから入っているホロライブを含む) の自動更新のため、Hakomado の画面を開いている間 1 日 1 回くらい、チャンネルパックの一覧と、更新されたパック。それ以外では通信しません。読むだけで、送るものはありません。Cookie は送りません |
| 利用者が指定した URL | 利用者が URL を入れて読み込んだチャンネルパックや画像。Cookie は送りません |
| 利用者が URL の枠に入れたサイト | そのページを枠の中に表示します (ブラウザでそのサイトを開くのと同じ通信で、ログインの Cookie はブラウザが付けます)。枠の中でもブラウザのログインのまま見られるように、利用者が URL の枠で許可したサイトの Cookie だけを読み、その写しを、この拡張機能の画面の中の、そのサイトのページにだけ見せます (元の Cookie の設定は変えません。写しは、マルチビュー画面をすべて閉じたときに消します。サイトの許可を外したあとに残っていた写しと、枠の中のページが書いた Cookie の一部は、ブラウザを閉じるまで、この拡張機能の画面の中専用の場所に残ります。シークレット ウィンドウの Cookie は扱いません)。枠の中のページが書いた Cookie は、そのサイトの Cookie として書き戻します。Cookie の中身を拡張機能の保存場所に入れたり、外部へ送ったりはしません。そのサイトのページの内容も、読んだり送ったりしません |

「不具合の報告」で「GitHub で報告」を押すと、エラーの記録と環境 (版・ブラウザ・OS) を書き込んだ GitHub の Issue 作成画面を新しいタブで開きます。
この拡張機能からは送信しません。送るかどうか・何を送るかは、利用者が GitHub の画面で確かめて決めます。

共有画面の「𝕏 に投稿」を押すと、X (`x.com`) の投稿画面を新しいタブで開き、共有画像・名前・取り込み用リンクを入れます。
画像を入れるために、初めて押したときに `x.com` へのアクセスの許可を求めます (許可しなくても、画像を貼り付けて使えます)。
この拡張機能は投稿しません。投稿するかどうか・何を投稿するかは、利用者が X の画面で確かめて決めます。

共有画面の「📮 サイトに投稿」を押すと、共有用のサイト Hakomado (`hakomado.contee.net`。開発者が運営) の投稿画面を新しいタブで開き、そのセットのコードを入れます。
コードは URL の「#」の後ろに入れるので、開いただけではサイトに送られません。投稿するかどうかは、利用者がサイトの画面で確かめて決めます (投稿にはログインが要ります)。
「📥 インポート」に貼った画像の QR が、このサイトのセットのページ (`https://hakomado.contee.net/s/…`。サイトのセットのページの「𝕏 で共有」で作った画像) のときは、そのページを新しいタブで開きます。
ブラウザでそのページを開くのと同じで、サイトにはそのページへのアクセスが届きます。この拡張機能がサイトからセットを読んだり、サイトへ何かを送ったりはしません。
サイトでの情報の扱いは、[サイトのプライバシーポリシー](https://hakomado.contee.net/privacy) に書いています。

これらのサービスでの情報の扱いは、それぞれのプライバシーポリシーに従います
([Google](https://policies.google.com/privacy) / [GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) / [X](https://x.com/ja/privacy))。

### 第三者への提供

利用者の情報を、販売・譲渡・共有することはありません。

### 消し方

- 視聴履歴・エラーの記録・再生リストなどは、それぞれの画面から消せます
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
- The feature position of each video that you set for watch-along viewing
- Your picks in the ⚾ draft, and a daily record of which of two channels in your list that were live at the same time you listened to longer (used only to place channels in the upper, middle or lower part of the draft results; the minutes are discarded when the day changes and only which one was longer is kept; the oldest records are deleted once the limit is reached)
- What was read from YouTube and Twitch to check stream status (recent stream and video IDs, titles and dates per channel, each stream's state and actual start/end times, and the titles and channel names of Twitch VODs and clips in tiles; a temporary cache that can be fetched again, and old entries are deleted automatically)
- A record of how the library's 🤝 (collab) grouping judged each pair (to check its accuracy; deleted after 8 days)
- Each video's loudness (for the 🎚 Volume mixer's "Even out how loud tiles sound" and, only in the build with collab play adjusting, the collab strip's 〰 waveforms; only numbers every 0.1 s, never the sound itself; up to 100 videos)
- A record of errors raised by the extension's own scripts (up to 100 entries, newest first; each is deleted after 7 days)
- The location of video files you dropped into tiles (so the same file plays when you reopen the screen; the file's contents are never stored or sent)

### Who the extension talks to

The extension only connects to the following. Each connection fetches what is needed for display; none of the stored information above is sent.

| Destination | What |
| --- | --- |
| YouTube (`www.youtube.com`, `i.ytimg.com`, `yt3.googleusercontent.com`, `yt3.ggpht.com`) | Information and thumbnails for streams, videos, channels and playlists, and channel icons; showing the player and live chat. Only when you press "Choose and add" under "Your YouTube subscriptions" in "⚙ Manage channels", your subscriptions list is read (only the channels you pick are saved in your browser; the list is not sent anywhere). While such channels are in your list, the "YouTube subscriptions" add-on (can be turned off in Settings › Checking for new posts › Schedule sites) reads your subscriptions feed to find live and upcoming streams (every 3 minutes if one of those channels is a 📌 pick, otherwise every 15 minutes; you can make this longer in settings; even when you press "⟳ Refresh", at most once every 2 minutes) (only video IDs, channel IDs and start times are kept in your browser, temporarily). Requests carry the cookies of the YouTube account you are signed in to in the browser, so members-only streams work (the same as visiting YouTube normally). Only in the build with archive sync (an experimental feature not included in the Chrome Web Store version): for the sync waveform and the on-screen timer search of 🎬 watch-along, the watch pages of archives in your tiles are opened off screen without sound, and their loudness or on-screen timer is read inside the browser (opened with your YouTube account, like the tiles; nothing read is sent) |
| Holodule (`schedule.hololive.tv`) | Stream schedules for the bundled channels (only while the add-on is on under Settings › Checking for new posts › Schedule sites; on by default). No cookies are sent |
| NIJISANJI website (`www.nijisanji.jp`) | The NIJISANJI live schedule (only while the NIJISANJI add-on is on — you turn it on under Settings › Checking for new posts › Schedule sites, or by picking that group in “Pick the channels you watch” in the first-run tour and pressing Next; off by default). No cookies are sent |
| VSPO! schedule site (`www.vspo-schedule.com`, an unofficial fan site) | The VSPO! stream schedule (only while the VSPO! add-on is on — you turn it on under Settings › Checking for new posts › Schedule sites, or by picking that group in the first-run tour and pressing Next; off by default). No cookies are sent |
| STPR schedule data (`schedule-share-json.s3.ap-northeast-1.amazonaws.com`, used by schedule.stpr.com) | The official STPR stream schedule (only while the STPR add-on is on — you turn it on under Settings › Checking for new posts › Schedule sites, or by picking that group in the first-run tour and pressing Next; off by default). No cookies are sent |
| Twitch (`www.twitch.tv`, `player.twitch.tv`, `clips.twitch.tv`, `gql.twitch.tv`, `static-cdn.jtvnw.net`) | Only when you put a Twitch URL into a tile: shows Twitch's official embedded player (the clip embed for clips) and chat. For Twitch channels you add to the channel list: reads the channel's public page to get its name, icon, whether it is live and its recent VODs (at most once every 2 minutes per channel). For VODs in tiles: reads the VOD's public page for its title, channel name and stream start time (to show them in tile info, the tile name and watch history, and to line them up for collab play). For clips in tiles: reads the clip's public page for its title, channel name and thumbnail, for the same purposes. Only when you share a Twitch live tile, save it to Watch later or add it to a playlist: asks `gql.twitch.tv` for the VOD number of that stream (only the channel name is sent). With danmaku on for a live channel: reads the comments shown in the embedded chat and scrolls them in the tile (not stored or sent anywhere). Only while danmaku or the 💬 chat panel is on for a VOD tile: reads that VOD's chat from `gql.twitch.tv` in step with the playback position and shows it as danmaku and in the chat panel (only the VOD number and the playback position are sent; the comments are not stored or sent anywhere). Shows channel icons, thumbnails and chat emotes. The extension's own requests send no cookies (the embedded player and chat appear with the Twitch account you are signed in to in the browser, the same as opening Twitch) |
| GitHub (`api.github.com`) | Checking for a newer version (at most once a day; not done in the version installed from the Chrome Web Store). No cookies are sent |
| GitHub (`raw.githubusercontent.com`) | When you press "Show the list" under "Channel packs" in Manage channels: the list of channel packs and the pack you choose. When you pick a group other than hololive in “Pick the channels you watch” in the first-run tour and press Next: that group’s pack. To auto-update the packs you added from the list (including the built-in hololive channels), about once a day while a Hakomado page is open: the list of channel packs and the packs that were updated. Not contacted otherwise. It only reads; nothing is sent. No cookies are sent |
| URLs you enter | Channel packs or images you load from a URL. No cookies are sent |
| Sites you put in URL tiles | The page is shown inside the tile (the same traffic as opening that site in the browser; the browser adds your sign-in cookies). So that you stay signed in inside the tile, the extension reads the cookies of sites you have allowed for URL tiles only, and shows copies of them only to that site's page inside this extension's screen (the original cookies' settings are not changed; the copies are removed when you close every multiview screen. Copies left after you revoke a site's access, and some cookies the page itself wrote inside the tile, stay in the storage that only this extension's screen can see until you close the browser. Cookies of incognito windows are not handled). Cookies the page writes inside the tile are saved back as that site's cookies. Cookie contents are not stored in the extension's storage or sent anywhere. The extension does not read or send that site's page content |

When you press "Report on GitHub" under "Report a problem", the extension opens GitHub's new-issue page in a new tab with the error record and your environment (version, browser, OS) filled in.
The extension itself sends nothing; you review the page on GitHub and decide whether and what to submit.

When you press "𝕏 Post" on the share screen, the extension opens X's (`x.com`) post screen in a new tab and fills in the share image, the name and the import link.
To add the image, it asks for permission to access `x.com` the first time you press it (without it, you can still paste the image yourself).
The extension never posts; you review the post on X and decide whether and what to post.

When you press "📮 Post to the site" on the share screen, the extension opens the post screen of the sharing site Hakomado (`hakomado.contee.net`, run by the developer) in a new tab with that set's code filled in.
The code is placed after the "#" in the URL, so opening the page does not send it to the site. You review it on the site and decide whether to post (posting requires signing in).
When the QR in an image you paste into "📥 Import" is a set page on this site (`https://hakomado.contee.net/s/…`, made with "𝕏 Share" on the site's set page), the extension opens that page in a new tab.
This is the same as opening the page in your browser, so the site receives the visit to that page. The extension does not read the set from the site or send anything to it.
How the site handles information is described in [the site's privacy policy](https://hakomado.contee.net/privacy).

Information on those services is handled under their own privacy policies
([Google](https://policies.google.com/privacy) / [GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) / [X](https://x.com/en/privacy)).

### Sharing with third parties

We never sell, transfer or share your information.

### Deleting your data

- Watch history, the error record, playlists and so on can be cleared from their own screens
- ⚙ Settings › "Data" exports the stored information to a file
- Removing the extension deletes everything it stored in your browser

### Changes to this policy

If the way information is handled changes, this page will be updated along with the "Last updated" date above. The history of changes is in the [GitHub commit history](https://github.com/contee213/hakomado/commits/main/docs/privacy.md).

### Contact

Please use [GitHub Issues](https://github.com/contee213/hakomado/issues).
