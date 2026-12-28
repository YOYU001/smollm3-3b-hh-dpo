# smollm3-3b-hh-dpo

Hugging Face smol-course Unit 2 期末作業：在 Kaggle 免費 T4 上，用 QLoRA 對 SmolLM3-3B 做 DPO，再用公開測驗評估。

目前狀態：訓練 notebook 是草稿，只在 CPU 上用迷你模型和假資料試跑過，**尚未在 Kaggle 正式訓練，還沒有結果**。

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
| 04 | [04_smollm3_dpo_train.ipynb](notebooks/04_smollm3_dpo_train.ipynb) | DPO 訓練 | 草稿，待執行 |
| 05 | （規劃中） | 合併 adapter，用 lighteval 跑 TruthfulQA、HellaSwag、ARC，並和未訓練的 SmolLM3 比較 | 未開始 |

編號接續 [grid-dispatch-dpo](https://github.com/YOYU001/grid-dispatch-dpo) 的 00 到 03。之後會用同一套測驗評估電網調度模型。

## 檔案放在哪裡

| 位置 | 放什麼 |
|---|---|
| 這個 GitHub 專案 | 程式碼、報告、圖表 |
| HF model `yoyu001/smollm3-3b-hh-dpo-qlora-v1` | 訓練好的 adapter |
| HF dataset `yoyu001/smollm3-dpo-results` | 訓練紀錄與評測分數 |

兩個 HF repo 由 04 在正式訓練結束時自動建立，預設私人。

## 在 Kaggle 執行

1. Import Notebook → GitHub，選 `YOYU001/smollm3-3b-hh-dpo` 的 `notebooks/04_smollm3_dpo_train.ipynb`。
2. 選 GPU T4 x2、開啟 Internet，在 Secrets 啟用有 write 權限的 `HF_TOKEN`。
3. 先設 `QUICK_TEST = True` 跑一次，再改回 `False`，用 Save & Run All (Commit) 正式訓練。
