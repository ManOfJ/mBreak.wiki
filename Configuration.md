## Modのコンフィグ説明


### コンフィグの変更方法
- [ タイトル画面から Mods ] -> [ 一覧から mBreak を選択 ] -> [ Config ボタンを押下 ]
- [ ゲームメニュー ( ゲーム中 ESC ) の Mod Options... を選択 ] -> [ ]一覧から mBreak を選択 ] -> [ Config ボタンを押下 ]


#### このModのコンフィグで設定可能な項目は以下の通りです

- [採掘速度](#mining_speed)
- [採掘速度変更の有効/無効](#mining_speed_enabled)
- [連鎖破壊の有効/無効](#chain_destruction)
- [松明自動設置の有効/無効](#torch_placement)
- [松明が設置されるサイド](#placement_side)


--------
##### <a name="mining_speed"> 採掘速度
  [採掘速度の変更機能](Function#mining_speed)の速度を指定する( N倍速 )  
  コンフィグファイル上の名前は mining_speedmult  
  1 から 100 までの浮動小数点数が指定可能で､初期値は 2.5  
  [切り替えキー](Function#toggle_mining_speed)を押下するごとにこの機能の有効/無効が切り替わる


--------
##### <a name="mining_speed_enabled"> 採掘速度変更
  [採掘速度の変更機能](Function#mining_speed)の有効/無効を指定する  
  コンフィグファイル上の名前は mining_speedmult_enable  
  false ( 無効 ) か true ( 有効 ) のどちらかを指定可能で､初期値は true  
  [切り替えキー](Function#toggle_mining_speed)を押下するごとにこの項目が切り替わる


--------
##### <a name="chain_destruction"> 連鎖破壊
  [ブロックの連鎖破壊機能](Fucntion#chain_destruction)の有効/無効を指定する  
  コンフィグファイル上の名前は chain_destruction  
  false ( 無効 ) か true ( 有効 ) のどちらかを指定可能で､初期値は true  
  [切り替えキー](Function#toggle_chain_destruction)を押下するごとにこの項目が切り替わる


--------
##### <a name="torch_placement"> 松明の自動設置
  [松明の自動設置機能](Fucntion#torch_placement)の有効/無効を指定する  
  コンフィグファイル上の名前は torch_auto_placement  
  false ( 無効 ) か true ( 有効 ) のどちらかを指定可能で､初期値は true  
  [切り替えキー](Function#toggle_torch_placement)を押下するごとにこの項目が切り替わる


--------
##### <a name="placement_side"> 松明を設置するサイド
  [松明の自動設置機能](Fucntion#torch_placement)で設置されるサイド( 左/右 )を指定する  
  コンフィグファイル上の名前は torch_placement_side  
  left か right のどちらかを指定可能で､初期値は left  
  [切り替えキー](Function#toggle_placement_side)を押下するごとにこの項目が切り替わる


--------
