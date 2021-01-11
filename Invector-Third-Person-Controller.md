# 基本
## キャラ作成
- Invectorバー > Basic or Melee or Shooter > Create Controller
- 表示されたウィンドウで**キャラプレハブ**、**アニメーター**、**カメラ**、**HUD**を選択
  - アニメーターは既存をコピーしておく
- `V Third Person Controller`の項目の調整
  - Health, Stamina
  - Locomotion -> 走るときのアニメーション反応速度、加速度
- `V Melee Manager`の項目調整
  - `Hit Propaties`
    - Hit Damage Tags -> Enemyなどを設定
    - Hit Recoil Layer & Use Recoil -> 武器をはじくレイヤー設定
- `V Foot Step`で足音設定
  - 変更箇所 -> defaultSurfaceのAudio Clip

## インベントリ機能追加
- Invector > Invectory > Item Manager
  - プレイヤーにItem Managerが追加される
- `Item Manager` > Item List DataにItemListDataを追加
  - ItemListは既存のをコピーしておく
  - Open Item ListからItemListウィンドウを開く > アイテムを作成・追加する

## 役に立つUnity Event類
- On Dead