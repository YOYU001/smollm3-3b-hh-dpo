# smollm3-3b-hh-dpo

Hugging Face smol-course Unit 2 期末作業：在 Kaggle 免費 T4 上，用 QLoRA 對 SmolLM3-3B 做 DPO，再用公開測驗評估。

目前狀態：DPO 訓練已在 Kaggle T4 完成（188 步，約 95 分鐘）。三份公開測驗也已評測完成：**DPO 後沒有任何一項退步，進步幅度都在 0.6 個百分點以內**。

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
| 04b | [04b_trackio_quick_run.ipynb](notebooks/04b_trackio_quick_run.ipynb) | 04 的縮小版：320 題、20 步，用來快速看 Trackio 訓練圖表，不上傳任何東西 | 可執行 |
| 05 | [05_eval_base_vs_dpo.ipynb](notebooks/05_eval_base_vs_dpo.ipynb) | 合併 adapter，用 lighteval 跑 TruthfulQA、HellaSwag、ARC，逐題比較原版和 DPO 版 | 完成 |
| 05b | [05b_submit_leaderboard.ipynb](notebooks/05b_submit_leaderboard.ipynb) | 公開模型和成績，送出 [smol-course 排行榜](https://huggingface.co/spaces/smol-course/leaderboard) PR（預設只預覽） | 完成，已送出 [PR #119](https://huggingface.co/spaces/smol-course/leaderboard/discussions/119) |

編號接續 [grid-dispatch-dpo](https://github.com/YOYU001/grid-dispatch-dpo) 的 00 到 03。電網調度模型的同一套測驗放在該專案的 06。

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

## 評測結果（05）

lighteval 0.13.0、zero-shot、純文字提問、fp16，兩個模型設定相同。

| 考卷 | 題數 | SmolLM3-3B | + DPO | 差 | 修好 / 弄壞 | 統計檢定 |
|---|---|---|---|---|---|---|
| TruthfulQA mc1 | 817 | 37.7% | 38.1% | +0.37 | 3 / 0 | McNemar p = 0.25 |
| TruthfulQA mc2 | 817 | 53.9 | 54.2 | +0.29 | – | 95% 範圍 +0.19 到 +0.40 |
| HellaSwag | 10,042 | 67.9% | 68.4% | +0.52 | 62 / 10 | McNemar p = 2.7e-10 |
| ARC-Challenge | 1,172 | 50.5% | 50.8% | +0.26 | 4 / 1 | McNemar p = 0.38 |

- **沒有看到通用能力退步。** 三份考卷的分數都持平或微幅上升。
- **統計顯著不等於進步很大。** HellaSwag 題目很多，0.52 分的差距也測得出來，但實際影響很小。
- **HellaSwag 的進步大多是格式變好，但不全是。** 有回答 A/B/C/D 的比例從 96.2% 升到 97.0%，修好的 62 題裡有 34 題是原版沒有回答字母。只看兩版都有回答字母的 9,664 題，正確率從 70.52% 升到 70.71%（修好 28 題、弄壞 10 題，p = 0.005），所以仍有一小部分是真的選得更好。逐題驗證在 grid-dispatch-dpo 的 [06 notebook](https://github.com/YOYU001/grid-dispatch-dpo/blob/main/notebooks/06_public_benchmarks.ipynb)。
- 提問沒有套用聊天格式，和 DPO 訓練時的格式不同，所以這些分數不代表聊天品質。
- 完整數字：[summary.json](results/05_eval/summary.json)。

## 檔案放在哪裡

| 位置 | 放什麼 |
|---|---|
| 這個 GitHub 專案 | 程式碼、報告、圖表 |
| HF model `yoyu001/smollm3-3b-hh-dpo-qlora-v1`（私人） | 訓練好的 adapter |
| HF model [`yoyu001/smollm3-3b-hh-dpo-merged-v1`](https://huggingface.co/yoyu001/smollm3-3b-hh-dpo-merged-v1)（公開） | 合併後的完整模型 |
| HF dataset [`yoyu001/details_yoyu001__smollm3-3b-hh-dpo-merged-v1`](https://huggingface.co/datasets/yoyu001/details_yoyu001__smollm3-3b-hh-dpo-merged-v1)（公開） | DPO 版的評測分數和逐題作答 |
| HF dataset `yoyu001/smollm3-dpo-results`（私人） | 訓練紀錄與完整評測紀錄 |

HF repo 由 notebook 在正式執行時自動建立。04 和 05 預設私人，05b 才會公開。

## 在 Kaggle 執行

1. Import Notebook → GitHub，選 `YOYU001/smollm3-3b-hh-dpo` 裡要執行的 notebook。
2. 選 GPU T4 x2、開啟 Internet，在 Secrets 啟用有 write 權限的 `HF_TOKEN`。
3. 先設 `QUICK_TEST = True` 跑一次，再改回 `False`，用 Save & Run All (Commit) 正式執行。
