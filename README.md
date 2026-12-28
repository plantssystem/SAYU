# SAYU for PS Vita

**8-voice binaural pan-jump virtual analog synthesizer for PS Vita (homebrew)**
**バイノーラル・パンジャンプ搭載 8音ポリ バーチャルアナログ・シンセ(PS Vita版)**

created by plantssystem

---

## 概要 / About

SAYU は、バーチャルアナログ・シンセです。Raspberry Pi Pico 2 版と同じシンセエンジンを PS Vita に載せ、画面下のタッチ鍵盤で演奏できます。

- **8音ポリフォニー**(UNISON ONで1音につき3ボイス)
- **BINAURAL PAN JUMP**: 発音のたびに音の定位が左右にランダムに飛びます。両耳の時間差と頭の陰影(ローパス)をシミュレートしているので、**ヘッドホンで聴くと音が頭の周りを飛び回ります**。飛び幅は PAN JUMP で 0〜100 に調整できます(起動時は100)。
- 2オシレーター(SAW / PULSE / TRI / NOISE)、SYNC、FM、ノイズ
- フィルター LP12 / LP24 / HP12 / BP12(レゾナンス、フィルターエンベロープ)
- アンプ・フィルターそれぞれの ADSR、LFO(ピッチ / フィルター)、GLIDE
- **アルペジエーター(UP / DOWN / UPDN / RAND)と LATCH**
- 5つのファクトリー・プリセットと、16個のユーザーパッチ保存
- 起動時のスプラッシュ画面、起動後は自動演奏デモ

*SAYU is a virtual analog synth with an 8-voice polyphonic engine and a binaural random pan jump on every note (interaural time difference + head-shadow filtering). Best with headphones.*

## 動作環境 / Requirements

- henkaku / enso 等でホームブリュー(VPK)が使えるPS Vita
- インストール用: VitaShell など
- **ヘッドホン推奨**

## インストール / Install

1. `SAYU.vpk` を Vita の `ux0:` などへ転送します。
2. VitaShell で `SAYU.vpk` を開いてインストールします。
3. LiveArea の「SAYU」(Title ID: `SAYU00001`)から起動します。

起動直後に 440Hz のテスト音が一瞬鳴ります(音声出力の確認用)。

## 使い方 / Controls

### 画面タッチ

| 場所 | 操作 |
|---|---|
| 画面下の鍵盤 | 弾く(最大6本同時。指を滑らせると音が移ります) |
| パラメーター一覧 | 行をタップで選択、スライダーを触ってそのまま値を変更 |
| 右のボタン | プリセット切替 / RANDOM / PANIC / ARP / LATCH / OCT± / SLOT± / SAVE / DELETE |

### ボタン

| ボタン | 動作 |
|---|---|
| 十字キー 上/下 | パラメーター選択 |
| 十字キー 左/右 | 値を変更(押し続けでリピート) |
| ○ / ✕ | 次のプリセット / 前のプリセット |
| △ | RANDOM(ランダム音色) |
| □ | ARP 切替 |
| L / R | 鍵盤のオクターブ down / up |
| START | 終了 |

スプラッシュ画面は、タッチか ○ / ✕ / START で飛ばせます。

### アルペジエーターと LATCH

- 起動直後は、デモの自動演奏が流れています(ヘッダーに `DEMO`)。**鍵盤を押すとデモは止まり**、通常の演奏になります。
- **ARP**(ボタン or □)をONにすると、押さえた鍵盤の音がアルペジオになります(2オクターブ展開)。ヘッダーに `ARP` と表示されます。
- **LATCH** をONにすると、指を離してもアルペジオが鳴り続けます。新しく鍵盤を押すと、前の和音が新しい和音に置き換わります。LATCHをOFFにすると保持が解除されます(ヘッダーは `ARP LATCH`)。
- BPM と モードは `ARP BPM` / `ARP MODE`(UP / DOWN / UPDN / RAND)で変更します。

## プリセットとユーザーパッチ / Presets and user patches

ファクトリー・プリセット: `CLASSIC LEAD` / `PWM STRING` / `SYNC SCREAM` / `SUPER UNISON` / `ANALOG BASS`

ユーザーパッチは16個まで保存できます。

1. `SLOT -` / `SLOT +` で保存先の番号を選びます。
2. `SAVE` で保存、`DELETE` で削除します。
3. 保存したパッチは、プリセットと同じように `PRESET` ボタンで呼び出せます。

保存ファイル: `ux0:data/SAYU/user.bin`

※ PAN JUMP / BINAURAL / ARP LATCH はパッド全体の設定で、パッチには保存されません。

## ビルド / Build

[VitaSDK](https://vitasdk.org/) が必要です。

```sh
export VITASDK=/home/os/vitasdk      # VitaSDK のインストール先
./build.sh                            # build/SAYU.vpk ができます
```

ソース構成:

| ファイル | 内容 |
|---|---|
| `src/dsp.h` | シンセエンジン(Pico 2 版と共通) |
| `src/app.h` | UI、スプラッシュ、タッチ鍵盤、アルペジエーター、パッド保存 |
| `src/gfx.h`, `src/font8x16.h` | ソフトウェア描画(960x544)とビットマップフォント |
| `src/main.cpp` | Vita 用の入出力(画面・タッチ・ボタン・オーディオ) |

## Pico 2 版との違い / Differences from the Pico 2 version

- USB-MIDI 入力はありません(Vita には実用的な USB ホストがないため)。タッチ鍵盤で演奏します。
- 画面は 960x544 で、タッチ操作に対応しています。
- シンセエンジン(音)は同じです。

## クレジット / Credits

created by plantssystem

- GitHub: https://github.com/plantssystem
- X: https://x.com/plantssystem89
