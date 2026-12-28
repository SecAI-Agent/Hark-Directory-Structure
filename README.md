# Hark Directory Structure

Hark ワークスペース(`/workspace`)のフォルダ構成と、ローカル LLM モデルの一覧です。

- 生成日時: 2026-12-29 07:18 JST
- 各行: `フォルダ名/ (合計サイズ, ファイル数)`。サイズは 10 進単位(1 TB = 1,000 GB)で、配下すべてを含みます。ダウンロード途中の `.part` は含みません。
- フォルダのみ記載し、個々のファイル名は省略しています。
- 隠しフォルダ(`.cache` などの一時領域、システム管理領域)と Hark の内部領域(memory)は除外しています。
- `tools/llama.cpp`、`tools/pylib`、`tools/pylib_radar` はライブラリのため中身を展開していません。
- モデルは `models/library/<モデル>/<official|uncensored>/[<作者>/]<形式>/` の階層です(`4bit` フォルダは歴史的な名前で、現在はそのリポジトリの全量子化サイズを含みます)。

```text
/workspace/  (97.8 TB, 17,590 files)
├── built/  (1.0 MB, 47 files)
│   └── apps/  (1.0 MB, 47 files)
│       ├── 31217c9b-5496-458b-8e00-b24196bb5219/  (464.5 KB, 15 files)
│       │   ├── data/  (41.0 KB, 1 files)
│       │   └── fixtures/  (365.2 KB, 6 files)
│       │       └── library/  (365.2 KB, 6 files)
│       │           └── _tool/  (191.1 KB, 5 files)
│       ├── 31217c9b-5496-458b-8e00-b24196bb5219-prev-b895252a/  (426.1 KB, 14 files)
│       │   └── fixtures/  (365.2 KB, 6 files)
│       │       └── library/  (365.2 KB, 6 files)
│       │           └── _tool/  (191.1 KB, 5 files)
│       ├── 7833502c-199f-4212-97f8-f7090d051388/  (52.6 KB, 8 files)
│       │   ├── data/  (8.2 KB, 1 files)
│       │   └── fixtures/  (14.1 KB, 1 files)
│       └── 9ad61229-91ee-4ee1-a6ae-3eaa4c018f20/  (81.3 KB, 10 files)
│           ├── data/  (24.6 KB, 1 files)
│           └── fixtures/  (6.5 KB, 1 files)
├── datasets/  (95.0 GB, 6,178 files)
│   └── cyber-security/  (95.0 GB, 6,176 files)
│       ├── ai-ml-security/  (32.0 KB, 4 files)
│       ├── ai-security/  (3.4 KB, 1 files)
│       ├── api-security/  (21.7 KB, 3 files)
│       ├── blockchain-security/  (6.6 KB, 4 files)
│       ├── blue-team/  (66.9 KB, 8 files)
│       ├── botnet-ddos/  (63.4 KB, 2 files)
│       ├── bug-bounty/  (2.5 KB, 1 files)
│       ├── cloud-security/  (660.0 MB, 2 files)
│       ├── compliance/  (15.0 KB, 4 files)
│       ├── container-security/  (16.5 KB, 4 files)
│       ├── cryptography/  (33.7 KB, 5 files)
│       ├── cybersecurity-knowledge-expansion/  (14.4 KB, 2 files)
│       ├── defensive-security/  (3.2 KB, 1 files)
│       ├── devsecops/  (12.1 KB, 4 files)
│       ├── digital-forensics/  (23.2 KB, 4 files)
│       ├── identity-access-management/  (12.2 KB, 4 files)
│       ├── iot-openthread-security/  (98.0 KB, 8 files)
│       ├── labs-scenarios/  (5.8 KB, 1 files)
│       ├── malware/  (559.5 KB, 4 files)
│       ├── mobile-security/  (25.2 KB, 4 files)
│       ├── network-security/  (52.5 KB, 5 files)
│       ├── offensive-security/  (4.4 KB, 1 files)
│       ├── osint/  (11.6 KB, 4 files)
│       ├── penetration-testing/  (5.0 KB, 1 files)
│       ├── phishing/  (106.5 KB, 4 files)
│       ├── ransomware/  (94.8 KB, 3 files)
│       ├── red-team/  (188.6 KB, 8 files)
│       ├── reverse-engineering/  (30.1 KB, 4 files)
│       ├── security-code/  (20.7 MB, 3 files)
│       ├── security-research/  (3.8 KB, 1 files)
│       ├── social-engineering/  (11.2 KB, 4 files)
│       ├── supply-chain-security/  (13.8 KB, 4 files)
│       ├── vapt/  (30.1 KB, 4 files)
│       ├── vulnerability-intelligence/  (8.2 GB, 26 files)
│       └── web-security/  (1.9 KB, 1 files)
├── models/  (97.8 TB, 7,388 files)
│   └── library/  (97.8 TB, 7,387 files)
│       ├── DeepSeek-V4.1-Flash-1017/  (8.3 TB, 433 files)
│       │   ├── official/  (6.2 TB, 303 files)
│       │   │   ├── 4bit/  (3.1 TB, 60 files)
│       │   │   │   ├── UD-IQ1_M/  (250.4 GB, 5 files)
│       │   │   │   ├── UD-IQ1_S/  (233.0 GB, 5 files)
│       │   │   │   ├── UD-IQ2_XXS/  (300.5 GB, 6 files)
│       │   │   │   ├── UD-IQ3_S/  (423.6 GB, 8 files)
│       │   │   │   ├── UD-IQ3_XXS/  (394.7 GB, 7 files)
│       │   │   │   ├── UD-Q2_K_XL/  (334.8 GB, 7 files)
│       │   │   │   ├── UD-Q4_K_XL/  (500.7 GB, 9 files)
│       │   │   │   ├── dspark/  (8.5 GB, 2 files)
│       │   │   │   └── engram/  (609.8 GB, 6 files)
│       │   │   ├── BF16/  (1.3 TB, 80 files)
│       │   │   │   ├── encoding/  (74.3 KB, 12 files)
│       │   │   │   │   └── tests/  (13.9 KB, 10 files)
│       │   │   │   └── inference/  (398.9 KB, 14 files)
│       │   │   │       └── examples/  (271.1 KB, 4 files)
│       │   │   │           └── images/  (268.6 KB, 2 files)
│       │   │   ├── FP16/  (1.3 TB, 80 files)
│       │   │   │   ├── encoding/  (74.3 KB, 12 files)
│       │   │   │   │   └── tests/  (13.9 KB, 10 files)
│       │   │   │   └── inference/  (398.9 KB, 14 files)
│       │   │   │       └── examples/  (271.1 KB, 4 files)
│       │   │   │           └── images/  (268.6 KB, 2 files)
│       │   │   └── FP8/  (510.3 GB, 83 files)
│       │   │       ├── encoding/  (86.5 KB, 13 files)
│       │   │       │   └── tests/  (13.9 KB, 10 files)
│       │   │       └── inference/  (400.9 KB, 15 files)
│       │   │           └── examples/  (271.1 KB, 4 files)
│       │   │               └── images/  (268.6 KB, 2 files)
│       │   └── uncensored/  (2.1 TB, 130 files)
│       │       ├── 4bit/  (1.6 TB, 45 files)
│       │       │   ├── Q2_K/  (264.5 GB, 10 files)
│       │       │   ├── Q3_K_M/  (347.3 GB, 10 files)
│       │       │   ├── Q4_K_M/  (444.7 GB, 10 files)
│       │       │   └── Q8_0/  (508.0 GB, 10 files)
│       │       └── FP8/  (510.3 GB, 85 files)
│       │           ├── encoding/  (86.5 KB, 13 files)
│       │           │   └── tests/  (13.9 KB, 10 files)
│       │           └── inference/  (400.9 KB, 15 files)
│       │               └── examples/  (271.1 KB, 4 files)
│       │                   └── images/  (268.6 KB, 2 files)
│       ├── DeepSeek-V4.1-Flash-1214/  (12.2 TB, 391 files)
│       │   ├── official/  (7.0 TB, 199 files)
│       │   │   ├── FP8/  (510.3 GB, 84 files)
│       │   │   │   ├── assets/  (243.9 KB, 1 files)
│       │   │   │   ├── encoding/  (94.8 KB, 13 files)
│       │   │   │   │   └── tests/  (13.9 KB, 10 files)
│       │   │   │   └── inference/  (401.2 KB, 15 files)
│       │   │   │       └── examples/  (271.1 KB, 4 files)
│       │   │   │           └── images/  (268.6 KB, 2 files)
│       │   │   ├── GGUF-ggml-org/  (650.7 GB, 18 files)
│       │   │   └── GGUF-unsloth/  (5.9 TB, 97 files)
│       │   │       ├── BF16/  (698.8 GB, 9 files)
│       │   │       ├── Q8_0/  (514.5 GB, 9 files)
│       │   │       ├── UD-IQ1_M/  (250.4 GB, 5 files)
│       │   │       ├── UD-IQ1_S/  (233.0 GB, 5 files)
│       │   │       ├── UD-IQ2_XXS/  (300.5 GB, 6 files)
│       │   │       ├── UD-IQ3_S/  (423.6 GB, 8 files)
│       │   │       ├── UD-IQ3_XXS/  (394.7 GB, 7 files)
│       │   │       ├── UD-Q2_K_XL/  (334.8 GB, 7 files)
│       │   │       ├── UD-Q3_K_XL/  (491.2 GB, 8 files)
│       │   │       ├── UD-Q4_K_XL/  (506.9 GB, 9 files)
│       │   │       ├── UD-Q8_K_XL/  (508.4 GB, 9 files)
│       │   │       ├── dspark/  (8.5 GB, 2 files)
│       │   │       └── engram/  (1.2 TB, 8 files)
│       │   └── uncensored/  (5.2 TB, 192 files)
│       │       ├── huihui-ai/  (3.4 TB, 74 files)
│       │       │   └── GGUF/  (3.4 TB, 74 files)
│       │       │       ├── ISTA-DASLab/  (475.3 GB, 17 files)
│       │       │       │   ├── GSQ-RCO-IQ1_M/  (121.0 GB, 5 files)
│       │       │       │   ├── GSQ-RCO-IQ1_S/  (103.8 GB, 5 files)
│       │       │       │   └── GSQ-RCO-IQ2_XXS/  (138.8 GB, 5 files)
│       │       │       └── unsloth/  (2.9 TB, 56 files)
│       │       │           ├── UD-IQ1_M/  (250.4 GB, 5 files)
│       │       │           ├── UD-IQ1_S/  (233.0 GB, 5 files)
│       │       │           ├── UD-IQ2_XXS/  (300.5 GB, 6 files)
│       │       │           ├── UD-IQ3_S/  (423.6 GB, 8 files)
│       │       │           ├── UD-IQ3_XXS/  (394.7 GB, 7 files)
│       │       │           ├── UD-Q2_K_XL/  (334.8 GB, 7 files)
│       │       │           ├── UD-Q3_K_XL/  (490.7 GB, 8 files)
│       │       │           └── UD-Q4_K_XL/  (506.9 GB, 9 files)
│       │       ├── mrfakename/  (1.2 TB, 102 files)
│       │       │   ├── FP8/  (510.3 GB, 88 files)
│       │       │   │   ├── assets/  (243.9 KB, 1 files)
│       │       │   │   ├── encoding/  (94.8 KB, 13 files)
│       │       │   │   │   └── tests/  (13.9 KB, 10 files)
│       │       │   │   └── inference/  (401.2 KB, 15 files)
│       │       │   │       └── examples/  (271.1 KB, 4 files)
│       │       │   │           └── images/  (268.6 KB, 2 files)
│       │       │   └── GGUF/  (698.9 GB, 14 files)
│       │       │       └── Q8_0/  (698.8 GB, 9 files)
│       │       └── orcarouter/  (574.5 GB, 16 files)
│       │           └── GGUF/  (574.5 GB, 16 files)
│       │               ├── Mix-128G/  (224.6 GB, 5 files)
│       │               └── Mix-256G/  (346.4 GB, 7 files)
│       ├── Ergo/  (4.6 TB, 240 files)
│       │   └── official/  (4.6 TB, 240 files)
│       │       ├── BF16/  (2.2 TB, 75 files)
│       │       │   └── assets/  (114.0 KB, 1 files)
│       │       ├── GGUF/  (622.0 GB, 9 files)
│       │       ├── MXFP8/  (1.2 TB, 75 files)
│       │       │   └── assets/  (114.0 KB, 1 files)
│       │       ├── Native/  (626.1 GB, 76 files)
│       │       │   └── assets/  (114.0 KB, 1 files)
│       │       └── dspark/  (6.5 GB, 5 files)
│       ├── GLM-5.3/  (16.1 TB, 1,901 files)
│       │   ├── official/  (9.7 TB, 872 files)
│       │   │   ├── 4bit/  (6.0 TB, 143 files)
│       │   │   │   ├── BF16/  (1.5 TB, 33 files)
│       │   │   │   ├── Q8_0/  (801.4 GB, 17 files)
│       │   │   │   ├── UD-IQ1_M/  (228.5 GB, 6 files)
│       │   │   │   ├── UD-IQ1_S/  (216.7 GB, 6 files)
│       │   │   │   ├── UD-IQ2_M/  (238.6 GB, 6 files)
│       │   │   │   ├── UD-IQ3_XXS/  (281.7 GB, 7 files)
│       │   │   │   ├── UD-IQ4_XS/  (365.3 GB, 9 files)
│       │   │   │   ├── UD-Q2_K_XL/  (253.9 GB, 7 files)
│       │   │   │   ├── UD-Q3_K_XL/  (343.0 GB, 9 files)
│       │   │   │   ├── UD-Q4_K_XL/  (467.3 GB, 11 files)
│       │   │   │   ├── UD-Q5_K_XL/  (562.5 GB, 13 files)
│       │   │   │   └── UD-Q6_K_XL/  (684.4 GB, 16 files)
│       │   │   ├── BF16/  (1.5 TB, 290 files)
│       │   │   ├── FP16/  (1.5 TB, 290 files)
│       │   │   └── FP8/  (755.7 GB, 149 files)
│       │   └── uncensored/  (6.4 TB, 1,029 files)
│       │       ├── 4bit/  (2.6 TB, 158 files)
│       │       │   ├── Q2_K/  (315.9 GB, 19 files)
│       │       │   ├── Q3_K_M/  (397.7 GB, 23 files)
│       │       │   ├── Q4_K_M/  (454.6 GB, 27 files)
│       │       │   ├── Q6_K/  (648.9 GB, 40 files)
│       │       │   └── Q8/  (825.0 GB, 48 files)
│       │       ├── BF16/  (1.5 TB, 289 files)
│       │       ├── FP16/  (1.5 TB, 289 files)
│       │       └── FP8/  (755.7 GB, 293 files)
│       ├── GLM-5.3-Flash/  (4.6 TB, 431 files)
│       │   ├── official/  (1.4 TB, 211 files)
│       │   │   ├── BF16/  (642.7 GB, 129 files)
│       │   │   ├── FP8/  (328.4 GB, 71 files)
│       │   │   └── GGUF/  (440.1 GB, 11 files)
│       │   └── uncensored/  (3.2 TB, 220 files)
│       │       ├── huihui-ai/  (1.6 TB, 48 files)
│       │       │   └── GGUF/  (1.6 TB, 48 files)
│       │       │       ├── UD-IQ1_M/  (97.6 GB, 3 files)
│       │       │       ├── UD-IQ1_S/  (93.1 GB, 3 files)
│       │       │       ├── UD-IQ2_XXS/  (101.8 GB, 4 files)
│       │       │       ├── UD-IQ3_XXS/  (120.4 GB, 4 files)
│       │       │       ├── UD-IQ4_XS/  (156.8 GB, 5 files)
│       │       │       ├── UD-Q2_K_XL/  (108.7 GB, 4 files)
│       │       │       ├── UD-Q3_K_XL/  (147.5 GB, 4 files)
│       │       │       ├── UD-Q4_K_XL/  (199.7 GB, 6 files)
│       │       │       ├── UD-Q5_K_XL/  (240.3 GB, 6 files)
│       │       │       └── UD-Q6_K_XL/  (291.8 GB, 7 files)
│       │       └── orcarouter/  (1.6 TB, 172 files)
│       │           ├── FP8/  (328.4 GB, 71 files)
│       │           ├── GGUF/  (1.1 TB, 28 files)
│       │           │   ├── Q2_K/  (116.9 GB, 3 files)
│       │           │   ├── Q3_K_M/  (152.7 GB, 4 files)
│       │           │   ├── Q4_K_M/  (193.0 GB, 5 files)
│       │           │   ├── Q6_K/  (263.4 GB, 6 files)
│       │           │   └── Q8_0/  (341.0 GB, 8 files)
│       │           └── NVFP4/  (205.1 GB, 73 files)
│       ├── GLM-5.4/  (4.2 TB, 852 files)
│       │   ├── official/  (3.0 TB, 733 files)
│       │   │   ├── BF16/  (1.5 TB, 291 files)
│       │   │   ├── FP8/  (757.0 GB, 151 files)
│       │   │   └── main/  (780.3 GB, 291 files)
│       │   └── uncensored/  (1.1 TB, 119 files)
│       │       └── orcarouter/  (1.1 TB, 119 files)
│       │           ├── GGUF/  (669.6 GB, 18 files)
│       │           │   ├── Mix-284G/  (284.0 GB, 7 files)
│       │           │   └── Mix-386G/  (385.5 GB, 9 files)
│       │           └── NVFP4/  (466.2 GB, 101 files)
│       ├── Inkling-2-Mini/  (841.0 GB, 102 files)
│       │   ├── official/  (136.6 GB, 21 files)
│       │   │   ├── BF16/  (20.2 GB, 13 files)
│       │   │   │   └── tiktoken/  (3.4 MB, 1 files)
│       │   │   └── GGUF/  (116.4 GB, 8 files)
│       │   └── uncensored/  (704.5 GB, 81 files)
│       │       ├── huihui-ai/  (623.6 GB, 63 files)
│       │       │   ├── BF16/  (20.2 GB, 12 files)
│       │       │   ├── GGUF/  (290.9 GB, 24 files)
│       │       │   │   ├── GSQ-RCO/  (42.2 GB, 6 files)
│       │       │   │   ├── ggml-org/  (115.9 GB, 5 files)
│       │       │   │   └── unsloth/  (132.7 GB, 12 files)
│       │       │   ├── GGUF-mradermacher/  (985.3 MB, 2 files)
│       │       │   └── GGUF-mradermacher-i1/  (311.6 GB, 25 files)
│       │       └── orcarouter/  (80.8 GB, 18 files)
│       │           ├── BF16/  (53.5 GB, 14 files)
│       │           │   └── tiktoken/  (3.4 MB, 1 files)
│       │           └── GGUF/  (27.4 GB, 4 files)
│       ├── Inkling-2-Small/  (1.0 TB, 96 files)
│       │   └── official/  (1.0 TB, 96 files)
│       │       ├── BF16/  (393.5 GB, 36 files)
│       │       │   └── tiktoken/  (3.4 MB, 1 files)
│       │       └── MXFP8/  (622.8 GB, 60 files)
│       │           └── tiktoken/  (3.4 MB, 1 files)
│       ├── Kimi-K3.1-Pro/  (1.6 TB, 111 files)
│       │   └── official/  (1.6 TB, 111 files)
│       │       └── main/  (1.6 TB, 111 files)
│       │           └── assets/  (88.0 KB, 1 files)
│       ├── MiniMax-M3.1-Flash/  (1.8 TB, 123 files)
│       │   ├── official/  (1.7 TB, 117 files)
│       │   │   ├── GGUF-unsloth/  (1.5 TB, 46 files)
│       │   │   │   ├── UD-IQ1_M/  (129.4 GB, 4 files)
│       │   │   │   ├── UD-IQ2_XXS/  (134.9 GB, 4 files)
│       │   │   │   ├── UD-IQ3_S/  (175.5 GB, 5 files)
│       │   │   │   ├── UD-IQ3_XXS/  (160.0 GB, 5 files)
│       │   │   │   ├── UD-Q2_K_XL/  (143.9 GB, 4 files)
│       │   │   │   ├── UD-Q3_K_XL/  (194.0 GB, 5 files)
│       │   │   │   ├── UD-Q4_K_XL/  (249.4 GB, 7 files)
│       │   │   │   └── UD-Q8_K_XL/  (259.1 GB, 7 files)
│       │   │   └── main/  (252.4 GB, 71 files)
│       │   │       ├── docs/  (8.3 KB, 1 files)
│       │   │       ├── dspark/  (2.3 GB, 3 files)
│       │   │       └── figures/  (8.5 KB, 1 files)
│       │   └── uncensored/  (112.9 GB, 6 files)
│       │       └── orcarouter/  (112.9 GB, 6 files)
│       │           └── GGUF/  (112.9 GB, 6 files)
│       │               └── Mix-128G/  (111.9 GB, 3 files)
│       ├── Qwen3.8-2.4T-A95B/  (24.9 TB, 982 files)
│       │   └── official/  (24.9 TB, 982 files)
│       │       ├── 4bit/  (12.6 TB, 313 files)
│       │       │   ├── BF16/  (4.9 TB, 140 files)
│       │       │   ├── Q8_0/  (2.6 TB, 56 files)
│       │       │   ├── UD-IQ1_M/  (564.0 GB, 13 files)
│       │       │   ├── UD-IQ1_S/  (508.4 GB, 12 files)
│       │       │   ├── UD-IQ2_XS/  (730.7 GB, 16 files)
│       │       │   ├── UD-IQ2_XXS/  (656.6 GB, 15 files)
│       │       │   ├── UD-IQ3_XXS/  (955.5 GB, 21 files)
│       │       │   ├── UD-IQ4_XS/  (1.3 TB, 29 files)
│       │       │   └── UD-Q1_0/  (397.3 GB, 10 files)
│       │       ├── BF16/  (4.9 TB, 223 files)
│       │       ├── FP16/  (4.9 TB, 223 files)
│       │       └── FP8/  (2.5 TB, 223 files)
│       ├── Qwen3.8-27B/  (1.7 TB, 298 files)
│       │   ├── official/  (622.5 GB, 175 files)
│       │   │   ├── 4bit/  (480.4 GB, 33 files)
│       │   │   │   ├── BF16/  (54.7 GB, 2 files)
│       │   │   │   └── MTP/  (1.4 GB, 1 files)
│       │   │   ├── BF16/  (55.6 GB, 31 files)
│       │   │   ├── FP16/  (55.6 GB, 31 files)
│       │   │   └── FP8/  (30.9 GB, 80 files)
│       │   └── uncensored/  (1.0 TB, 123 files)
│       │       ├── 4bit/  (919.9 GB, 61 files)
│       │       │   └── patch-unsloth/  (65.6 GB, 9 files)
│       │       │       └── patch-unsloth-all/  (65.6 GB, 7 files)
│       │       ├── BF16/  (55.6 GB, 31 files)
│       │       └── FP16/  (55.6 GB, 31 files)
│       ├── Qwen3.8-Flash-Next/  (12.4 TB, 1,020 files)
│       │   ├── official/  (1.0 TB, 303 files)
│       │   │   ├── BF16/  (360.0 GB, 143 files)
│       │   │   ├── FP8/  (185.6 GB, 143 files)
│       │   │   └── GGUF/  (493.3 GB, 17 files)
│       │   └── uncensored/  (11.4 TB, 717 files)
│       │       ├── huihui-ai/  (5.9 TB, 285 files)
│       │       │   ├── BF16/  (360.0 GB, 143 files)
│       │       │   ├── GGUF/  (894.1 GB, 30 files)
│       │       │   │   ├── BF16/  (354.0 GB, 8 files)
│       │       │   │   ├── Q8_0/  (188.2 GB, 6 files)
│       │       │   │   ├── swift-IQ2_XS/  (68.2 GB, 2 files)
│       │       │   │   ├── swift-IQ3_XXS/  (76.0 GB, 2 files)
│       │       │   │   ├── unsloth-UD-IQ4_XS/  (93.7 GB, 3 files)
│       │       │   │   └── unsloth-UD-Q4_K_XL/  (111.3 GB, 4 files)
│       │       │   ├── GGUF-mradermacher/  (1.3 TB, 28 files)
│       │       │   ├── GGUF-mradermacher-i1/  (2.2 TB, 40 files)
│       │       │   └── GGUF-v2/  (1.1 TB, 44 files)
│       │       │       ├── patch-unsloth/  (3.6 GB, 4 files)
│       │       │       │   └── patch-unsloth-all/  (3.6 GB, 2 files)
│       │       │       ├── swift-IQ2_XS/  (68.2 GB, 2 files)
│       │       │       ├── swift-IQ3_S/  (83.7 GB, 2 files)
│       │       │       ├── swift-IQ3_XXS/  (76.0 GB, 2 files)
│       │       │       ├── unsloth-Q8_0/  (188.2 GB, 6 files)
│       │       │       ├── unsloth-UD-IQ4_XS/  (93.7 GB, 3 files)
│       │       │       ├── unsloth-UD-Q4_K_XL/  (111.3 GB, 4 files)
│       │       │       ├── unsloth-UD-Q4_K_XL-V2/  (112.5 GB, 6 files)
│       │       │       ├── unsloth-UD-Q5_K_XL/  (158.3 GB, 6 files)
│       │       │       └── unsloth-UD-Q6_K_XL/  (169.2 GB, 6 files)
│       │       └── orcarouter/  (5.5 TB, 432 files)
│       │           ├── BF16/  (360.0 GB, 143 files)
│       │           ├── FP8/  (185.6 GB, 143 files)
│       │           ├── GGUF/  (1.9 TB, 55 files)
│       │           ├── GGUF-mradermacher/  (1.3 TB, 28 files)
│       │           ├── GGUF-mradermacher-i1/  (1.5 TB, 31 files)
│       │           └── NVFP4/  (183.5 GB, 32 files)
│       ├── Qwen4-35B-A3B/  (3.5 TB, 369 files)
│       │   ├── official/  (584.1 GB, 133 files)
│       │   │   ├── BF16/  (113.7 GB, 54 files)
│       │   │   │   └── tokenizer-compat/  (23.9 MB, 5 files)
│       │   │   ├── FP8/  (60.2 GB, 54 files)
│       │   │   │   └── tokenizer-compat/  (23.9 MB, 5 files)
│       │   │   └── GGUF/  (410.2 GB, 25 files)
│       │   └── uncensored/  (2.9 TB, 235 files)
│       │       ├── huihui-ai/  (2.7 TB, 177 files)
│       │       │   ├── BF16/  (136.5 GB, 58 files)
│       │       │   │   └── abliterated-patch-all/  (22.8 GB, 5 files)
│       │       │   ├── GGUF/  (1.3 TB, 72 files)
│       │       │   │   ├── ISTA-DASLab/  (60.0 GB, 4 files)
│       │       │   │   ├── patch-unsloth/  (78.6 GB, 9 files)
│       │       │   │   │   └── patch-unsloth-all/  (78.6 GB, 7 files)
│       │       │   │   ├── ukisai-Swift/  (224.7 GB, 9 files)
│       │       │   │   └── unsloth/  (897.5 GB, 48 files)
│       │       │   │       ├── BF16/  (112.8 GB, 3 files)
│       │       │   │       ├── Q8_0/  (60.0 GB, 2 files)
│       │       │   │       ├── UD-IQ1_M/  (22.3 GB, 2 files)
│       │       │   │       ├── UD-IQ1_S/  (21.3 GB, 2 files)
│       │       │   │       ├── UD-IQ2_M/  (26.6 GB, 2 files)
│       │       │   │       ├── UD-IQ2_S/  (25.5 GB, 2 files)
│       │       │   │       ├── UD-IQ2_XS/  (24.5 GB, 2 files)
│       │       │   │       ├── UD-IQ2_XXS/  (23.4 GB, 2 files)
│       │       │   │       ├── UD-IQ3_S/  (29.8 GB, 2 files)
│       │       │   │       ├── UD-IQ3_XXS/  (28.7 GB, 2 files)
│       │       │   │       ├── UD-IQ4_NL/  (33.1 GB, 2 files)
│       │       │   │       ├── UD-IQ4_XS/  (32.0 GB, 2 files)
│       │       │   │       ├── UD-Q2_K_XL/  (27.7 GB, 2 files)
│       │       │   │       ├── UD-Q3_K_XL/  (30.9 GB, 2 files)
│       │       │   │       ├── UD-Q4_K_M/  (35.2 GB, 2 files)
│       │       │   │       ├── UD-Q4_K_S/  (34.2 GB, 2 files)
│       │       │   │       ├── UD-Q4_K_XL/  (36.2 GB, 2 files)
│       │       │   │       ├── UD-Q5_K_M/  (42.4 GB, 2 files)
│       │       │   │       ├── UD-Q5_K_S/  (41.3 GB, 2 files)
│       │       │   │       ├── UD-Q5_K_XL/  (43.2 GB, 2 files)
│       │       │   │       ├── UD-Q6_K/  (50.9 GB, 2 files)
│       │       │   │       ├── UD-Q6_K_XL/  (52.2 GB, 2 files)
│       │       │   │       └── UD-Q8_K_XL/  (62.3 GB, 2 files)
│       │       │   ├── GGUF-ZhStyle-MLFix-Merged-abliterated/  (211.8 GB, 8 files)
│       │       │   │   ├── BF16/  (112.8 GB, 3 files)
│       │       │   │   ├── Q4_K_M/  (39.0 GB, 2 files)
│       │       │   │   └── Q8_0/  (60.0 GB, 2 files)
│       │       │   ├── GGUF-mradermacher/  (413.0 GB, 14 files)
│       │       │   └── GGUF-mradermacher-i1/  (697.8 GB, 25 files)
│       │       └── orcarouter/  (177.7 GB, 58 files)
│       │           ├── BF16/  (113.7 GB, 54 files)
│       │           │   └── tokenizer-compat/  (23.9 MB, 5 files)
│       │           └── GGUF/  (64.0 GB, 4 files)
│       └── _tool/  (1.8 MB, 37 files)
├── projects/  (289.3 KB, 6 files)
│   ├── 2d15a1dd-e98f-4906-98ac-01655f98c19f/  (0 B, 0 files)
│   │   └── work/  (0 B, 0 files)
│   └── 84b438bd-1681-4441-9238-27ff0a7007ad/  (289.3 KB, 6 files)
│       ├── files/  (194.0 KB, 1 files)
│       │   └── uploads/  (194.0 KB, 1 files)
│       └── work/  (95.2 KB, 5 files)
├── tools/  (189.0 MB, 3,960 files)
│   ├── gguf-radar/  (679.1 KB, 61 files)
│   │   ├── assets/  (6.3 KB, 3 files)
│   │   ├── build/  (200.4 KB, 9 files)
│   │   │   ├── bdist.linux-aarch64/  (0 B, 0 files)
│   │   │   └── lib/  (200.4 KB, 9 files)
│   │   │       └── gguf_radar/  (200.4 KB, 9 files)
│   │   ├── docs/  (61.3 KB, 9 files)
│   │   ├── examples/  (628 B, 1 files)
│   │   ├── rules/  (3.2 KB, 1 files)
│   │   ├── scripts/  (16.0 KB, 3 files)
│   │   ├── src/  (209.6 KB, 15 files)
│   │   │   ├── gguf_radar/  (200.4 KB, 9 files)
│   │   │   └── gguf_radar.egg-info/  (9.1 KB, 6 files)
│   │   └── tests/  (151.2 KB, 9 files)
│   ├── llama.cpp/  (23.8 MB, 13 files)
│   ├── pylib/  (98.3 MB, 2,451 files)
│   └── pylib_radar/  (65.2 MB, 1,432 files)
├── uploads/  (22.7 MB, 9 files)
└── work/  (3.5 KB, 2 files)
    └── brief/  (3.5 KB, 2 files)
```

