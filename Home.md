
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