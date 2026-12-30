---
title: "2026年個人開発環境"
emoji: "🔧"
type: "tech" # tech: 技術記事 / idea: アイデア
published: false
---

# AIエージェントを前提とした開発基盤の再構築

本記事では、2026年末時点の個人開発環境をまとめている。今年は実家にあった古いPCを発掘して自宅サーバーを構築したのを契機に、かねてよりやりたかった「AIエージェントの実行環境隔離」が主題になった。

- AIエージェントは、原則として制約を設けず自由に探索・操作・変更させる
- 「AIエージェントを安全に動かす仕組み」ではなく、「AIエージェントがいくら暴れても平気な仕組み」を志向
- 認証情報を極力隔離・限定し、AIエージェントが覗き込もうとしても覗き込めないようにする
- E2Eの量産可能な体制、把握しておくべき詳細の局所化
- SkillはじめとしたAIエージェント向け知識の構造化

## 全体構成

```
flowchart TD
    Windows["Windows PC<br/>操作端末"]
    Mobile["Smartphone"]
    Cloudflare["Cloudflare<br/>監視・通信システム"]

    subgraph Homelab["Homelab / NixOS"]
        Herdr["herdr"]

        subgraph Sandbox["Docker Sandbox"]
            Claude["Claude Code"]
            Codex["Codex"]
            Kura["git-kura"]
            Enozunu["enozunu"]
            Tools["開発・認証ツール"]
            Reportage["reportage"]
            Rellog["rellog"]
        end

        Herdr --> Sandbox
        Claude --> Kura
        Codex --> Kura
        Enozunu -.-> Claude
        Enozunu -.-> Codex
    end

    Secrets["BWS / GNOME Keyring"]
    GitHub["GitHub"]

    Windows --> Herdr
    Mobile <--> Cloudflare
    Cloudflare <--> Herdr
    Secrets -.-> Sandbox
    Sandbox <--> GitHub
```

| 項目                  | 技術・ツール                                    |
| ------------------- | ----------------------------------------- |
| 操作端末                | Windows                                   |
| 実行基盤                | NixOS                                     |
| 環境構成管理              | Nix Flakes / Home Manager                 |
| エージェント実行環境          | Docker Sandbox                            |
| AIエージェント            | Claude Code / Codex                       |
| セッション管理             | herdr                                     |
| シークレット管理            | Bitwarden Secrets Manager / GNOME Keyring |
| 並列開発管理              | git-kura                                  |
| エージェント設定管理          | enozunu                                   |
| Skills・Instructions | catalog-agent-tools / pstack              |
| E2E検証               | reportage                                 |
| 変更記録・リリースノート        | rellog                                    |
| ソースコード・タスク管理        | GitHub                                    |
| CI/CD               | GitHub Actions                            |
| Webアプリケーション基盤       | Cloudflare                                |
| 遠隔監視・操作             | 自作の監視・通信システム                              |

## 自宅サーバー導入

実家にあった古いPCを引っ張り出して、NixOSをインストールし、AIエージェントの実行基盤として利用することにした。

NixOSを採用したのは、その頃ちょうど話題として見かけて「環境設定をコードで管理できる」という点に魅力を感じたから。
元が古いPCなのでいつ壊れてもおかしくないという前提のもと、「壊れたら、パーツ買い替えて設定cloneし直せばいいし」と開き直れるのが魅力。

マシンの構成は、おおむね以下のとおり。

| 項目  | 構成                    |
| --- | --------------------- |
| CPU | Intel Core i7-3770K   |
| メモリ | DDR3 16GB             |
| GPU | NVIDIA GeForce GT 610 |
| OS  | NixOS 26.11           |

ぶっちゃけ自作PCの知識はあんまりないのだけれど、見る人が見たらひっくり返りそう。少なくとも、今どきDDR3はアホだと自分ですら思う。それでもまあまあ動いてくれる。

### NixOSによる環境の構成管理