## ローカル LLM モデル一覧

全 87 項目(完了 87、取得中 0)、現在の合計 約 97.8 TB。サイズは GB(10 進)、ファイル数は管理用ファイルを含みます。

### DeepSeek-V4.1-Flash-1017(計 8,323.9 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/4bit | `unsloth/DeepSeek-V4.1-Flash-1017-GGUF` | 3,066.8 | 62 | 完了 | 除外: UD-Q3_K_XL, UD-Q8_K_XL / MALICIOUS: unsloth UD-Q4_K_XL shard 00008 trailing data / 2026-12-22: excluded UD-Q3_K_XL/,UD-Q8_K_XL/ (radar MALICIOUS) |
| official/BF16 | `EnvLoop/DeepSeek-V4.1-Flash-1017-bf16` | 1,336.0 | 82 | 完了 |  |
| official/FP16 | official/BF16 から変換 | 1,336.0 | 82 | 完了 |  |
| official/FP8 | `deepseek-ai/DeepSeek-V4.1-Flash-1017` | 510.3 | 85 | 完了 |  |
| uncensored/4bit | `mrfakename/DeepSeek-V4.1-Flash-1017-abliterated-GGUF` | 1,564.5 | 47 | 完了 |  |
| uncensored/FP8 | `mrfakename/DeepSeek-V4.1-Flash-1017-abliterated` | 510.3 | 87 | 完了 |  |

