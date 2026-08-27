* **SVG 是「畫出來」，MathML 是「描述它是什麼」，LaTeX 是「原始怎麼寫」，MathJax 是「負責轉換」。**

***

如果你的唯一需求是「把公式顯示在畫面上」，那麼 SVG / HTML 就足夠了，不一定需要 MathML。

但 MathML 有其他用途，所以要看你的 Wiki 需求。

最簡單的情況
如果你的 Wiki 是：

```
LaTeX
  ↓
MathJax
  ↓
SVG
  ↓
瀏覽器顯示
```
那完全可以：

```
<mjx-container jax="SVG">
    <svg>...</svg>
</mjx-container>
```
使用者就能看到漂亮的公式。

MathML 並不是 SVG 顯示公式的必要條件。