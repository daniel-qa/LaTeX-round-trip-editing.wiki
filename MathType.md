 * 1 . 簡介

**MathType 是一套專業的數學公式編輯軟體，可搭配 Microsoft Word 使用，製作分數、根號、積分、矩陣、向量及各種數學符號。**

* 2 . **特殊字型**
 
**MathType 使用 Symbol、MT Extra 等特殊字型呈現數學符號。部分符號使用非標準 Unicode 編碼，而是配置在一般英文字元的位置，例如 MT Extra 的 v 代表向量箭頭。**

* 3 . SVG 轉換問題與解決方式

Word 公式轉換成 SVG 時，若瀏覽器缺少對應字型，可能將特殊符號顯示成一般英文字母或錯誤符號。解決方式是在轉換程式中建立字型與字元對照表，將特殊字元轉換成正確的 Unicode 符號，確保公式在不同環境都能正確顯示。


* [**MT Extra**](https://www-archive.mozilla.org/projects/mathml/fonts/encoding/mtextra?utm_source=chatgpt.com)