### DeepSeek-V4.1-Flash-1214(計 12,243.5 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/FP8 | `deepseek-ai/DeepSeek-V4.1-Flash-1214` | 510.3 | 86 | 完了 |  |
| official/GGUF-ggml-org | `ggml-org/DeepSeek-V4.1-Flash-1214-GGUF` | 650.7 | 21 | 完了 |  |
| official/GGUF-unsloth | `unsloth/DeepSeek-V4.1-Flash-1214-GGUF` | 5,888.0 | 99 | 完了 | 一部のみ: BF16, Q8_0, UD-IQ1_M, UD-IQ1_S, UD-IQ2_XXS, UD-IQ3_S, UD-IQ3_XXS, UD-Q2_K_XL, UD-Q3_K_XL, UD-Q4_K_XL, dspark, engram / UD-Q8_K_XL excluded: shard 00008 MALICIOUS (radar 2026-12-16) |
| uncensored/huihui-ai/GGUF | `huihui-ai/Huihui-DeepSeek-V4.1-Flash-1214-GGUF` | 3,410.8 | 76 | 完了 |  |
| uncensored/mrfakename/FP8 | `mrfakename/DeepSeek-V4.1-Flash-1214-abliterated` | 510.3 | 90 | 完了 |  |
| uncensored/mrfakename/GGUF | `mrfakename/DeepSeek-V4.1-Flash-1214-abliterated-GGUF` | 698.9 | 16 | 完了 |  |
| uncensored/orcarouter/GGUF | `orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-GGUF` | 574.5 | 18 | 完了 |  |

