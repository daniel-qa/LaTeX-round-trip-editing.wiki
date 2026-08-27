* 用 MathML 解析，再重新產生SVG

複雜公式：可能有差異

```
例如原本的 SVG 是：

      a
  ───────
    b + c

重新產生後，可能出現非常細微的：

       a
  ─────────
     b + c
```


或者某些 MathJax / LaTeX 特有功能：

```
\text{...}
\begin{...}
\color{...}
\require{...}
```
MathML 不一定能完整保存這些「原始 LaTeX 語法資訊」。

轉換時可能變成：

```
原始 LaTeX
   ↓
MathML
   ↓
資訊遺失
   ↓
重新產生 LaTeX
```

這時候就可能無法得到完全相同的語義或效果。
***

```
┌──────────────────────────────┐
│ mjx-container                │
│                              │
│   ┌──────────────────────┐   │
│   │ SVG                  │   │
│   │ 視覺顯示             │   │
│   └──────────────────────┘   │
│                              │
│   ┌──────────────────────┐   │
│   │ MathML               │   │
│   │ 數學結構             │   │
│   └──────────────────────┘   │
│                              │
└──────────────────────────────┘
```


***

| 名稱              | 用途                       |
| --------------- | ------------------------ |
| **kityformula** | 公式輸入 UI（讓使用者視覺化編輯 LaTeX） |
| **MathJax**     | LaTeX → SVG 渲染引擎         |
| **MathJS**      | 數學計算函式庫（本專案沒有用在公式渲染）     |


***

* **Math.js**

Math.js 本身主要是 MathJS expression → LaTeX，而不是 LaTeX → MathJS。


```
<mjx-container>
```


< mjx-container> 是 MathJax 產生出來的 DOM 元素。它不是瀏覽器原生 HTML 標籤，也不是 MathJS 的東西。

可以把它理解成：

```
MathJax 用來包住一個已經排版完成的數學公式的外層容器。
```


***

* **前端存放 LaTex 數據的方式**

```
<img
    src="..."
    data-latex="..."
>
```

***

* 保留原始表示法，渲染後仍然可以回到原始資料繼續編輯

處理流程

```
LaTeX Source
     ↓
   Render
     ↓
SVG / <img>
     ↓
   Click
     ↓
取得原始 LaTeX
     ↓
   Edit
     ↓
重新 Render
```