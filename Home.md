**MathML 本身就是 W3C 標準，目前主要是 MathML 3 與 MathML Core 的規範體系。**

MathJax 是一套成熟的 JavaScript 數學排版與轉換函式庫，支援 LaTeX 與 MathML 等數學格式，除了可以將 LaTeX 轉換成 MathML，也能處理 MathML 與 LaTeX 之間的轉換。 因此，如果系統需要在 LaTeX ⇄ MathML 之間進行轉換，MathJax 是相當成熟且常見的方案。

所以如果你的需求是：

「我要讓 LaTeX 與 MathML 互相轉換，有沒有公規函式庫？」

答案是：

有，MathJax 是非常成熟的選擇。

需要注意的是，LaTeX ⇄ MathML 可以高度保留數學結構與語意，但不保證還原原始 LaTeX 的寫法。例如不同的 LaTeX 語法可能代表完全相同的數學結構，轉成 MathML 後再轉回 LaTeX 時，產生的 LaTeX 可能不同，但數學意義與呈現結果可以相同。


***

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