# summer11 - 今風 OpenGL の使い方（第１４回 頂点座標の生成）サンプルプログラム

## 1. 概要

このプログラムは、OpenGL の **GLSL バーテックスシェーダ** を用いて、CPU 側からは 2 次元の媒介変数パラメータ（テクスチャ座標 $s, t$）のみを転送し、シェーダプログラム内で 3 次元空間中の頂点座標（$x, y, z$）および法線ベクトルをプロシージャルに生成して図形（球や円柱）を描画する手順を学ぶための、学生向けのサンプルプログラムです。本プログラムは、以下のブログ記事の解説に沿って学習を進めるための雛形として提供されています。

- [第１４回 頂点座標の生成](https://tokoik.github.io/blog/glsl/2009/09/22/glsl.html)

CPU 側のデータ構造をパラメータグリッドのみに軽量化し、シェーダを差し替えるだけで球や円柱など全く異なる 3 次元幾何形状を生成・描画する手法を学習します。

## 2. ビルド方法

このプログラムは [CMake](https://cmake.org/) を用いてビルド環境を整備します。各OSとも、ソースコードが置かれているディレクトリにターミナル（またはコマンドプロンプト）で移動してから、以下の手順を実行してください。なお、プログラムをビルドするためのバイナリディレクトリは、バージョン管理ファイル（.gitignore）の設定に合わせて **build** という名前にします。

### 2.1 Windows (Visual Studio 2022 の場合)

1. コマンドプロンプトまたは PowerShell を開き、このプロジェクトのディレクトリに移動します。
2. 以下のコマンドを実行してビルドディレクトリを作成し、CMake で構成を行います。

   ```bat
   mkdir build
   cd build
   cmake .. -G "Visual Studio 17 2022"
   ```

3. 生成された build フォルダ内の summer11.sln を Visual Studio で開きます。
4. ソリューションエクスプローラーで **summer11** プロジェクトを右クリックし、「スタートアップ プロジェクトに設定」を選択します。
5. 「ローカル Windows デバッガー」をクリックするか、F5 キーを押してビルドおよび実行します。

### 2.2 macOS (Xcode の場合)

1. ターミナルを開き、このプロジェクトのディレクトリに移動します。
2. 以下のコマンドを実行してビルドディレクトリを作成し、Xcode 用のプロジェクトを生成します。

   ```sh
   mkdir build
   cd build
   cmake .. -G Xcode
   ```

3. 生成された build/summer11.xcodeproj を Xcode で開きます。
4. 左上のスキーム選択（再生ボタンの横）が **summer11** になっていることを確認します。
5. 「Run」ボタン（再生ボタン）をクリックするか、Command + R を押してビルドおよび実行します。

### 2.3 Ubuntu Linux

1. ターミナルを開き、このプロジェクトのディレクトリに移動します。
2. 必要なパッケージ（freeglut3-dev など）がインストールされていることを確認し、以下のコマンドでビルドします。

   ```sh
   mkdir build
   cd build
   cmake ..
   make
   ```

## 3. 使い方

### 3.1 プログラムの起動方法

- **Windows**: `build\Debug\summer11.exe`
- **macOS**: `open build/Debug/summer11.app` または Xcode 上で Run
- **Ubuntu Linux**: `cd build && ./summer11`

### 3.2 操作方法

- バーテックスシェーダで動的に形状生成された図形（球など）が表示されます。

## 4. 解説

### 4.1 バーテックスシェーダ内での球の幾何生成 (simple.vert)

```glsl
#version 120

invariant gl_Position;
attribute vec2 texture;
uniform mat4 projectionMatrix;
varying vec3 diffuseColor;
uniform vec3 lightDirection;
uniform vec3 lightColor;
varying vec2 t;

void main(void)
{
  float th = 6.283185 * texture.s;
  float ph = 3.141593 * texture.t;
  float r = sin(ph);
  vec3 position = vec3(r * cos(th), cos(ph), r * sin(th));

  t = texture * 16.0;

  diffuseColor = vec3(dot(lightDirection, position)) * lightColor;
  gl_Position = projectionMatrix * vec4(position, 1.0);
}
```
