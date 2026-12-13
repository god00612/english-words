# 英文單字小考練習

靜態網頁（`index.html`）＋單字清單（`words.json`）。加新課只改 `words.json`，網頁不用動。

## 加一課

在 `words.json` 的 `sets` 裡加一筆（放最前面，按鈕就排第一個），再把 `default` 改成它的 `id`：

```json
{
  "id": "l2",
  "label": "12/21 單字",
  "sub": "Reach Higher 1A 第 2 課 · 12/21（週一）單字小考",
  "bestKey": "rh1a-l2-best",
  "note": "給家長：……",
  "words": [
    {"word": "apple", "zh": "蘋果", "emoji": "🍎", "blanks": "a__le"}
  ]
}
```

單字欄位：

- `word`：英文
- `zh`：中文意思（點了會念中文）
- `emoji`：圖示
- `blanks`：小考題目，`_` 是要填的字母；不寫就只出現在單字卡和拼字挑戰（單字卡會有虛線框）
- `tip`（選填）：中文小提示
- `plural`（選填）：複數，顯示在單字卡上
- `card`（選填）：寫 `false` 就不出現在單字卡

把幾課合起來複習：加一筆 `"combine": ["l2", "l1-b"]`，不用 `words`。

## 本機預覽

`words.json` 要用網址讀，直接雙擊 `index.html` 會讀不到。可以在資料夾裡跑 `python -m http.server`，再開 http://localhost:8000 。
