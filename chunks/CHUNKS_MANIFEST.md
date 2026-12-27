# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，15599 字节，SHA-256 `0ba4074405648041fe28655771463eae7cb8640d07349580d862bf256382f1a1`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 20800 个字符的 base64 串；`base64.b64decode(...)` 后应为 15599 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `54e8bfff1788ea96985f0359ed33ed00e8a16d0fe6cbf3e9ec791560308bf44b` | 6000 | `f749accb1d012f9823b18d0ad20af2e2941f2ab0b8dcab1c462034fb2fafa12a` |
| `part02.txt` | 8000 | `2d48d56f01941b3a8cdee907caf65d6efef0fb6d0e1ce9f62a22a125f2cb4aba` | 6000 | `18202fae9524d46c2821d82fa7e867dcc215fa342308d6e116902cc7f74b9d60` |
| `part03.txt` | 4800 | `52ec6c0e6051779343c358d1243f3487301c4a1faafbdb34c3f1820379b3acc4` | 3599 | `c2849047d6f4413d454cb71c2ec9f4d293254d5cb34872395742f9cb4a4dd148` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "54e8bfff1788ea96985f0359ed33ed00e8a16d0fe6cbf3e9ec791560308bf44b", "decoded_bytes": 6000, "decoded_sha256": "f749accb1d012f9823b18d0ad20af2e2941f2ab0b8dcab1c462034fb2fafa12a"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "2d48d56f01941b3a8cdee907caf65d6efef0fb6d0e1ce9f62a22a125f2cb4aba", "decoded_bytes": 6000, "decoded_sha256": "18202fae9524d46c2821d82fa7e867dcc215fa342308d6e116902cc7f74b9d60"}, {"part": "part03.txt", "chars": 4800, "text_sha256": "52ec6c0e6051779343c358d1243f3487301c4a1faafbdb34c3f1820379b3acc4", "decoded_bytes": 3599, "decoded_sha256": "c2849047d6f4413d454cb71c2ec9f4d293254d5cb34872395742f9cb4a4dd148"}]
```

