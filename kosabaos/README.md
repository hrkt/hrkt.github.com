# KosabaOS on Wasm デモ

自作 OS KosabaOS（RISC-V）を、Wasm 化した RISC-V エミュレータ
riscv-rust の上で無改造で動かすデモです。カーネルを Wasm 向けに
書き直したものではなく、QEMU virt 向けにビルドした KosabaOS の
バイナリをそのままエミュレータに載せています。

ページを開くと OpenSBI が起動し、続いて KosabaOS が立ち上がって、
シェル Nish のプロンプトが出ます。ターミナルにそのまま打てます。

## 使い方

プロンプトでコマンドを打ってください。例:

```
ls
run uux.elf wiki 富士山
run uux.elf wiki RISC-V > out.txt
cat out.txt
help
```

`uux.elf` はホストブリッジの例です。ゲスト側が専用デバイスへ
リクエスト行を書き、ページ側の JavaScript が fetch して結果を
返します。現在対応しているのは `wiki` のみで、日本語版 Wikipedia
の要約を取得します。ネットワークスタックを持たない OS が、
ブラウザの力を借りて外部サービスに触れる形です。

ファイルシステムは埋め込みの ramdisk で、ページを再読み込みすると
初期状態に戻ります。

## 構成

- `index.html` — デモページ本体。エミュレータの駆動と
  ホストブリッジ（wiki fetch）を含む。
- `pkg/` — riscv-rust を Wasm 化したものと wasm-bindgen の
  JS グルー。
- `xtermjs/` — ターミナル表示用の xterm.js 同梱コピー。
- `kosabaos.elf` — OpenSBI v0.8 の fw_payload 形式で、
  KosabaOS の virt 版カーネル（ユーザープログラムと埋め込み
  ramdisk を含む、約 9.3MB）を payload として埋め込んだもの。
  OpenSBI は現行版（1.5.1）がこのエミュレータで起動しなかった
  ため、動作確認できた v0.8 を使っています。
- `riscv-rust-fork.patch` — riscv-rust への手直し一式
  （未実装 MMIO の読みを 0 にする、ホストブリッジデバイス追加、
  wasm-bindgen のバージョン更新など）。
- `LICENSES/` — 同梱物のライセンス文。

## ローカルで開く

静的配信が必要です（file:// では fetch が通らない）。

```sh
python3 -m http.server 8000
# ブラウザで http://localhost:8000/
```

## 再ビルド手順（要約）

1. KosabaOS の virt 版カーネルをビルドし、`kernel.bin` を作る。
2. OpenSBI v0.8 を fw_payload 形式でビルドし、payload に
   `kernel.bin` を指定する。生成物を `kosabaos.elf` として置く。
   ビルド時の指定は
   `PLATFORM=generic PLATFORM_RISCV_ISA=rv64imafdc_zicsr_zifencei`
   と RISC-V 向けクロスコンパイラ、`FW_PAYLOAD_PATH` に
   `kernel.bin` の絶対パス。
3. riscv-rust に `riscv-rust-fork.patch` を当て、
   `wasm32-unknown-unknown` 向けにビルドして、wasm-bindgen
   （0.2.130）で JS グルーを生成し `pkg/` に置く。

## ライセンス

- riscv-rust: MIT（`LICENSES/riscv-rust-MIT.txt`）
- OpenSBI: BSD-2-Clause（`LICENSES/OpenSBI-BSD-2-Clause.txt`）
- xterm.js: MIT（`LICENSES/xterm.js-MIT.txt`）

KosabaOS 本体は https://github.com/hrkt/KosabaOS にあります。
