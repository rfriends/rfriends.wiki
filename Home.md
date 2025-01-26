## rfriends3の機種別インストール方法（リポジトリ一覧）  
   
rfriends3の詳細な使い方は、以下のマニュアルを参照してください。  
https://github.com/rfriends/rfriends3/wiki  
  
初版：2023/07/12  
改版：2025/01/22  
  
OS(詳細)部分をクリックすればインストール方法にジャンプできます。  　
> [!NOTE]
> Lighttpdが非サポートの場合はビルトインサーバになります。  
> sambaが△の場合はポートフォワーディングが必要になります。
  
|#  |OS        |推奨|OS(詳細)| Lighttpd|samba|ポート転送|
|:--:|:------  |:---:| :-------------------------------------- |:--:|:--:|:--:| 
| 1| Windows   |△<br>△|[Windows][rfriends_windows]<br>[WSL+Ubuntu][rfriends_wsl]|-<br>〇|〇<br>△|-<br>△| 
| 2| macOS     |△|[macOS][rfriends_macos]|△|△|-|
| 3| Linux     |〇<br>〇<br>〇|[Ubuntu/debian][rfriends3_core]<br>[Stream 9/Rocky][rfriends3_core]<br>[arch][rfriends3_core]|〇<br>〇<br>〇|〇<br>〇<br>〇|-<br>-<br>-|  
| 4| RaspiOS   |〇<br>△<br>△|[RaspberryPi][rfriends_raspberrypi]<br>[Volumio][rfriends_volumio]<br>[MoOde Player][rfriends_moode]|〇<br>〇<br>〇|〇<br>〇<br>〇|-<br>-<br>-| 
| 5| ChromeOS  |〇|[Linux開発環境][rfriends_chromeos]|〇|△|〇|
| 6| androidOS |〇<br>△|[Termux][rfriends_termux]<br>[UserLAnd][rfriends_userland]|〇<br>〇|△<br>△|△<br>△|  
| 7| iOS       ||なし|||| 
| 8| コンテナ   |〇<br>〇|[LXD][rfriends_lxd]<br>[Docker][rfriends_docker]|〇<br>〇|△<br>△|△<br>〇|  
  
  
## rfriends3スクリーンショット  
  
![20240224025829](https://github.com/user-attachments/assets/82b0bdd1-a834-488d-a00f-3daa18e6690f)
  
[rfriends_windows]:https://github.com/rfriends/rfriends_windows
[rfriends_wsl]:https://github.com/rfriends/rfriends_wsl
[rfriends_macos]:https://github.com/rfriends/rfriends_macos
[rfriends3_core]:https://github.com/rfriends/rfriends3_core
[rfriends_ubuntu]:https://github.com/rfriends/rfriends_ubuntu
[rfriends_stream9]:https://github.com/rfriends/rfriends_stream9
[rfriends_arch]:https://github.com/rfriends/rfriends_arch
[rfriends_raspberrypi]:https://github.com/rfriends/rfriends_raspberrypi
[rfriends_volumio]:https://github.com/rfriends/rfriends_volumio
[rfriends_moode]:https://github.com/rfriends/rfriends_moode
[rfriends_chromeos]:https://github.com/rfriends/rfriends_chromeos
[rfriends_termux]:https://github.com/rfriends/rfriends_termux
[rfriends_userland]:https://github.com/rfriends/rfriends_userland
[rfriends_lxd]:https://github.com/rfriends/rfriends_lxd
[rfriends_docker]:https://github.com/rfriends/rfriends_docker