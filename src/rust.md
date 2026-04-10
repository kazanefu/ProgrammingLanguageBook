# Rust

## 特徴

- 低レベルのプログラミングが可能
- 高度な抽象化が可能
- 抽象化のコストが低い
- スピードと安全性を両立
- 所有権システムによるメモリ安全性
- GCなしでメモリ安全性を実現
- Cargoやrustupによるパッケージ管理やバージョン管理が容易
- エラーメッセージが親切(どこが間違っているか、どうすれば直せるか教えてくれる)
- ドキュメントが充実している
- マルチパラダイム
- テストが書きやすい


## 導入方法

**Linux/macOS**

```bash
$ curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```
Cコンパイラが必要です。インストールしておいてください。
例えばUbuntuなら
```bash
$ sudo apt install build-essential
```
macOSなら
```bash
$ xcode-select --install
```

**Windows**

https://www.rust-lang.org/tools/install に行き、手順にしたがってインストール。Visual Studioが必要(エディタとしてではなく、C++のビルドツールとして)なので、どの
ワークロード(workloads)をインストールするか聞かれたら
- 「C++によるデスクトップ開発」(“Desktop Development with C++”)
- Windows 10または11のSDK
- 英語の言語パック (English language pack) コンポーネント (お好みで他の任意の言語パックも)

をインストールしてください。

**インストールされたものの確認**

rustc: Rustのコンパイラ(Rustのコードを機械語に翻訳するプログラム)
```bash
$ rustc --version
rustc x.y.z (commit-hash)
```
rustup: Rustのバージョン管理ツール(Rustのバージョンを管理するプログラム)
```bash
$ rustup --version
rustup x.y.z (commit-hash)
```
cargo: Rustのパッケージマネージャー(Rustのコードをビルドしたり、ライブラリを管理したりするプログラム)
```bash
$ cargo --version
cargo x.y.z (commit-hash)
```

## Hello World

```bash
$ cargo new hello_world # hello_worldという名前のプロジェクトディレクトリが作成される
```

```
hello_world/
├── Cargo.toml
└── src
    └── main.rs
```
`main.rs`の中身は以下のようになっているはずです。
```rust
fn main() {
    println!("Hello, world!");
}
```
これをビルドするには
```bash
# デバッグビルド
$ cargo build 
# リリースビルド
$ cargo build --release
```
実行するには
```bash
# デバッグビルド
$ ./target/debug/hello_world
# リリースビルド
$ ./target/release/hello_world
```
ビルドと実行を同時に行うには
```bash
$ cargo run
```
Cargo.tomlはCargoの設定フォーマットです。依存ライブラリの管理や、ビルド設定などを記述します。

## 基本的な文法

```rust

```

