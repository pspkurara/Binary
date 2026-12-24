![](https://cdn.discordapp.com/attachments/696160463192326154/697376548894015528/binary_logo.png)


# Binary
Binary is a tool for editing Black Box Need for Speed games binary files, powered by [Nikki](https://github.com/SpeedReflect/Nikki "Nikki") and [Endscript](https://github.com/SpeedReflect/Endscript "Endscript").


## このフォークについて
- Most Wantedの部品表に255を超える車種を入れられるようにしています
  - 255車種以下のときは今までと全く同じファイルになります
  - 超えたときは先頭の240車種はそのままで、残りは`MORE_CAR_TYPES`という1つの車種にまとめて保存するので、元のBinaryでも開いて保存できます
  - まとめた車種の部品をゲームで読むにはNFSMW Stable Extensionが必要です。ゲームフォルダにない場合は保存したあとに警告が出ます
- 値がファイルの形式に収まらないときはエラーで保存を止めます（今までは黙って切り捨てられて部品表が壊れていました）
- 大きな部品表を保存したときに、たまに別の部品の属性が入ってしまう問題を修正
- .NET Core 3.1以降で動きます

## Features
- UI to edit collection data of databases built using Nikki & Endscript libraries.
- Ability to use various commands, create and restore backups, import and export collections.
- Endscript support: special .end files that are imported to edit databases.
- Easy to use; simple API
- Built-in tools, such as:
  - NFS-Hasher
  - NFS-Raider
  - Swatch Picker
  - Texture Editor
  - String Editor
  - CarPart Editor
  - Career Editor
  - FEng Editor (WIP)
- User configuration settings that can be changed and applied any time

## Motivation
- Lack of tools with UI to edit Need for Speed binary (.BIN, .BUN, .LZC) files
- Desire to build a universal tool for the reason stated above
- Desire to build a tool similar to process BIN data, similar to those that process VLT data

﻿![](https://cdn.discordapp.com/attachments/696160463192326154/796941629847633930/image1.PNG)
﻿![](https://cdn.discordapp.com/attachments/696160463192326154/796941634125430834/image2.PNG)
﻿![](https://cdn.discordapp.com/attachments/696160463192326154/796941639150469140/image3.PNG)
