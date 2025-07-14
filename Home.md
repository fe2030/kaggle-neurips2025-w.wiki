<<h1>Home</h1>
<p>この Wiki は、NeurIPS Open Polymer Prediction 2025 コンペティション向けの共同開発・情報共有のハブです。<br>
リポジトリの README に書ききれない詳細や、チーム内のノウハウ蓄積・成果共有を目的としています。</p>
<hr>
<h2>🗂 目次</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#wiki-%E3%81%AE%E7%9B%AE%E7%9A%84">Wiki の目的</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E3%83%AA%E3%83%9D%E3%82%B8%E3%83%88%E3%83%AA%E6%A6%82%E8%A6%81">リポジトリ概要</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E6%A7%8B%E6%88%90">プロジェクト構成</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83">開発環境</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E6%83%85%E5%A0%B1%E5%85%B1%E6%9C%89%E3%81%AE%E6%B5%81%E3%82%8C">情報共有の流れ</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E8%B2%A2%E7%8C%AE%E6%96%B9%E6%B3%95">貢献方法</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E6%9B%B4%E6%96%B0%E5%B1%A5%E6%AD%B4">更新履歴</a></p>
</li>
</ul>
<hr>
<h2>Wiki の目的</h2>
<ul>
<li>
<p><strong>知見の可視化</strong></p>
<ul>
<li>
<p>EDA や論文調査のまとめ、手法検討の記録</p>
</li>
</ul>
</li>
<li>
<p><strong>作業手順の整理</strong></p>
<ul>
<li>
<p>データ前処理〜モデル評価までの手順を確立</p>
</li>
</ul>
</li>
<li>
<p><strong>メンバー間の情報共有</strong></p>
<ul>
<li>
<p>Slack での議論ログや成果物を紐づけ</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>リポジトリ概要</h2>
<ul>
<li>
<p><strong>言語・ライブラリ</strong>: Python</p>
</li>
<li>
<p><strong>メイン環境</strong>: Google Colaboratory</p>
</li>
<li>
<p><strong>主な用途</strong></p>
<ol>
<li>
<p>データダウンロード・前処理</p>
</li>
<li>
<p>EDA / 特徴量エンジニアリング</p>
</li>
<li>
<p>モデル開発・学習</p>
</li>
<li>
<p>結果可視化・提出ファイル作成</p>
</li>
</ol>
</li>
</ul>
<hr>
<h2>プロジェクト構成</h2>
<pre><code class="language-txt">├── README.md           # リポジトリ概要
├── requirements.txt    # （作成予定）
├── data/               # データ格納（raw, processed）
├── notebooks/          # Colab ノートブック
│   ├── eda/            # 探索的データ分析
│   ├── features/       # 特徴量生成
│   └── models/         # モデル検証・比較
├── src/                # 汎用スクリプト・モジュール
│   ├── data/           # データ処理関連
│   ├── features/       # 特徴量エンジニアリング
│   └── models/         # モデル定義・推論
├── submissions/        # 提出用ファイル
└── logs/               # 実験ログ
</code></pre>
<p>※ 詳細は各ページ（<a href="https://chatgpt.com/c/Notebooks">Notebooks</a>、<a href="https://chatgpt.com/c/Src">Src</a>）をご覧ください。</p>
<hr>
<h2>開発環境</h2>
<ol>
<li>
<p><strong>Python</strong> (3.8+)</p>
</li>
<li>
<p><strong>Google Colab</strong> をメインに利用</p>
</li>
<li>
<p>環境依存ライブラリは都度 <code inline="">requirements.txt</code> またはセル上で明示</p>
</li>
</ol>
<hr>
<h2>情報共有の流れ</h2>
<ol>
<li>
<p><strong>Slack</strong></p>
<ul>
<li>
<p>日々のディスカッション、速報共有</p>
</li>
<li>
<p>結果スクリーンショットや外部記事リンク</p>
</li>
</ul>
</li>
<li>
<p><strong>この Wiki</strong></p>
<ul>
<li>
<p>EDA 結果の要約やノウハウ</p>
</li>
<li>
<p>重要なノートブックリンク</p>
</li>
<li>
<p>実験ログや評価結果の蓄積</p>
</li>
</ul>
</li>
<li>
<p><strong>GitHub Issues / Pull Request</strong></p>
<ul>
<li>
<p>タスク管理、コードレビュー</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>貢献方法</h2>
<ul>
<li>
<p><strong>ノートブック追加・更新</strong></p>
<ol>
<li>
<p><code inline="">notebooks/</code> 以下に新規フォルダ作成</p>
</li>
<li>
<p>Wiki の「Notebooks」ページにリンクを追加</p>
</li>
</ol>
</li>
<li>
<p><strong>スクリプト追加・更新</strong></p>
<ol>
<li>
<p><code inline="">src/</code> 以下でモジュール命名規則に沿って配置</p>
</li>
<li>
<p>Wiki の「Src」ページを更新</p>
</li>
</ol>
</li>
<li>
<p><strong>ドキュメント更新</strong></p>
<ul>
<li>
<p>各セクション末尾に更新日・担当者を明記</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>更新履歴</h2>

