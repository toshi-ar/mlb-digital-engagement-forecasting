# MLB Digital Engagement Forecasting (Kaggle)

KaggleのMLBデジタルエンゲージメント予測のノートブックを公開しています。  
相手はこのリポジトリを開くだけで、ノートブックを直接読めます。

## ノートブック
- `your_notebook.ipynb`（Kaggleからエクスポート）

## 何をしたか（3行で）
- 目的：target1–4の予測（時系列＋選手特徴）
- 主要特徴量：targetのラグ/移動平均、calendar派生、（独自）target_acceleration など
- モデル：LightGBM（Kaggleの評価指標でベースラインより改善）

※ データはKaggleから各自ダウンロードしてください（このリポジトリには含めません）