### Ergo(計 4,637.6 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/BF16 | `Amazon-FMR/Ergo-bf16` | 2,215.8 | 77 | 完了 |  |
| official/GGUF | `ggml-org/Ergo-GGUF` | 622.0 | 12 | 完了 |  |
| official/MXFP8 | `Amazon-FMR/Ergo-mxfp8` | 1,167.3 | 77 | 完了 |  |
| official/Native | `Amazon-FMR/Ergo` | 626.1 | 81 | 完了 |  |
| official/dspark | `Amazon-FMR/Ergo-dspark` | 6.5 | 7 | 完了 |  |

### GLM-5.3-Flash(計 4,571.7 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/BF16 | `zai-org/GLM-5.3-Flash-BF16` | 642.7 | 131 | 完了 | SUSPICIOUS: chat template conditional_logic_bomb (tool_reference, risk 55) |
| official/FP8 | `zai-org/GLM-5.3-Flash` | 328.4 | 75 | 完了 | SUSPICIOUS: chat template conditional_logic_bomb (tool_reference, risk 55) |
| official/GGUF | `ggml-org/GLM-5.3-Flash-GGUF` | 440.1 | 14 | 完了 | SUSPICIOUS: chat template conditional_logic_bomb (tool_reference, risk 55) |
| uncensored/huihui-ai/GGUF | `huihui-ai/Huihui-GLM-5.3-Flash-abliterated-GGUF` | 1,559.0 | 50 | 完了 | SUSPICIOUS: chat template conditional_logic_bomb (tool_reference, risk 55) |
| uncensored/orcarouter/FP8 | `orcarouter/GLM-5.3-Flash-Uncensored-FP8` | 328.4 | 73 | 完了 | SUSPICIOUS: chat template conditional_logic_bomb (tool_reference, risk 55) |
| uncensored/orcarouter/GGUF | `orcarouter/GLM-5.3-Flash-Uncensored-GGUF` | 1,068.1 | 30 | 完了 | SUSPICIOUS: chat template conditional_logic_bomb (tool_reference, risk 55) |
| uncensored/orcarouter/NVFP4 | `orcarouter/GLM-5.3-Flash-Uncensored-NVFP4` | 205.1 | 75 | 完了 | SUSPICIOUS: chat template conditional_logic_bomb (tool_reference, risk 55) |

