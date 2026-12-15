# wxbc_challenge

気象ビジネス推進コンソーシアム（WXBC）が開催する「気象庁GPVデータ分析チャレンジ」シリーズの学習・作業用リポジトリ。
テーマごとに `challenge_YYYYMMDD/` フォルダを追加していく（名前は案内ページ <https://www.wxbc.jp/challenge_YYYYMMDD/> に合わせる）。

詳しくは [wxbc-challenge.md](wxbc-challenge.md)（Mac環境構築の手順・共通メモ）を参照。

## テーマ一覧

| フォルダ | 開催日 | テーマ | 状態 |
|---|---|---|---|
| [challenge_20261222](challenge_20261222/README.md) | 2026-12-22 | 気象庁GPVデータ分析チャレンジ！面的気象統計データ利用編 | 環境構築完了・当日待ち |

## 共通の方針

- 気象データは気象庁のデータを基本とする。個人データ・非公開データは使わない。
- 主催者配布の資料（PDF・zip・jmadata など）は再配布を避けるため、このリポジトリにはコミットしない（`.gitignore` で除外）。
- 共通の道具（wgrib2 など）は `~/WXBC/` に置き、テーマごとの資料と分ける。

## ディレクトリ構成

```
wxbc_challenge/
├── README.md              # このファイル（テーマ一覧）
├── wxbc-challenge.md      # 共通の環境構築手順（pc_docsマニュアルのコピー）
└── challenge_YYYYMMDD/    # テーマごとのフォルダ
```

## 更新履歴

- 2026-12-15 プロジェクト作成。テーマ別構成に整理し challenge_20261222 を追加
