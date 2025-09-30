# Keymapの引き継ぎ方法

>[!IMPORTANT]
ファームウェアをインストールすると、KeymapがResetされるため、Keymapを引き継ぐにはインストール前に準備が必要です。

## A. Remapで設定したkeymapをVialでも引き継ぎたい場合

1. Remapでkeymapを保存してください。Google または Githubアカウントでのloginが必要です。  
    keymapを保存するには、画面右の[キーマップの保存・復元]メニューをクリックして、
    <p align="center">
      <img src="https://github.com/karbou12/gravity45_vial/wiki/images/reuseA_remap_save_menu.png" />
    </p>
    [現在のキーマップを保存]をクリックして、
    <p align="center">
      <img src="https://github.com/karbou12/gravity45_vial/wiki/images/reuseA_remap_save_keymap.png" />
    </p>
    任意の名前を入力して[保存]をクリックしてください。
    <p align="center">
      <img src="https://github.com/karbou12/gravity45_vial/wiki/images/reuseA_remap_save_button.png" />
    </p>
2. Vialファームウェアをインストールしてください。
3. Remapを開いてください。[Remap for QMK 0.18] を使うようメッセージが出るので、画面下の同リンクをクリックして、[START REMAP FOR YOUR KEYBOARD] をクリックしてください。
   <p align="center"><img src="https://github.com/karbou12/gravity45_vial/wiki/images/reuseA_remap_old_ver.png" /></p>
   <p align="center"><img src="https://github.com/karbou12/gravity45_vial/wiki/images/reuseA_remap_start.png" /></p>
4. 画面右の[Save/Restore a keymap]メニューから、1で保存したkeymapをクリックしてkeymapを読み込んで、[flash]をクリックしてください。
    <p align="center">
      <img src="https://github.com/karbou12/gravity45_vial/wiki/images/reuseA_remap_load_menu.png" />
      <img src="https://github.com/karbou12/gravity45_vial/wiki/images/reuseA_remap_load_keymap.png" />
      <img src="https://github.com/karbou12/gravity45_vial/wiki/images/reuseA_remap_load_flash.png" />
    </p>   

## B. Vialファームウェアを再インストール または 更新版をインストールした後でもkeymapを引き継ぎたい場合

1. Vial画面上で[File]→[Save current layout]メニューをクリックしてファイル保存してください。
   <p align="center"><img src="https://github.com/karbou12/gravity45_vial/wiki/images/reuseB_vial_save.png" /></p>
2. Vialファームウェアをinstallしてください。
3. Vial画面上で[File]→[Load saved layout]メニューをクリックして、1で保存したファイルを選択してください。
   <p align="center"><img src="https://github.com/karbou12/gravity45_vial/wiki/images/reuseB_vial_load.png" /></p>