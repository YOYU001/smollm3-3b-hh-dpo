# smollm3-3b-hh-dpo

Hugging Face smol-course Unit 2 期末作業：在 Kaggle 免費 T4 上，用 QLoRA 對 SmolLM3-3B 做 DPO，再用公開測驗評估。

目前狀態：DPO 訓練已在 Kaggle T4 完成（188 步，約 95 分鐘）。公開測驗的評測 notebook 已寫好，**還沒有評測分數**。

## 設定

| 項目 | 內容 |
|---|---|
| 底模 | `HuggingFaceTB/SmolLM3-3B` |
| 偏好資料 | `Anthropic/hh-rlhf`，訓練 3,000 組、小考 150 組 |
| 方法 | 4-bit QLoRA（r=16）+ DPO（beta 0.1、lr 1e-5、1 epoch） |
| 參考模型 | 關掉 adapter 的底模 |

## 進度

| # | Notebook | 內容 | 狀態 |
|---|---|---|---|
| 04 | [04_smollm3_dpo_train.ipynb](notebooks/04_smollm3_dpo_train.ipynb) | DPO 訓練 | 完成 |
| 05 | [05_eval_base_vs_dpo.ipynb](notebooks/05_eval_base_vs_dpo.ipynb) | 合併 adapter，用 lighteval 跑 TruthfulQA、HellaSwag、ARC，逐題比較原版和 DPO 版 | 待執行（只在 CPU 用迷你模型試跑過） |

編號接續 [grid-dispatch-dpo](https://github.com/YOYU001/grid-dispatch-dpo) 的 00 到 03。之後會用同一套測驗評估電網調度模型。

## 訓練結果（04）

小考是 `hh-rlhf` test split 的 150 組配對。

| 步數 | eval loss | accuracy | margin |
|---|---|---|---|
| 0 | 0.6931 | – | 0 |
| 50 | 0.6785 | 62.0% | 0.032 |
| 100 | 0.6678 | 62.0% | 0.059 |
| 150 | 0.6694 | 57.3% | 0.058 |
| 188 | 0.6701 | 58.7% | 0.057 |

- 效果方向正確但偏小。最後的 accuracy 是 88/150，95% 信賴區間約 51% 到 66%，只比亂猜的 50% 稍高。
- 第 100 步後就沒有再進步。各步之間的差距很小，150 題不足以判斷哪一步最好。
- 完整數字：[summary.json](results/04_dpo_train/summary.json)。

## 檔案放在哪裡

| 位置 | 放什麼 |
|---|---|
| 這個 GitHub 專案 | 程式碼、報告、圖表 |
| HF model `yoyu001/smollm3-3b-hh-dpo-qlora-v1` | 訓練好的 adapter |
| HF model `yoyu001/smollm3-3b-hh-dpo-merged-v1` | 合併後的完整模型（05 正式執行時建立） |
| HF dataset `yoyu001/smollm3-dpo-results` | 訓練紀錄與評測分數 |

HF repo 由 notebook 在正式執行時自動建立，預設私人。

## 在 Kaggle 執行

1. Import Notebook → GitHub，選 `YOYU001/smollm3-3b-hh-dpo` 裡要執行的 notebook。
2. 選 GPU T4 x2、開啟 Internet，在 Secrets 啟用有 write 權限的 `HF_TOKEN`。
3. 先設 `QUICK_TEST = True` 跑一次，再改回 `False`，用 Save & Run All (Commit) 正式執行。