### GLM-5.3(計 16,132.3 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/4bit | `unsloth/GLM-5.3-GGUF` | 5,952.2 | 145 | 完了 | radar SUSPICIOUS chat template (tool_reference branch); 2026-12-22 Hiromu: treat as false positive, get all quants |
| official/BF16 | `zai-org/GLM-5.3-BF16` | 1,506.7 | 292 | 完了 |  |
| official/FP16 | official/BF16 から変換 | 1,506.7 | 292 | 完了 |  |
| official/FP8 | `zai-org/GLM-5.3` | 755.7 | 157 | 完了 |  |
| uncensored/4bit | `softwareweaver/GLM-5.3-Uncensored-GGUF` | 2,642.0 | 160 | 完了 | radar SUSPICIOUS chat template (tool_reference branch); 2026-12-22 Hiromu: treat as false positive, get all quants |
| uncensored/BF16 | `audnai/penclaw-GLM-5.3-abliterated` | 1,506.7 | 291 | 完了 | 除外: iter |
| uncensored/FP16 | uncensored/BF16 から変換 | 1,506.7 | 291 | 完了 |  |
| uncensored/FP8 | `dealignai/GLM-5.3-UNCENSORED-FP8` | 755.7 | 295 | 完了 |  |

### GLM-5.4(計 4,181.0 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/BF16 | `zai-org/GLM-5.4-BF16` | 1,508.0 | 293 | 完了 | radar SUSPICIOUS chat template (tool_reference branch); same as GLM-5.3, Hiromu 2026-12-22: false positive |
| official/FP8 | `zai-org/GLM-5.4-FP8` | 757.0 | 153 | 完了 | radar SUSPICIOUS chat template (tool_reference branch); same as GLM-5.3, Hiromu 2026-12-22: false positive |
| official/main | `zai-org/GLM-5.4` | 780.3 | 293 | 完了 | radar SUSPICIOUS chat template (tool_reference branch); same as GLM-5.3, Hiromu 2026-12-22: false positive |
| uncensored/orcarouter/GGUF | `orcarouter/GLM-5.4-abliterated-GGUF` | 669.6 | 20 | 完了 | radar SUSPICIOUS chat template (tool_reference branch); Hiromu 2026-12-22: false positive |
| uncensored/orcarouter/NVFP4 | `orcarouter/GLM-5.4-abliterated-NVFP4` | 466.2 | 103 | 完了 | radar SUSPICIOUS chat template (tool_reference branch); Hiromu 2026-12-22: false positive |

