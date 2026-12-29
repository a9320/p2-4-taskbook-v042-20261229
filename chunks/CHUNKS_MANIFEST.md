# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，12432 字节，SHA-256 `ded5f88384eca668a7771a646e0f99209de3117e9c983055c42575cecc48bba9`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 16576 个字符的 base64 串；`base64.b64decode(...)` 后应为 12432 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `207bd29ad4553912068e240494968d5bf191bf1c568dc2e10276e922196f4a93` | 6000 | `6500e71e72019bb286c5077e6cf470ee03b5972149c4464a037d2683383897aa` |
| `part02.txt` | 8000 | `3ee8ec9e988b801382cd0f1956bf787328d4c7f03e25a045bbd838313a801e81` | 6000 | `52f8635ddbc9589232d055fd570f7ef00dfe28340758b43ac04c929533b92a17` |
| `part03.txt` | 576 | `7b9c3bc82c8516a0eaeced4eff5aec82bd34de4e20b5f91df2a31fa1bf70bb73` | 432 | `d05ea7dd8836d5e8fbdf8f7fcdfd77b6f2680b69d2462ccce4aac513045dd487` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "207bd29ad4553912068e240494968d5bf191bf1c568dc2e10276e922196f4a93", "decoded_bytes": 6000, "decoded_sha256": "6500e71e72019bb286c5077e6cf470ee03b5972149c4464a037d2683383897aa"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "3ee8ec9e988b801382cd0f1956bf787328d4c7f03e25a045bbd838313a801e81", "decoded_bytes": 6000, "decoded_sha256": "52f8635ddbc9589232d055fd570f7ef00dfe28340758b43ac04c929533b92a17"}, {"part": "part03.txt", "chars": 576, "text_sha256": "7b9c3bc82c8516a0eaeced4eff5aec82bd34de4e20b5f91df2a31fa1bf70bb73", "decoded_bytes": 432, "decoded_sha256": "d05ea7dd8836d5e8fbdf8f7fcdfd77b6f2680b69d2462ccce4aac513045dd487"}]
```

