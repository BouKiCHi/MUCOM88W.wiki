# 使用方法
1. song.binをmucomWDotNetで作成する

https://github.com/BouKiCHi/mucomWDotNET/releases/tag/200510

コンパイラでは-c 22と指定し、22トラックの状態にします。

2. embuildをクローンする

git clone https://github.com/BouKiCHi/embuild.git

ツールとベースとなるイメージが必要なので中のREADMEに従って準備。
embuildのプロジェクトルートにmucom88Wをmucom88emとしてクローンして、

git clone https://github.com/BouKiCHi/MUCOM88W.git mucom88em
でOKだと思います。未確認です。

3. make_image.batを実行する。

4. エミュレータでdisk.d88を開く
２つのポート(44hとA8h)で音源が認識できるようにしてください。また、V2モードにしてください。
チップのチェックはしていません。
