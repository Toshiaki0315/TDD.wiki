# テスト駆動開発に載っているJavaのサンプルコードをPythonに置き換えてみる。
## JavaからPythonにするときに躓いたところ
* アクセス修飾子としてprotectedがない。privateはアンダースコアを付けることで実装
* equalsが__eq__、toStringが、__repr__
* メソッド名と同じメンバーがあるとエラーになった。（文字列のcurrency変数をcurrency_strにしておいた）

## 環境
* VisualStudioCode
** Pythonのパスを設定しなおさないとpyenv指定のPythonが使えない。特にMacは標準のPythonを使われるとバージョン2なのでVisualStudioCodeでインストール使用するpylintあたりがインストールに失敗する
** TABが2文字だったのを4文字に設定
