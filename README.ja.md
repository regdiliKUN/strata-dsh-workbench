[简体中文](README.md) | [English](README.en.md) | **日本語**

# strata-dsh-workbench

**Strata 推論エンジン**と **DeepSeek Harness (dsh) エージェント**を、Windows 上ですぐ使える 1 つのローカル AI 環境として組み合わせます。

Strata は 125B の MoE モデル（128K コンテキスト、**実測 144–154 tok/s**）を動かし、dsh がそれに手足を与えます——
ファイルの読み書き、シェル、サブエージェント、ワークフロー。組み合わせれば、PC の外に出ることがなく、実際にファイルを扱える AI が手に入ります。

> **このリポジトリは**統合レイヤーです：設定テンプレート、ランチャー、依存ゼロの WebUI、
> そして実機でのメモ。Strata や dsh のコピー**ではありません**——どちらも各自でインストールする別のオープンソースプロジェクトです。モデルの重みも含まれていません。

**完全な中国語のドキュメントは [README.md](README.md)**（すべての実測データを含みます）。

---

## アーキテクチャ

```
あなた
 ├─ http://127.0.0.1:3080 ─► DeepSeek Harness    （エージェント：ファイル、シェル、サブエージェント、MCP）
 ├─ http://127.0.0.1:18090 ─► Strata WebUI        （チャット、フォルダのアップロード、プロンプト強化）
 └─ http://127.0.0.1:18080 ─► Strata エンジン      （Qwen3.8-Flash-Next 125B MoE）
```

どちらのフロントエンドも同じ OpenAI 互換のエンドポイントを呼びます。dsh は Strata を動かせますが、逆はできません。

---

## 機能

| | |
|---|---|
| **ワンクリック起動** | 1 つの .bat がエンジンを起動し、`/health` を確認してから dsh を立ち上げる |
| **パスの自動検出** | `setup.bat` が Strata / dsh / Node / Python を探し、`config/paths.bat` を書き出す |
| **ライブストリーミングのチャット** | SSE でトークンごとに表示、折りたためる推論、停止ボタン、最初のトークンまでの時間と tok/s の統計 |
| **フォルダのアップロード** | ディレクトリ全体を選択またはドラッグ。再帰的に走査し、テキストを自動判定し、コンテキスト量を見積もる |
| **プロンプト強化** | ローカルモデルで下書きを書き直す。控えめ / 大胆、1〜3 案、横並びの差分、取り消し |
| **続きを書く** | 途切れた回答を、作り直しではなく切れた位置からそのまま再開 |
| **プロンプトテンプレート** | 内蔵テンプレート 16 種。下書きの前に挿入 |
| **VRAM ドクター** | `tools/fix-vram-reserve.py` がデスクトップの使用量を測り、`--vram-reserve-mib` を修正 |
| **セルフチェック** | `tools/verify.bat` がパス、エンジン、モデル、dsh との統合、WebUI を確認 |

---

## 必要環境

実測環境：RTX 4090 24GB · i9-13900K · 64GB DDR5 · Windows 10 19045 · ドライバ 617.42

| | |
|---|---|
| VRAM | **16GB 以上**、24GB 推奨 |
| メモリ | 32GB 以上、64GB 推奨（エキスパートはメモリに常駐し、PCIe 経由で GPU へストリーミング） |
| ディスク | **120GB 以上の空き、SSD 必須**（重み ≈ 68GB。HDD ではプリフィルが使い物にならない） |
| OS | Windows 10 1809 以降 / 11（スクリプトは Windows 向け） |
| Python | 3.10 以上 |
| Node.js | 18 以上 |

---

## クイックスタート

```bat
:: 1. 上流のプロジェクト
git clone https://github.com/Niko1221/Strata F:\Strata
mkdir C:\Users\%USERNAME%\dsh-runtime && cd C:\Users\%USERNAME%\dsh-runtime
npm install @deepseek-ai/dsh

:: 2. このリポジトリ
git clone https://github.com/regdiliKUN/strata-dsh-workbench
cd strata-dsh-workbench

:: 3. 設定（パスを自動検出し、config\paths.bat を書き出す。ショートカットは任意）
setup.bat

:: 4. すべてを確認
tools\verify.bat

:: 5. エンジン + 重みのインストール（約 68GB。済んでいれば省略）
tools\install-strata.bat

:: 6. 実行
launchers\Strata-dsh-Workbench.bat
```