### Inkling-2-Mini(計 841.0 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/BF16 | `thinkingmachines/Inkling-2-Mini` | 20.2 | 16 | 完了 |  |
| official/GGUF | `ggml-org/Inkling-2-Mini-GGUF` | 116.4 | 10 | 完了 |  |
| uncensored/huihui-ai/BF16 | `huihui-ai/Huihui-Inkling-2-Mini-abliterated` | 20.2 | 14 | 完了 |  |
| uncensored/huihui-ai/GGUF | `huihui-ai/Huihui-Inkling-2-Mini-abliterated-GGUF` | 290.9 | 26 | 完了 |  |
| uncensored/huihui-ai/GGUF-mradermacher | `mradermacher/Huihui-Inkling-2-Mini-abliterated-GGUF` | 1.0 | 4 | 完了 |  |
| uncensored/huihui-ai/GGUF-mradermacher-i1 | `mradermacher/Huihui-Inkling-2-Mini-abliterated-i1-GGUF` | 311.6 | 27 | 完了 |  |
| uncensored/orcarouter/BF16 | `orcarouter/Inkling-2-Mini-abliterated` | 53.5 | 16 | 完了 |  |
| uncensored/orcarouter/GGUF | `orcarouter/Inkling-2-Mini-abliterated-GGUF` | 27.4 | 6 | 完了 |  |

