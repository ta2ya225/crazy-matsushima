# 松島海戦

明治の三景艦「松島」を指揮する、ブラウザで遊べる海戦ゲームです。宇宙戦（試作）と、宇宙装備の松島が海を900ノットで走る「水上戦闘（2194年）」「水上戦闘無双」も入っています。

**▶ 遊ぶ: https://ta2ya225.github.io/crazy-matsushima/**

## PV2（2分6秒・音が出ます）

[![松島海戦 PV2を再生する](media/pv2_thumb.jpg)](https://ta2ya225.github.io/crazy-matsushima/media/pv2.mp4)

画像を押すと再生します（約95MB）。定遠・キアサージ・ドレッドノート・アーレイバークが登場します。

## 最初のPV（1分7秒・音が出ます）

[![松島海戦 PVを再生する](media/pv_thumb.jpg)](https://ta2ya225.github.io/crazy-matsushima/media/pv.mp4)

画像を押すと再生します（約40MB）。

## 遊び方

- PC専用です。Chrome または Edge の新しい版と、マウスを使ってください
- インストールは不要です。最初の読み込みは約15MBあります
- 音が出ます。操作方法はタイトル画面にあります
- タイトル画面の「全画面」ボタンか F11 で全画面になります
- 古い版が表示されるときは Ctrl + F5 で読み込み直してください

## 画面写真

<table>
<tr>
<td width="50%"><a href="media/02_launch.jpg"><img src="media/02_launch.jpg" alt="打ち上げ" width="100%"></a></td>
<td width="50%"><a href="media/03_space.jpg"><img src="media/03_space.jpg" alt="宇宙戦" width="100%"></a></td>
</tr>
<tr>
<td width="50%"><a href="media/04_novgorod.jpg"><img src="media/04_novgorod.jpg" alt="円形砲艦ノヴゴロド" width="100%"></a></td>
<td width="50%"><a href="media/06_dingyuan.jpg"><img src="media/06_dingyuan.jpg" alt="定遠" width="100%"></a></td>
</tr>
<tr>
<td width="50%"><a href="media/05_reentry.jpg"><img src="media/05_reentry.jpg" alt="大気圏再突入" width="100%"></a></td>
<td width="50%"><a href="media/sea1.jpg"><img src="media/sea1.jpg" alt="夕暮れの砲戦" width="100%"></a></td>
</tr>
<tr>
<td width="50%"><a href="media/sea2.jpg"><img src="media/sea2.jpg" alt="敵艦の爆沈" width="100%"></a></td>
<td width="50%"><a href="media/sea3.jpg"><img src="media/sea3.jpg" alt="海の光線砲" width="100%"></a></td>
</tr>
<tr>
<td width="50%"><a href="media/sea4.jpg"><img src="media/sea4.jpg" alt="体当たり" width="100%"></a></td>
<td width="50%"><a href="media/rocket4.jpg"><img src="media/rocket4.jpg" alt="発進" width="100%"></a></td>
</tr>
</table>

### ロケットにつながれた松島

<table>
<tr>
<td width="50%"><a href="media/rocket1.jpg"><img src="media/rocket1.jpg" alt="ロケットとのつなぎ目" width="100%"></a></td>
<td width="50%"><a href="media/rocket2.jpg"><img src="media/rocket2.jpg" alt="打ち上げ前の全体" width="100%"></a></td>
</tr>
<tr>
<td width="50%"><a href="media/rocket3.jpg"><img src="media/rocket3.jpg" alt="艦橋から真下を見る" width="100%"></a></td>
<td width="50%"><a href="media/rocket5.jpg"><img src="media/rocket5.jpg" alt="縦長の全体" width="100%"></a></td>
</tr>
</table>

画面写真とPVは、ゲームの3Dモデルで撮影しています。一部は撮影用に視点や敵艦の配置を決めています。

## 使っているもの

3Dモデルは Codex（OpenAI）、ドレッドノートの3Dモデルとプログラムは Claude（Anthropic）で作りました。

3D描画に [three.js](https://threejs.org/)（MIT License）を使っています。海戦の曲は「勇敢なる水兵」（奥好義 作曲）、伊400戦の曲は「進撃追撃」（吉本光蔵 作曲）で、どちらも Codex で新しく編曲・制作しました（楽器の音: [VSCO 2 Community Edition](https://versilian-studios.com/vsco-community/)・[VCSL](https://github.com/sgossner/VCSL)〈Versilian Studios / Sam Gossner、CC0〉、[Musical Instrument Samples](https://theremin.music.uiowa.edu/mis.html)〈Lawrence Fritts / University of Iowa〉）。アーレイバーク戦とPV2後半の曲は「ワルキューレの騎行」（ワーグナー 作曲、ウィリアム・H・サンテルマン 編曲）で、[アメリカ海兵隊バンドの1984年の公開音源](https://www.marineband.marines.mil/Audio-Resources/Marine-Band-Albums/The-Bicentennial-Collection/Historic-Soloists-Continued/)を加工して使っています。宇宙戦と水上戦闘、PVの曲は行進曲「軍艦」（瀬戸口藤吉 作曲）で、[海上自衛隊東京音楽隊の公開音源](https://www.mod.go.jp/msdf/tokyoband/gunkan-3.html)を加工して使っています。

ドレッドノート戦の曲は「British grenadiers march」（イギリスの伝承曲、[Merry bad ending 編曲、OpenTracks](https://opentracks.com/bgm/detail/4520)）を加工したものです。キアサージ戦の曲は「星条旗よ永遠なれ」（スーザ 作曲）で、[アメリカ海兵隊バンドの2017年の演奏](<https://commons.wikimedia.org/wiki/File:Sousa%27s_%22The_Stars_and_Stripes_Forever%22_-_United_States_Marine_Band_(2017).mp3>)（公有）を加工したものです。

旗の画像は Wikimedia Commons のものです。定遠の前のマストの旗は [Flag of the Admiral of the Beiyang Fleet](https://commons.wikimedia.org/wiki/File:Flag_of_the_Admiral_of_the_Beiyang_Fleet.svg)（Sodacan 作、[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ja)、縦横比を変えて使用）、ほかの旗は公有です。全部の一覧は、ゲームのホーム画面の「クレジット」にあります。

## 利用規約

このゲームから音源（曲）のファイルを取り出して、ゲームとは別の用途に使うことを禁止します。遊ぶ方は、この規約を守ってください。違反が分かった場合は、利用の中止や公開の取り下げを求めるなど、適切に対応します。ゲームの実況や動画の公開は自由です。
