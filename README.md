# JVClip

**Just Volleyball** の録画を試合ごとに分けて、スパイクやロングラリーのハイライトを自動で作る Windows アプリです。

[公式配布ページ](https://gloffis.com/products/jvclip/) · [最新版をダウンロード（Windows 64ビット）](https://github.com/gloffis/jvclip/releases/latest/download/jvclip_win64.zip) · [リリース履歴](https://github.com/gloffis/jvclip/releases)

## はじめに

1. `jvclip_win64.zip` を展開し、フォルダー内の `jvclip.exe` を起動します。
2. 録画を取り込んで「確認」を開き、ハイライトと試合全体を見比べます。
3. 「STUDIO」でラリーを選ぶと、元の録画とハイライトの採用状態を残したまま別の動画を保存できます。

**v1.4.0 は必須アップデートです。** 旧版に更新画面が表示されたら、新しい動画を取り込む前に更新してください。

### 自動録画と音声

FREE・PRO ともに、初回は自動録画、トレイ常駐、Windows 起動時の立ち上げがオンです。これまでに保存した設定は引き継ぎます。変更は **設定 → 06 自動録画** で行います。完全に終了するには、トレイのアイコンを右クリックして「終了」を選びます。

初期設定ではゲーム音だけを録音します。取得できない場合は無音で録画を続けます。「PC全体の音（通話を含む）」を許可すると、ゲーム音を取得できないときに通話や通知を含む PC の再生音が入ります。FREE では透かし付きの動画に加えて元の録画も保存します。

### 取り込みと試合の確認

OBS で録画した動画のスコアを読み取れない場合は、画面上端の切れや重なりを確認してください。**取り込み → 詳細** に原因と対処方法が表示されます。「報告をコピー」「GitHubで下書きを開く」には動画、ファイル名、保存先、プレイヤー名は含まれません。下書きは内容を確認してから投稿してください。

照合済みの試合で **INPUT** をオンにすると、映像に自分の操作、俯瞰図に狙った位置が表示されます。PRO では球速、チャージ量、選手の切り替え、操作履歴も利用できます。操作は試合データからの推定で、キー表示には現在の割り当てを使います。

途中退出した試合と次の試合が同じハイライトに入っている場合は、更新後に **取り込み → 対象の録画の「…」→ 再検出** を選びます。元の録画か「試合全体」の動画が必要です。

## 言語設定 / Language

FREE・PRO 共通で、初回は Windows の優先言語に従います。手動で選んで保存すると、画面と新しく書き出す動画の字幕・成績カードに反映されます。

Both plans follow your Windows language preferences by default. Save your selection to change the interface, captions in new videos and new player cards.

| 言語 / Language | 設定手順 / Steps |
|---|---|
| 日本語 | 設定 → 05 一般 → 言語 → 日本語 → 保存 |
| English | Settings → 05 General → Language → English → Save |
| 한국어 | 설정 → 05 일반 → 언어 → 한국어 → 저장 |
| 简体中文 | 设置 → 05 常规 → 语言 → 简体中文 → 保存 |
| 繁體中文 | 設定 → 05 一般 → 語言 → 繁體中文 → 儲存 |
| Português (Brasil) | Ajustes → 05 Geral → Idioma → Português (Brasil) → Salvar |
| Español | Ajustes → 05 General → Idioma → Español → Guardar |

## できること

| | FREE | PRO |
|---|---|---|
| 録画と試合の確認 | 自動録画、ハイライト、試合全体、俯瞰図、ラリー記録の JSON 保存 | FREE の全機能、試合分析、球速の表示 |
| STUDIO | ラリーを選んで横動画に保存、透かし付き | 透かしなし、縦動画、スロー、一時停止、俯瞰リプレイ |
| 見せ場と成績 | ラリーを手動で選択 | 珍プレー、1日の TOP 5・10、神レシーブ、決定ブロック、フレンド連携、戦績・相性、技術分析、成績カード |

**「名前を隠す」「音声なし」は両プランで使えます。** 自動で隠しきれない名前はドラッグで補正できます。音声にも名前が残ることがあるため、共有する前に完成した動画を最後まで確認してください。JVClip 独自解析による球速や落下位置は推定値です。

v1.4.0 の Windows 実行ファイルには発行元の署名がありません。アプリ内更新では更新情報の電子署名とファイルのハッシュを検証します。

非公式のファンメイドツールです。ゲームの開発元とは関係ありません。ご利用は自己責任でお願いします。

---

## English

JVClip splits your **Just Volleyball** recordings into matches and automatically picks highlights such as spikes and long rallies.

[Product page](https://gloffis.com/products/jvclip/) · [Download for Windows x64](https://github.com/gloffis/jvclip/releases/latest/download/jvclip_win64.zip) · [Release notes](https://github.com/gloffis/jvclip/releases)

Extract `jvclip_win64.zip` and run `jvclip.exe`. Import a recording, open **Review**, then use **STUDIO** to export selected rallies as a separate video. Your original recording and highlight picks stay intact.

- **FREE** includes automatic recording, highlights, full matches, a court view, per-rally JSON and watermarked landscape exports.
- **PRO** adds match analysis, ball speeds, daily TOP 5 and TOP 10, wild plays, great saves, winning blocks and plays with a friend. Review performance and technique, save player cards and export watermark-free videos in landscape or portrait with slow motion, freeze frames and court replays. Speeds and landing positions are estimates.
- **Both plans** offer **Hide names** and **Mute audio**. Drag to cover missed names and check the entire video and audio before sharing.

Turn on **INPUT** in a matched game to see your estimated controls and aim. PRO adds ball speed, charge levels, player switching and a timeline. Key labels follow your current bindings.

**v1.4.0 is a required update.** When prompted, update before importing new recordings. The Windows executable has no publisher signature. The in-app updater checks the signed update manifest and file hashes.

New FREE and PRO installations enable automatic recording, system tray mode and launch at Windows sign-in. Saved settings carry over. Change these options in **Settings → 06**. FREE keeps original recordings alongside watermarked exports.

By default, JVClip records game audio only. If that fails, recording continues silently. PC audio, including calls and notifications, is used as a fallback only if you enable it in Settings.

For OBS imports, make sure the scoreboard is visible at the top of the game window. Select **Import → Details** for an error code and a suggested fix. **Copy report** and **Open GitHub draft** omit videos, file names, paths and player names. Review the draft before posting.

If two matches were combined after you left one early, update JVClip, open **Import** and select **… → Re-detect** on the recording. Keep the original recording or full-match video available.

JVClip is an unofficial fan-made tool, unaffiliated with the game developer. Use it at your own risk.
