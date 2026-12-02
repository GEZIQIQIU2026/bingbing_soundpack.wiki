Welcome to the bingbing_soundpack wiki!
冰冰冰 · 受击音效  |  Minecraft Java 1.21.11
=================================================

【安装】
把 "冰冰冰受击音效-1.21.11.zip" 整个丢进
  .minecraft\resourcepacks\
然后在游戏里：选项 → 资源包 → 把本包拖到右侧启用。

【技术说明】
- 原始 ogg 为双声道，Minecraft 只支持单声道 Vorbis，
  已下混为单声道并归一化峰值到 -1.5 dBFS（防止爆音）。
- 通过 assets/minecraft/sounds.json 中
  "entity.player.hurt": { "replace": true, ... }
  精准替换，不会覆盖/破坏原版其他音效，也不会影响模组音效。

【兼容版本】1.21.11-1.21.10都适用