その後 dsh で：**設定 → モデル** →
`Strata Local (Qwen3.8-Flash-Next 125B MoE)` を選びます。

> `qwen3.8:27b` は**選ばないでください**——それは Ollama のモデルで、ランチャーが起動するのは Strata だけです。
> Ollama（23.2GB）+ Strata（15GB）= 38GB で、24GB の VRAM には収まりません。
> これを間違えたときの症状は `socket stream idle timeout after 300000ms` です。

---

## ⚠️ 唯一の厳しい制約：VRAM

**これが、環境全体を使い物にならなくしうる唯一の問題です。**

Strata の `--vram-reserve-mib` は既定で **700 MiB** で、GPU が専用であることを前提にしています。
Windows ではデスクトップだけ（ブラウザ、チャットアプリ、Steam、キャプチャツール）で約 2GB を使います。

キャッシュが GPU を埋め尽くしても、WDDM は**失敗しません**——黙って VRAM をシステムメモリへページアウトします。
上流の `docs/DETAILS.md` より：

> …so the start looks normal, the banner still reports the slot count, and **only the speed collapses**.

するとリクエストはいつまでも終わらず、次にデスクトップが VRAM を必要としたときにドライバが GPU メモリをメモリへ移し、
OS がプロセスを終了させます。

**この PC での実際の証拠：**

```
strata serve: 342 MiB of VRAM free with everything loaded     <- 少なすぎる
strata serve: WARNING: only 0 MiB of VRAM free at the start of this request
03:19  RADAR_PRE_LEAK_64  on strata.exe                       <- Windows がリークを検知
04:53  python.exe APPCRASH  0xc0000005                        <- プロセスが落ちる
strata generate: memory guard: available 37.0 GiB             <- システムメモリは一度も不足していない
```

**修正：**

```bat
python tools\fix-vram-reserve.py            :: 診断のみ
python tools\fix-vram-reserve.py --apply    :: 書き込み（自動バックアップ）
```

| | 修正前 | 修正後 |
|---|---|---|
| すべて読み込んだ状態の空き VRAM | **342 MiB** | **2752 MiB** |
| リクエストごとの VRAM 警告 | 4 回（0 MiB まで低下） | **0** |
| 生成速度 | 使い物にならない | 53 → 114 tok/s |

詳しい説明：[`docs/05-troubleshooting.md`](docs/05-troubleshooting.md)（中国語）。

---

## 構成

```
setup.bat                      最初の一歩：パスを検出し、設定を書き、ショートカットを作る
config/                        paths.example.bat + resolve.bat（共通の検出処理）
launchers/                     Workbench / WebUI / Start / Stop / Folder-Agent
webui/                         server.py + index.html（標準ライブラリのみ、pip の依存なし）
tools/                         インストーラー、進捗モニター、検証、VRAM ドクター、実行ラッパー
integrations/dsh/              apply.py（バックアップ + ロールバック付きのテキストパッチャー）+ スニペット
docs/                          01 ハードウェア · 02 インストール · 03 webui · 04 dsh · 05 トラブルシューティング（中国語）
```

---

## サードパーティ

サードパーティのソースは同梱していません。各自でインストールしてください：

| プロジェクト | 役割 | ライセンス |
|---|---|---|
| [Niko1221/Strata](https://github.com/Niko1221/Strata) | C++ の推論エンジン | MIT |
| [@deepseek-ai/dsh](https://www.npmjs.com/package/@deepseek-ai/dsh) | エージェントプラットフォーム | MIT |
| Qwen3.8-Flash-Next | モデルの重み | 上流を参照 |

[NOTICE.md](NOTICE.md) を参照してください。

## ライセンス

本リポジトリのオリジナル部分は **AGPL-3.0** です——[LICENSE](LICENSE) を参照してください。