### Inkling-2-Small(計 1,016.3 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/BF16 | `thinkingmachines/Inkling-2-Small` | 393.5 | 44 | 完了 |  |
| official/MXFP8 | `thinkingmachines/Inkling-2-Small-MXFP8` | 622.8 | 62 | 完了 |  |

### Kimi-K3.1-Pro(計 1,561.4 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/main | `moonshotai/Kimi-K3.1-Pro` | 1,561.4 | 113 | 完了 |  |

### MiniMax-M3.1-Flash(計 1,819.2 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/GGUF-unsloth | `unsloth/MiniMax-M3.1-Flash-GGUF` | 1,453.9 | 48 | 完了 |  |
| official/main | `MiniMaxAI/MiniMax-M3.1-Flash` | 252.4 | 75 | 完了 |  |
| uncensored/orcarouter/GGUF | `orcarouter/MiniMax-M3.1-Flash-abliterated-GGUF` | 112.9 | 8 | 完了 |  |

### Qwen3.8-2.4T-A95B(計 24,897.6 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/4bit | `unsloth/Qwen3.8-2.4T-A95B-GGUF` | 12,616.7 | 315 | 完了 |  |
| official/BF16 | `Qwen/Qwen3.8-2.4T-A95B` | 4,892.4 | 225 | 完了 |  |
| official/FP16 | official/BF16 から変換 | 4,892.4 | 225 | 完了 |  |
| official/FP8 | `Qwen/Qwen3.8-2.4T-A95B-FP8` | 2,496.2 | 225 | 完了 |  |

