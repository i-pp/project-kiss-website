---
layout: "../../../../layouts/DocumentLayout.astro"
title: "Local AI Fabric"
description: "手元のモデルを開発作業へ。Local AI Fabricの仕組み、始め方、参加方法を紹介します。"
locale: "ja"
eyebrow: "ローカルAI開発基盤 / 開発中"
lead: "自分のハードウェアで、自分のモデルを、開発に。"
logo: "laf"
---

## 手元で動くモデルを、普段の開発に

モデルを手元で動かせても、それだけで開発ツールから使えるわけではありません。どのモデルに処理を渡すか、そもそも使える状態かを確認する窓口が必要です。Local AI Fabric（LAF）は、推論エンジンを置き換えず、開発ツールとモデルの間をつなぎます。

目標は、ローカルAIを別のチャット画面に閉じ込めず、日々の開発に組み込めるようにすることです。現在は実験的な段階で、開発作業全体を自律的に完遂できると示すものではありません。

## 仕組み

<figure class="laf-flow">
  <figcaption>開発ツールからローカルモデルまで</figcaption>
  <ol>
    <li><strong>ChatGPT / Codex</strong><span>対応する接続からリクエストや状態確認を送信。</span></li>
    <li><strong>LAFプラグイン</strong><span>Codexではローカルの標準入出力（stdio）、対応する非公開ワークスペースでは専用接続（Tunnel）。</span></li>
    <li><strong>LAF Router</strong><span>設定済みのモデルとバックエンドを使う。</span></li>
    <li><strong>推論バックエンド</strong><span>ホスト上でモデルを実行。</span></li>
  </ol>
</figure>

ChatGPTとCodexは、対応する設定ではLAFを呼び出すクライアントです。ローカル推論は利用者が選んだ別のバックエンドが担います。現在のソースには、設定済みモデルの一覧と状態を確認できるRouterと、任意のCodex連携が含まれます。バックエンドは利用者が構成し、モデルは明示的に選びます。モデルの重みは利用者が管理する場所に置きます。プラグインの導入や更新だけで重みを取得・置換することはありません。

文書にあるCPU専用構成の例では、サードパーティーの推論バックエンドであるOllamaで、小型モデルSmolLM2を動かします。その場合は、使えるメインメモリ（DRAM）に収まるモデルから検討してください。アクセラレーターを検討する場合は、バックエンドの要件と利用可能なデバイスメモリ（VRAM）を別に確認します。モデルが一覧にあることは、GPU互換性や性能の保証ではありません。[設定済みモデルとCPU専用Routerのガイド](https://github.com/i-pp/laf/blob/0.0.1/docs/laf-configured-models.md)を参照してください。

## 始め方

1. **全体像をつかむ：** [プロジェクトの案内](https://github.com/i-pp/laf#readme)で構成と、実験的なソースに含まれる範囲を確認します。
2. **ホストを準備する：** [実行環境の準備手順](https://github.com/i-pp/laf/blob/0.0.1/docs/bootstrap.md)を読み、[モデルを選んで設定します](https://github.com/i-pp/laf/blob/0.0.1/docs/laf-model-management.md)。バックエンドとモデルは別途用意します。
3. **開発ツールをつなぐ：** [導入ガイド](https://github.com/i-pp/laf/blob/0.0.1/docs/integrated-plugin-install.md)を参照してください。Codexを使う場合は、[Codexへの登録手順](https://github.com/i-pp/laf/blob/0.0.1/docs/codex-install.md)も確認してください。

利用者が環境を構成するための手順で、ワンクリック導入や新規マシン向けの完全なクイックスタートではありません。[ドキュメント一覧](https://github.com/i-pp/laf/tree/0.0.1/docs) · [0.0.1 ソースプレビューのタグ](https://github.com/i-pp/laf/tree/0.0.1)

## ソース・ライセンス・参加方法

ソースは公開されています。[KISS Open License v1](https://github.com/i-pp/laf/blob/0.0.1/LICENSE)の適用が明示された部分は、商用を含め、ライセンス料なしで利用・改変できます。改変を公開する義務はありません。再配布する際はライセンスを添付し、該当する権利表示・帰属表示を維持し、配布する部分への変更を明示してください。別ライセンスの素材にはそれぞれの条件が適用され、名称・ロゴ・商標の使用権は付与されません。

不具合報告、ドキュメントの修正、アイデアを歓迎します。[Issue](https://github.com/i-pp/laf/issues)には試したことと結果を、[Pull Request](https://github.com/i-pp/laf/pulls)には変更の内容と確認方法を添えてください。
