# 方法 · Methods

本版依館方 IIIF 順序編號，涵蓋 1 冊、22 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。將與漢字同大的片假名與位置明確的合寫記法留在正文，附註、墨點、印章、疑讀及破損另記。書函與原封的照片保留定位。

對館方 22 幅影像執行本機古籍 OCR，共有 21 幅取得可對應來源的候選。未識出字的封底也逐圖目驗。混寫正文、細小墨跡、異體和疑讀以原圖為準。逐幅覆核手寫正文、欄側小字、墨點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 22 canvases were inspected against the source images with AI assistance. Local historical OCR produced candidate receipts for 21 canvases. The uninscribed back cover was also inspected. Image review established the readings and preserved mixed-script writing and uncertainties. Full-size katakana and identifiable written contractions remain in the main text. Small notes, ink marks, seals, and uncertain or damaged readings are given their own records. Binding images keep their source order. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00001224) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00001224/manifest.json)