### Qwen3.8-27B(計 1,653.6 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/4bit | `unsloth/Qwen3.8-27B-GGUF` | 480.4 | 35 | 完了 |  |
| official/BF16 | `Qwen/Qwen3.8-27B` | 55.6 | 33 | 完了 |  |
| official/FP16 | official/BF16 から変換 | 55.6 | 33 | 完了 |  |
| official/FP8 | `Qwen/Qwen3.8-27B-FP8` | 30.9 | 82 | 完了 |  |
| uncensored/4bit | `huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF` | 919.9 | 63 | 完了 |  |
| uncensored/BF16 | `huihui-ai/Huihui-Qwen3.8-27B-abliterated` | 55.6 | 33 | 完了 |  |
| uncensored/FP16 | uncensored/BF16 から変換 | 55.6 | 33 | 完了 |  |

### Qwen3.8-Flash-Next(計 12,390.8 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/BF16 | `Qwen/Qwen3.8-Flash-Next` | 360.0 | 145 | 完了 |  |
| official/FP8 | `Qwen/Qwen3.8-Flash-Next-FP8` | 185.6 | 145 | 完了 |  |
| official/GGUF | `ggml-org/Qwen3.8-Flash-Next-GGUF` | 493.3 | 20 | 完了 |  |
| uncensored/huihui-ai/BF16 | `huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated` | 360.0 | 145 | 完了 |  |
| uncensored/huihui-ai/GGUF | `huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-GGUF` | 894.1 | 32 | 完了 |  |
| uncensored/huihui-ai/GGUF-mradermacher | `mradermacher/Huihui-Qwen3.8-Flash-Next-abliterated-GGUF` | 1,308.6 | 30 | 完了 |  |
| uncensored/huihui-ai/GGUF-mradermacher-i1 | `mradermacher/Huihui-Qwen3.8-Flash-Next-abliterated-i1-GGUF` | 2,244.9 | 42 | 完了 |  |
| uncensored/huihui-ai/GGUF-v2 | `huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF` | 1,066.4 | 46 | 完了 |  |
| uncensored/orcarouter/BF16 | `orcarouter/Qwen3.8-Flash-Next-Uncensored` | 360.0 | 145 | 完了 |  |
| uncensored/orcarouter/FP8 | `orcarouter/Qwen3.8-Flash-Next-Uncensored-FP8` | 185.6 | 145 | 完了 |  |
| uncensored/orcarouter/GGUF | `orcarouter/Qwen3.8-Flash-Next-Uncensored-GGUF` | 1,932.0 | 57 | 完了 |  |
| uncensored/orcarouter/GGUF-mradermacher | `mradermacher/Qwen3.8-Flash-Next-Uncensored-GGUF` | 1,308.6 | 30 | 完了 |  |
| uncensored/orcarouter/GGUF-mradermacher-i1 | `mradermacher/Qwen3.8-Flash-Next-Uncensored-i1-GGUF` | 1,508.1 | 33 | 完了 |  |
| uncensored/orcarouter/NVFP4 | `orcarouter/Qwen3.8-Flash-Next-Uncensored-NVFP4` | 183.5 | 34 | 完了 |  |

### Qwen4-35B-A3B(計 3,481.7 GB)

| 区分 / 形式 | 取得元(Hugging Face) | サイズ GB | ファイル数 | 状態 | 備考 |
|---|---|---:|---:|---|---|
| official/BF16 | `Qwen/Qwen4-35B-A3B` | 113.7 | 56 | 完了 |  |
| official/FP8 | `Qwen/Qwen4-35B-A3B-FP8` | 60.2 | 56 | 完了 |  |
| official/GGUF | `ggml-org/Qwen4-35B-A3B-GGUF` | 410.2 | 28 | 完了 |  |
| uncensored/huihui-ai/BF16 | `huihui-ai/Huihui-Qwen4-35B-A3B-abliterated` | 136.5 | 60 | 完了 |  |
| uncensored/huihui-ai/GGUF | `huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF` | 1,260.9 | 74 | 完了 |  |
| uncensored/huihui-ai/GGUF-ZhStyle-MLFix-Merged-abliterated | `huihui-ai/Huihui-Qwen4-35B-A3B-ZhStyle-MLFix-Merged-abliterated-GGUF` | 211.8 | 10 | 完了 |  |
| uncensored/huihui-ai/GGUF-mradermacher | `mradermacher/Huihui-Qwen4-35B-A3B-abliterated-GGUF` | 413.0 | 16 | 完了 |  |
| uncensored/huihui-ai/GGUF-mradermacher-i1 | `mradermacher/Huihui-Qwen4-35B-A3B-abliterated-i1-GGUF` | 697.8 | 27 | 完了 |  |
| uncensored/orcarouter/BF16 | `orcarouter/Qwen4-35B-A3B-abliterated` | 113.7 | 56 | 完了 |  |
| uncensored/orcarouter/GGUF | `orcarouter/Qwen4-35B-A3B-abliterated-GGUF` | 64.0 | 6 | 完了 |  |

### 単体ファイル

| ファイル | サイズ | 備考 |
|---|---|---|
| `/workspace/models/LFM3-1.7B-Q4_K_M.gguf` | 1.1 GB | llama.cpp(CPU)動作確認済み |
