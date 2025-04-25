# etrobo all-in-one installer/builder/launcher environment
[ETロボコン](https://etrobo.jp/)のEV3/シミュレータ双方に対応する開発環境です。

注：ここでは、startetroboによってインストールされるファイル群を「etroboパッケージ」、startetroboによって起動する開発環境を「etrobo環境」と呼びます。

## etroboパッケージ
- インストール前の動作環境構築手順
  - [Windows 10/11](https://github.com/ETrobocon/etrobo/wiki/sim_win)
    - [WSL拡張機能（旧名：Remote - WSL）](https://github.com/ETrobocon/etrobo/wiki/sim_win_wsl_vscode)
    - [Proxy環境下でのセットアップ](https://github.com/ETrobocon/etrobo/wiki/sim_win_setup_in_proxy)（WSL1の場合のみ）
- [macOS](https://github.com/ETrobocon/etrobo/wiki/sim_mac)
  - [Proxy環境下でのセットアップ](https://github.com/ETrobocon/etrobo/wiki/sim_mac_setup_in_proxy)
- Linux
  - [Proxy環境下でのセットアップ](https://github.com/ETrobocon/etrobo/wiki/sim_linux_setup_in_proxy)
- ChromeOS/ChromiumOS

## インストール手順
- [Windows 10/11](https://github.com/ETrobocon/etrobo/wiki/etrobo_pkg_install_win)
- [macOS](https://github.com/ETrobocon/etrobo/wiki/etrobo_pkg_install_mac)
- [Linux](https://github.com/ETrobocon/etrobo/wiki/etrobo_pkg_install_linux)

## バージョンアップ・再インストール・アンインストール
- [バージョンアップ手順等](https://github.com/ETrobocon/etrobo/wiki/etrobo_pkg_update_etc)

## よくある質問
- [Q&A](https://github.com/ETrobocon/etrobo/wiki/q_and_a)
- [インストール時のトラブルシューティング](https://github.com/ETrobocon/etrobo/wiki/install_error)

## シミュレータと実機との差異による実装上の注意
- [ETロボコンシミュレータにおけるEV3RTのAPI対応](https://github.com/ETrobocon/etrobo/wiki/api_ev3rt_on_athrill)
- [ETロボコンシミュレータにおける実機とシミュレータの切り分け方](https://github.com/ETrobocon/etrobo/wiki/sim_ev3_src_change)
- [ETロボコンシミュレータにおける実装時の制限事項](https://github.com/ETrobocon/etrobo/wiki/sim_ev3_restrictions)

## コマンドリファレンス
- [etrobo環境固有のコマンド、スクリプトについて](https://github.com/ETrobocon/etrobo/wiki/sim_command_reference)

## シミュレータ用拡張API
- [競技終了通知、アドバンストクラス向けのコース情報取得方法について](https://github.com/ETrobocon/etrobo/wiki/sim_extended_api)

## 参考：実装例、練習方法など
- 左右コースの切り替え方
  - [ETロボコンシミュレータにおける左右コースの切り替え方について](https://github.com/ETrobocon/etrobo/wiki/sim_ev3_lr_course_change)
- etrobo環境の使い方
  - [難所練習方法について](https://github.com/ETrobocon/etrobo/wiki/sim_tips_practice)
  - [実機向けビルドと転送方法について](https://github.com/ETrobocon/etrobo/wiki/how_to_use_with_mindstorms_ev3)
- GitHubとの連携
  - [etrobo環境のworkspaceを、GitHubのプライベートリポジトリでソース管理するには](https://github.com/ETrobocon/etrobo/wiki/how_to_use_with_github)
  - [GitHub Desktop(Windows)でetrobo環境のworkspaceを管理する](https://github.com/ETrobocon/etrobo/wiki/how_to_use_with_github_desktop)

Copyright (C) 2020-2024 ETロボコン実行委員会, Released under the MIT License.