[https://nixos.org/](https://nixos.org/)

Nix FlakesとHome Managerを利用し、OSやユーザー環境の構成をコードとして管理している。パッケージの追加、システムサービスの変更、Sandboxの設定、認証情報の取り扱いなどを構成定義として管理できる上、その構成定義自体をAIに実装・整備させることができる。

詳しくは後述するが、NixOSの環境整備自体も、NixOSの上に立ち上げたSandbox内部でエージェントに行わせている。

## 実行環境の移行

自宅サーバー構築に伴い、普段使用しているノートPCからは、AIエージェント、GitHub CLI、Cloudflare CLIといった認証を伴う操作ツールを一掃した。ついでにNodeなどのランタイムも削除して、

Windows上でエージェントを起動して開発するのではなく、WindowsからHomelabにアクセスして開発する。

```
flowchart LR
    subgraph Before["以前"]
        W1["Windows"]
        A1["AI Agent"]
        T1["開発・認証ツール"]
        W1 --> A1
        A1 --> T1
    end

    subgraph After["現在"]
        W2["Windows"]
        N["NixOS"]
        S["Docker Sandbox"]
        W2 --> N
        N --> S
    end
```

操作端末と実行基盤を分離することで、普段使用するPCにエージェントの実行環境や各種CLIの認証設定を維持する必要がなくなった。

また、操作端末の電源を切っても、Homelab上で進行している作業は継続できる。

Windowsは開発基盤そのものではなく、開発基盤を操作するための端末という位置づけになった。

## Docker Sandboxによるエージェント実行環境の隔離

[https://docs.docker.com/ai/sandboxes/](https://docs.docker.com/ai/sandboxes/)

Homelabを構築したとはいえ、NixOS上で直接AIエージェントを実行しているわけではない。

Claude CodeやCodexなどのエージェントは、Docker Sandbox内部で実行している。

GitHubやCloudflareなどの外部サービスに対する認証を必要とする開発ツールも、原則としてSandbox内部にのみ用意する。

```
flowchart TD
    Host["NixOS Host"]

    subgraph Sandbox["Docker Sandbox"]
        Agent["AI Agent"]
        DevTools["Development Tools"]
        AuthTools["Authentication Tools"]
        Workspace["Workspace"]

        Agent --> DevTools
        Agent --> AuthTools
        Agent --> Workspace
    end

    Host --> Sandbox
```

AIエージェントは、通常のCLIツールと異なり、与えられた権限の範囲内で自律的にコマンドを実行する。

そのため、ホスト環境に存在するファイルや認証情報にどの程度アクセスできるのか、外部サービスに対して何ができるのかは、エージェントの運用を考える上で重要になる。

Sandboxによる隔離は、エージェントに対する指示だけに依存せず、実行環境そのものによってアクセス可能な範囲を制限するための仕組みである。

ただし、Sandboxを使用しているからといって、あらゆる操作が安全になるわけではない。

Sandbox内部に与えた権限、共有しているファイル、外部サービスへのアクセス権限については、別途管理する必要がある。

## Bitwarden Secrets ManagerとGNOME Keyringによる認証情報の管理

[https://bitwarden.com/products/secrets-manager/](https://bitwarden.com/products/secrets-manager/)

SSH秘密鍵や各種シークレットの管理には、Bitwarden Secrets Manager（BWS）とGNOME Keyringを利用している。

WindowsやNixOSの通常のファイルシステムにSSH秘密鍵や各種シークレットを平文ファイルとして配置せず、必要な認証情報を管理された経路で利用する構成にしている。

ここで重要なのは、以下を別々の問題として扱うことである。

- 認証情報をどこに保存するか
- 認証情報をどのように取得するか
- 取得した認証情報をどのプロセスから利用できるようにするか
- 外部サービスに対してどのような権限を付与するか

シークレットの保管場所を変更するだけでは、エージェントに与える権限の問題は解決しない。

また、秘密鍵を通常のファイルとして配置しないことと、実行時にも認証情報が一切存在しないことは異なる。

シークレット管理とSandboxによる隔離を組み合わせながら、必要な認証情報を必要な実行環境で利用する構成としている。

## git-kuraによる複数エージェントの並列開発

[https://github.com/tooppoo/git-kura](https://github.com/tooppoo/git-kura)

同一のSandbox内で、複数のAIエージェントを並列実行している。

その際に問題となるのが、複数のエージェントが同一リポジトリに対して同時に変更を加える場合の作業管理である。

Git Worktreeを利用すれば、作業ディレクトリを分離すること自体は比較的容易にできる。

しかし、Worktreeによって作業ディレクトリを分離したとしても、複数の作業が同一ファイルを変更しようとしていることまでは検出できない。実際の競合が判明するのは、変更をマージする段階になってからであることも多い。

そこで開発したのがgit-kuraである。

### Keyed WorktreeとPath Seal

git-kuraは、主に以下の二つの仕組みを提供する。

- Keyed Worktree：作業を識別するキーとブランチ・Worktreeの対応関係を管理する。
- Path Seal：作業ごとに変更対象となるパスを宣言し、他の作業との重複を検出する。

```
flowchart TD
    subgraph Sandbox["Docker Sandbox"]
        A["Agent A"]
        B["Agent B"]
        C["Agent C"]

        WA["Worktree A"]
        WB["Worktree B"]
        WC["Worktree C"]

        A --> WA
        B --> WB
        C --> WC

        WA --> K["git-kura"]
        WB --> K
        WC --> K

        K --> R["Git Repository"]
    end
```

エージェントごとに作業領域を分けつつ、変更対象パスの重複を早い段階で検出する。

これにより、複数のタスクを並列実行できるかどうかを、すべて人間が事前に判断する必要がなくなる。

もちろん、ファイル単位の競合が存在しないことは、変更間に意味的な競合が存在しないことを保証しない。別々のファイルへの変更であっても、設計や仕様の観点では競合する場合がある。

git-kuraは、それらすべてを解決するものではなく、並列開発における作業領域の管理と、検出可能な競合の早期検出を担う。

なお、同一Sandbox内のエージェント間にセキュリティ上の隔離境界を設けるツールでもない。

## enozunuによるAIエージェント設定の一元管理

[https://github.com/tooppoo/enozunu](https://github.com/tooppoo/enozunu)

複数のAIエージェントやリポジトリを利用していると、SkillsやInstructionsの管理も問題になってくる。

同じ開発方針やSkillを複数のリポジトリで使用したい場合、単純にファイルをコピーして運用すると、更新時に設定の不整合が生じやすい。

また、Claude CodeとCodexでは設定ファイルやSkillの配置方法が異なる。

そこで、自作ツールであるenozunuを拡張し、AIエージェントの設定を宣言的に管理できるようにした。

enozunuでは、設定の取得元と利用する設定をKDL形式のファイルに記述し、それを各AIエージェントが利用するネイティブな設定ファイルへ展開する。

```
flowchart TD
    Catalog["catalog-agent-tools"]
    External["External Skills"]
    Local["Project-specific configuration"]

    Catalog --> Manifest["enozunu.kdl"]
    External --> Manifest
    Local --> Manifest

    Manifest --> E["enozunu"]
    Lock["enozunu.lock.json"] <--> E

    E --> Claude["Claude Code"]
    E --> Codex["Codex"]
```

Gitリポジトリから取得する設定については、Lockfileによって参照するコミットを固定できる。

設定の取得元、使用する設定、実際に生成された設定を区別し、エージェント設定そのものを再現可能な開発環境の一部として扱う。

NixOSがマシン環境の宣言的な管理を担うのに対し、enozunuはAIエージェントの設定環境の宣言的な管理を担う、という関係になる。

### catalog-agent-tools

[https://github.com/tooppoo/catalog-agent-tools](https://github.com/tooppoo/catalog-agent-tools)

共通して利用するSkillsやInstructionsについては、catalog-agent-toolsというリポジトリにまとめている。

主な対象は以下のようなもの。

- 要求や設計上の判断の検討
- CLIの設計
- Property-based Testing
- E2Eテストの設計・実行
- 形式手法を利用したモデル探索
- ドキュメント管理
- 過去の設計判断や変更理由の調査
- CLIやSkillに対するフィードバック

各プロジェクトでは、必要なSkillをenozunuの設定ファイルで選択する。

### pstackの部分導入

[https://github.com/cursor/plugins/tree/main/pstack](https://github.com/cursor/plugins/tree/main/pstack)

2026年末には、pstackの開発ワークフローや設計原則についても部分的に導入した。

すべての仕組みをそのまま採用するのではなく、自分の開発環境や方法論と整合するものを選択している。

特に、次のような原則を重視している。

- 必要十分な最小の設計・実装を選択する
- 同じ指示を繰り返すよりも、構造によって制約を実現する
- 実装の内部構造ではなく、振る舞いを検証する
- 大きな変更を検証可能な単位に分割する
- 実際に動作することを確認してから完了を報告する

一方で、SkillsやInstructionsは追加すればするほど有用になるとは限らない。

不要な指示や重複する指示は、エージェントのコンテキストを消費するだけでなく、判断の一貫性を損なう可能性もある。

そのため、Skill自体の有用性や指示の実効性を検証することも、今後の課題としている。

## rellogの刷新 — Agent Firstな変更記録

[https://github.com/tooppoo/rellog](https://github.com/tooppoo/rellog)

2026年には、変更記録やリリースノートの管理を行うrellogも刷新した。

現在のrellogは、AIエージェントを利用する開発環境を前提とした、Agent Firstな変更記録ツールとして設計している。

### Git log is not a release log

Gitのコミットログと、リリースノートとして必要な情報は必ずしも一致しない。

一つの要求や変更が複数のコミット、場合によっては複数のPull Requestにまたがって実現されることもある。

また、Gitの差分から実装上の変更を確認できたとしても、なぜその変更を行ったのか、どのような結果を得たのか、どのような検証を行ったのかまでは十分に復元できない場合がある。

AIエージェントを利用した開発では、エージェントが作業時に参照していた文脈も、セッションの終了に伴って利用しにくくなる。

それならば、変更の意図や結果をリリース時に再構成するのではなく、それらの文脈が存在している作業時点で記録しておけばよい。

```
flowchart TD
    Issue["要求・Issue"]
    Work["実装・検証"]
    Record["Change Record<br/>Intent / Outcome / Evidence"]
    Review["記録・リリース対象の確認"]
    Release["Release Notes / CHANGELOG"]

    Issue --> Work
    Work --> Record
    Record --> Review
    Review --> Release
```

rellogでは、変更の意図、結果、関連するIssueやPull Request、検証の根拠などを構造化された変更記録として管理する。

リリース時には、それらの記録を取得し、リリース対象を確認した上でリリースノートを作成する。

Agent Firstといっても、リリース内容の判断をすべてAIに委ねるわけではない。

エージェントが情報を取得・記録しやすいインターフェースを用意しつつ、リリース内容の妥当性や公開すべき情報については人間が判断できるようにする。

## reportageによる実装言語非依存のE2E検証

[https://github.com/tooppoo/reportage](https://github.com/tooppoo/reportage)

AIエージェントを利用した開発では、実装することだけでなく、実装されたものが実際に要求を満たしているかをどのように検証するかが重要になる。

個人開発ではGo、Rust、Python、JavaScriptなど、複数の実装言語を使用している。

それぞれの言語にはテストフレームワークやカバレッジツールが存在するが、システム境界で観測可能な振る舞いの検証については、実装言語に依存しない共通の仕組みを利用したい。

そこで開発しているのがreportageである。

### Shellを利用したE2Eシナリオ

reportageは、Shellによる操作と、その操作によって観測される結果に対するAssertionを組み合わせてシナリオを記述する。

例えば、以下のようなシナリオを記述できる。

```
case "greeting from a file" {
  write <"message.txt"> "Hello, reportage!\n"
  $ cat message.txt
  assert {
    exit 0
    stdout text equals "Hello, reportage!\n"
    stderr empty
  }
}
```

主な検証対象は以下のとおり。

- 終了コード
- 標準出力
- 標準エラー出力
- ファイル
- ディレクトリ

実装の内部構造ではなく、システム境界から観測可能な振る舞いを検証するため、テスト対象の実装言語を問わない。

```
flowchart TD
    Go["Go"]
    Rust["Rust"]
    Python["Python"]
    JS["JavaScript"]

    Go --> Boundary["Observable System Boundary"]
    Rust --> Boundary
    Python --> Boundary
    JS --> Boundary

    Boundary --> Reportage["reportage"]

    Reportage --> Exit["Exit Code"]
    Reportage --> Output["stdout / stderr"]
    Reportage --> Files["Filesystem"]
    Reportage --> Evidence["Evidence Bundle"]
```

もちろん、言語固有のUnit TestやProperty-based Testingを不要にするものではない。

それらとは異なる、実装言語に依存しないE2E検証層を提供するものである。

### Evidence First

reportageの設計思想として、Evidence Firstを掲げている。

AIエージェントから「実装が完了した」「テストが通った」という報告を受けることと、実際の実行結果を検証できることは異なる。

reportageでは、各テストケースを分離されたワークスペースで実行し、実行結果や標準出力、標準エラー出力、Assertionの結果などを証跡として保存する。

エージェントによる自然言語の報告だけでなく、機械的に取得・検査可能な成果物を参照できるようにする。

ただし、Evidenceが存在すること自体が要求の妥当性や実装の完全な正しさを保証するわけではない。

要求が妥当であること、検証基準が適切であること、その検証基準を実装が満たすことは、それぞれ異なる問題である。

Evidence Firstは、この区別を維持しながら、検証されたことと検証されていないことを明確にするためのアプローチでもある。

## herdrによるエージェントセッション管理

[https://github.com/herdrdev/herdr](https://github.com/herdrdev/herdr)

NixOS上でのAIエージェントの実行セッションの管理にはherdrを利用している。

複数のエージェントを並列実行していると、どのエージェントがどのタスクを実行しているのか、それぞれの作業がどのような状態にあるのかを把握する必要がある。

エージェントごとに実行セッションを管理することで、実装、調査、レビューなど、複数の作業を並行して進めながら、必要なセッションに切り替えて操作できる。

git-kuraがリポジトリに対する作業領域と競合を管理するのに対し、herdrはエージェントの実行セッションを管理する。

## Tunnelを使わないエージェントの遠隔監視・操作

Homelab上でエージェントを実行するようになったことで、今度は操作端末の前にいないときに、エージェントの応答を確認したり指示を送ったりしたくなった。

そこで、herdrによるセッション管理と組み合わせて、独自の監視・通信システムを構築した。

スマートフォンからWeb UIを通じて、NixOS上で動作しているエージェントの応答を確認し、指示を送信できる。

このシステムの特徴は、Cloudflare Tunnelを使用せずに実現していることである。

```
flowchart TD
    Phone["Smartphone / Web UI"]
    Cloud["Cloudflare<br/>監視・通信基盤"]
    Local["Homelab<br/>監視・通信サービス"]
    Herdr["herdr"]
    A["Agent A"]
    B["Agent B"]
    C["Agent C"]

    Phone <-->|"応答確認・指示送信"| Cloud
    Cloud <-->|"セッション情報・指示"| Local
    Local <--> Herdr
    Herdr <--> A
    Herdr <--> B
    Herdr <--> C
```

※ 矢印は情報の論理的な流れを示しており、ネットワーク接続の開始方向を示すものではない。

スマートフォンからHomelabのシェルやデスクトップ環境そのものを操作できるようにするのではなく、エージェントとのやり取りに必要な操作を切り出して提供している。

これにより、Windows PCを開いていなくても、進行中の作業を確認したり、必要な指示を送ったりできるようになった。

エージェントの実行環境を操作端末から分離したことと、その実行環境に対する監視・操作インターフェースを別途用意したことによって、物理的な開発端末への依存を減らしている。

## Cloudflareを中心としたWeb開発環境

Webアプリケーションの開発・運用については、引き続きCloudflareを中心とした構成を採用している。

| 用途              | 技術                         |
| --------------- | -------------------------- |
| アプリケーション実行      | Cloudflare Workers         |
| 静的サイト           | Cloudflare Pages / Workers |
| データベース          | D1                         |
| オブジェクトストレージ     | R2                         |
| Key-Value Store | KV                         |
| 非同期処理           | Queues                     |
| アクセス制御          | Cloudflare Zero Trust      |

アプリケーション側では、用途に応じてHono、Astro、SolidJSなどを利用している。

CloudflareはWebアプリケーションの公開基盤としてだけでなく、前述したHomelab上のエージェントを監視・操作するための通信基盤としても利用している。

## CLIツールの開発・配布

自作ツールについては、人間だけでなくAIエージェントからも利用することを想定し、CLIを中心に設計している。

GUIは人間が状態を俯瞰したり、複雑な情報を理解したりする上で有用だが、エージェントによる定型的な操作については、CLIによって直接実行できる方が扱いやすい場合が多い。

CLIの設計では、以下のような点を重視している。

- 非対話的に実行できること
- 終了コードによって結果を判定できること
- 機械可読な出力形式を提供できること
- 操作結果を検証できること
- 実行環境に対する依存を可能な限り小さくすること

また、自作CLIツールの配布環境として、以下のリポジトリも整備している。

- [installerer](https://github.com/tooppoo/installerer)
- [Homebrew Tap](https://github.com/tooppoo/homebrew-tap-catalog)
- [Scoop Bucket](https://github.com/tooppoo/catalog-scoop-bucket)
- [Nix Package Catalog](https://github.com/tooppoo/catalog-nix-packages)
- [Dev Container Features](https://github.com/tooppoo/catalog-devcontainer-features)

開発したツールを継続的に利用するためには、ツールの実装だけでなく、インストールやアップデート、CIへの導入についても考慮する必要がある。

この部分も、可能な限り共通化を進めている。

## ソフトウェア以外のテキストを扱う環境

ソフトウェア開発環境の整備と並行して、文章や文書を扱うための環境についても整備している。

主に利用・検討している技術は以下のとおり。

| 用途         | 技術              |
| ---------- | --------------- |
| テキスト編集     | Neovim          |
| 文書形式       | Markdown        |
| 変更管理       | Git             |
| 文章の静的検査    | textlint        |
| 文書組版       | Vivliostyle     |
| PDF生成      | Vivliostyle CLI |
| 検査・ビルドの自動化 | GitHub Actions  |

文章についても、変更管理、機械的に検査可能な規則、再現可能なビルド、レビューといった、ソフトウェア開発と共通する仕組みを利用できる。

もちろん、文章の意味や質を機械的な検査だけで判断できるわけではない。

機械的に検証できる部分と、人間による判断が必要な部分を区別することは、ここでも重要になる。

## 開発方法論としての整理

個々の環境やツールは異なる問題に対応するために整備してきたものだが、2026年末時点で振り返ると、いくつかの共通した方向性が見えてくる。

### Isolation — 実行環境と権限の分離

操作端末と実行基盤を分離し、さらにホスト環境とエージェント実行環境を分離する。

エージェントに対する指示だけでなく、環境の構造によって実行可能な操作を制限する。

### Declarative Configuration — 宣言的な構成管理

NixOSによるマシン環境の管理と、enozunuによるエージェント設定の管理。

設定を手作業の積み重ねとして扱うのではなく、再現可能な構成定義として扱う。

### Parallelism — 並列開発を前提とした作業管理

複数のエージェントを実行できることと、複数のエージェントが協調して開発できることは異なる。

実行セッション、作業領域、変更対象の競合、レビューといった、それぞれの問題に対応する必要がある。

### Agent First — エージェントが利用しやすいインターフェース

AIエージェントが利用することを前提とし、CLIや機械可読なデータ構造、決定論的な操作を重視する。

自然言語による指示や報告に過度に依存せず、ツールやデータ構造によってエージェントの作業を支援する。

### Evidence First — 検証可能な根拠の重視

エージェントによる報告と、実際に観測・検証された結果を区別する。

要求、検証基準、実装、実行結果の間の関係を明確にし、何が確認され、何が確認されていないのかを把握できるようにする。

### Human Governance — 人間による判断

AIエージェントに実装や検証を委ねることと、要求や設計上の重要な判断まで委ねることは異なる。

要求の妥当性、ドメインの意味、許容するリスク、検証に求める保証水準などについては、人間が判断する。

AIエージェントによる開発を効率化することは、人間による判断を不要にすることではない。

むしろ、人間が判断すべき問題に集中できるようにするために、それ以外の操作や検証を仕組みとして整備する。

## 2027年に向けて

現時点でも、解決できていない問題は多い。

- 限られたCPU・メモリ・ストレージでの並列実行
- Sandboxのライフサイクル管理
- Homelabの更新時における作業の継続性
- エージェントに付与する権限の管理
- SkillsやInstructionsの実効性の検証
- テストや検証基準そのものの妥当性の検査
- CIの実行資源と費用の分散
- 自作ツールの保守負担

特に、検証に関する仕組みはさらに拡張していきたい。

Alloy、Quint、Leanといった形式手法を利用した検証や、Property-based Testing、Mutation Testingなどを、検証対象の性質に応じて使い分けられるようにする。

また、異なる形式モデルの可視化や関連付けを行う[ rhizome ](https://github.com/tooppoo/rhizome)や、レビューにおける根拠と指摘の管理などについても検討を進めている。

一方で、開発基盤を改善するためのツールを開発し、そのツールを検証するためのツールを開発する、という構造には注意が必要である。

開発環境の整備そのものが目的化し、実際に開発したいもののための時間や労力を圧迫してしまっては本末転倒である。

新しい仕組みを追加するだけでなく、不要になった仕組みを削除すること、既存のツールで代替できるものを見直すことも、継続的に行っていきたい。

## おわりに

2026年は、AIエージェントを既存の開発環境に追加する段階から、AIエージェントを継続的に利用することを前提として開発環境そのものを再構成する段階へと移行した年だった。

古いPCを利用したHomelabの構築、Docker Sandboxによる隔離、認証情報の管理、並列開発、エージェント設定の一元管理、変更記録、E2E検証、遠隔監視・操作。

それぞれ異なる問題に対する取り組みだが、結果として一つの個人開発基盤を構成するようになった。

2027年は、この環境をさらに拡張するだけでなく、それぞれの仕組みが実際にどの程度有効なのかを検証し、必要十分な構成へと整理していきたい。

タイトルと導入を具体化する各ツールの関係を整理する読者向けの前提を補う
