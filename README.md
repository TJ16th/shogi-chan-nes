
# 将棋ちゃん / Shogi Chan

ファミコン向けに作った将棋ゲームです。CPUとの通常対局と、カフェ・ジャズバー・ホテルを巡る全3局のストーリーモードで遊べます。

ファミコンの限られた性能で強い将棋AIを作れたら面白そうだ、と思って作ったゲームです。2026年の世界将棋AI電竜戦に合わせて完成させたものの、公開を忘れていました。AIはそこまで強くなりませんでしたが、せっかく作ったので公開します。

https://github.com/user-attachments/assets/34aadae4-f4b4-4498-9eb5-f5f89a17eb26

Shogi Chan is a homebrew shogi game for the Famicom (NES). Play a single match against the computer or a three-match story set in a café, a jazz bar, and a hotel.

I made this game to see how strong a shogi AI I could build within the limits of the Famicom (NES). I finished it in time for the 2026 World Shogi AI Denryu-sen and then forgot to release it. The AI didn’t turn out particularly strong, but I’d still like to share the game.

https://github.com/user-attachments/assets/64c7146c-2199-47a4-9f95-27cd9ce8701d

## ダウンロード / Downloads

[GitHub Releases](https://github.com/TJ16th/shogi-chan-nes/releases)

| 配布物 / Package | 内容 / What you need |
| --- | --- |
| **日英ROM版 / Japanese and English ROMs** | MMC5・NES 2.0対応エミュレーターで遊べます。 / Bring an emulator that supports MMC5 and NES 2.0. |
| **Windowsお手軽セット / Windows easy-start** | Windows 10・11（x64）向け。初回起動時に公式MesenCEからMesen 2.2.1を取得します。 / For Windows 10 or 11 (x64). Downloads Mesen 2.2.1 from the official release on first launch. |
| **[Windows USI版 / Windows USI](https://github.com/TJ16th/shogi-chan-nes/releases/download/t2-28/shogi-chan-t2-28-usi-windows-x64-think-time-30s-default.zip)** | Mesen 2.2.1・Node.js 24 LTS・USI対応の将棋GUIが必要です。将棋所5.7.0で対局確認済みです。ShogiGUI 0.0.8.8では、初期値の `30s` と設定変更後の `10s` の両方で対局を確認しました。強さは「つよい」に固定です。通常探索の初期値はファミコン実機で約30秒分（1800フレーム）です。エンジン設定の `NES_ThinkTime` で約10秒分（600フレーム）も選べます。対局ソフトの持ち時間や秒読みで思考枠は変わりません。 / Requires Mesen 2.2.1, Node.js 24 LTS, and a USI-compatible shogi GUI. Match play was verified in Shogidokoro 5.7.0. In ShogiGUI 0.0.8.8, match play was verified with both the default `30s` setting and the manually selected `10s` setting. The engine always uses the ROM’s Strong setting. The default search budget is about 30 seconds on a real Famicom (1800 frames). Select `10s` under `NES_ThinkTime` in the engine settings for about 10 seconds (600 frames). GUI time controls do not change the search budget. |

各ZIPに日英の説明と利用条件が入っています。無料で遊べます。実況動画・ライブ配信・収益化も歓迎です。事前連絡は不要ですが、動画や配信のリンクを教えてもらえるとうれしいです。

Each ZIP has Japanese and English instructions and terms of use. The game is free to play. Gameplay videos, livestreams, and monetization are welcome. There’s no need to ask first, but I’d love to see a link if you share your gameplay.