日付 | 変更内容
-- | --
2025/07/14 | Wiki 初版作成
YYYY/MM/DD | （今後、随時追記してください）


<hr></body></html><!--EndFragment-->
</body>
</html>以下の内容案を Wiki のホームページにご提案します。公開ブランチ向けに必要最低限かつ表に出しても問題ない情報に絞っています。Markdown形式でそのまま貼り付けてお使いください。

---

# Home

この Wiki は、NeurIPS Open Polymer Prediction 2025 コンペティション向けの共同開発・情報共有のハブです。
リポジトリの README に書ききれない詳細や、チーム内のノウハウ蓄積・成果共有を目的としています。

---

## 🗂 目次

* [[Wiki の目的](https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#wiki-%E3%81%AE%E7%9B%AE%E7%9A%84)](#wiki-の目的)
* [[リポジトリ概要](https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E3%83%AA%E3%83%9D%E3%82%B8%E3%83%88%E3%83%AA%E6%A6%82%E8%A6%81)](#リポジトリ概要)
* [[プロジェクト構成](https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E6%A7%8B%E6%88%90)](#プロジェクト構成)
* [[開発環境](https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83)](#開発環境)
* [[情報共有の流れ](https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E6%83%85%E5%A0%B1%E5%85%B1%E6%9C%89%E3%81%AE%E6%B5%81%E3%82%8C)](#情報共有の流れ)
* [[貢献方法](https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E8%B2%A2%E7%8C%AE%E6%96%B9%E6%B3%95)](#貢献方法)
* [[更新履歴](https://chatgpt.com/c/6874a880-410c-800f-a664-eebae658e22f#%E6%9B%B4%E6%96%B0%E5%B1%A5%E6%AD%B4)](#更新履歴)

---

## Wiki の目的

* **知見の可視化**

  * EDA や論文調査のまとめ、手法検討の記録
* **作業手順の整理**

  * データ前処理〜モデル評価までの手順を確立
* **メンバー間の情報共有**

  * Slack での議論ログや成果物を紐づけ

---

## リポジトリ概要

* **言語・ライブラリ**: Python
* **メイン環境**: Google Colaboratory
* **主な用途**

  1. データダウンロード・前処理
  2. EDA / 特徴量エンジニアリング
  3. モデル開発・学習
  4. 結果可視化・提出ファイル作成

---

## プロジェクト構成

```txt
├── README.md           # リポジトリ概要
├── requirements.txt    # （作成予定）
├── data/               # データ格納（raw, processed）
├── notebooks/          # Colab ノートブック
│   ├── eda/            # 探索的データ分析
│   ├── features/       # 特徴量生成
│   └── models/         # モデル検証・比較
├── src/                # 汎用スクリプト・モジュール
│   ├── data/           # データ処理関連
│   ├── features/       # 特徴量エンジニアリング
│   └── models/         # モデル定義・推論
├── submissions/        # 提出用ファイル
└── logs/               # 実験ログ
```

※ 詳細は各ページ（[[Notebooks](https://chatgpt.com/c/Notebooks)](Notebooks)、[[Src](https://chatgpt.com/c/Src)](Src)）をご覧ください。

---

## 開発環境

1. **Python** (3.8+)
2. **Google Colab** をメインに利用
3. 環境依存ライブラリは都度 `requirements.txt` またはセル上で明示

---

## 情報共有の流れ

1. **Slack**

   * 日々のディスカッション、速報共有
   * 結果スクリーンショットや外部記事リンク

2. **この Wiki**

   * EDA 結果の要約やノウハウ
   * 重要なノートブックリンク
   * 実験ログや評価結果の蓄積

3. **GitHub Issues / Pull Request**

   * タスク管理、コードレビュー

---

## 貢献方法

* **ノートブック追加・更新**

  1. `notebooks/` 以下に新規フォルダ作成
  2. Wiki の「Notebooks」ページにリンクを追加
* **スクリプト追加・更新**

  1. `src/` 以下でモジュール命名規則に沿って配置
  2. Wiki の「Src」ページを更新
* **ドキュメント更新**

  * 各セクション末尾に更新日・担当者を明記

---
