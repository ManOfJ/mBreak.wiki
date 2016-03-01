
##### このModのコンフィグで設定可能な項目は以下の通りです
  - [採掘速度の乗数](#ms)
  - [連鎖破壊](#cd)
  - [松明の自動設置](#atp)
  - [採掘高速化のトグルキー](#tmsm)
  - [連鎖破壊のトグルキー](#tcd)
  - [松明自動設置のトグルキー](#tatp)

--------

#### <a name="ms"> 採掘速度の乗数 / Mining speed multiplier
  [採掘速度の高速化機能](Function#msm)の速度を指定する  
  コンフィグファイル上の名前は mining_speedmult  
  0 から 100 の間で指定が可能で､初期値は 2.5  
  この値を 0 にすると[ハーベスト判定](Function#hvst)が真の場合にブロックが破壊できなくなる  

--------

#### <a name="ms"> 連鎖破壊 / Chain destruction
  [ブロックの連鎖破壊機能](Fucntion#cd)の有効/無効を指定する  
  コンフィグファイル上の名前は chain_destruction  
  false ( 無効 ) か true ( 有効 ) のどちらかを指定可能で､初期値は true

--------

#### <a name="ms"> 松明の自動設置 / Auto torch placement
  [松明の自動設置機能](Fucntion#atp)の有効/無効を指定する  
  コンフィグファイル上の名前は torch_auto_placement  
  false ( 無効 ) か true ( 有効 ) のどちらかを指定可能で､初期値は true

--------

#### <a name="ms"> 採掘高速化のトグルキー / Toggle key for multi speed mining
  ゲーム中､[採掘速度の高速化機能](Function#msm)の有効/無効を切り替えるショートカットキーを指定する
  コンフィグファイル上の名前は toggle_mining_speedmult  
  設定方法に関しては[トグルキーの設定](#tglk)を参照  
  このショートカットキーで変更した機能の有効/無効状態はゲーム終了時に__保存されない__

--------

#### <a name="ms"> 連鎖破壊のトグルキー / Toggle key for chain destruction
  ゲーム中､[ブロックの連鎖破壊機能](Function#cd)の有効/無効を切り替えるショートカットキーを指定する
  コンフィグファイル上の名前は toggle_chain_destruction  
  設定方法に関しては[トグルキーの設定](#tglk)を参照  
  このショートカットキーで変更した機能の有効/無効状態はゲーム終了時に__保存されない__

--------

#### <a name="ms"> 松明自動設置のトグルキー / Toggle key for auto torch placement
  ゲーム中､[松明の自動設置機能](Function#atp)の有効/無効を切り替えるショートカットキーを指定する
  コンフィグファイル上の名前は toggle_torch_auto_placement  
  設定方法に関しては[トグルキーの設定](#tglk)を参照  
  このショートカットキーで変更した機能の有効/無効状態はゲーム終了時に__保存されない__

--------

#### <a name="tglk"> トグルキーの設定 / Setting the toggle key
  この項目には複数の値を指定することができる  
  指定可能な値は [この一覧](http://legacy.lwjgl.org/javadoc/constant-values.html#org.lwjgl.input.Keyboard.KEY_0) のうち Constant Field の値が KEY\_ で始まるものの KEY\_ 以降の文字列 ( KEY_0 であれば 0 ) で､大文字/小文字は問わない  
  設定された値のうち最初の値がプライマリキーとして扱われ､以降の値はコンビネーションキーとして扱われる  
    - プライマリキーとはゲームのキーコンフィグ画面に表示されるキー ( スクリーンショットなら F2 )  
    - コンビネーションキーとはプライマリキーに加えて押下しなければいけないキー ( テキスト貼り付け[ CTRL + V ]の CTRL がこれにあたる )  
  以下のような設定であれば 左Shift + 左Ctrl + P キーを押下することでトグルが可能となる
  ```
  S:toggle_mining_speedmult <
      p
      lshift
      lcontrol
   >
  ```
  ゲーム内コンフィグGUIでの画面
  ![IMAGE](http://i.imgur.com/T2PIUPQ.png "ConfigGUI")

--------
