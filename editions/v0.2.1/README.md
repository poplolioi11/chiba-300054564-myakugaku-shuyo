# 《脈學輯要》三卷一冊（丹波元簡，寬政七年序，千葉大學附屬圖書館亥鼻分館，國書 300054564） / Myakugaku shūyō — A Compendium of Pulse Diagnosis by Taki Motoyasu (Preface dated 1795)

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25465224)

本版由 AI 參照原圖補校 7 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

丹波元簡（多紀元簡）的《脈學輯要》彙集歷代醫家對脈診的論述。千葉大學藏本三卷合為一冊，序署寬政七年（1795）。卷上總說，卷中按浮、洪、弦等脈名分條，卷下列婦人、小兒與怪脈。引文、出典和編者按語可以對讀，卷末萬笈堂書目則留下當時醫書出版與流通的線索。

一冊 72 幅均可定位原圖，提供逐欄本、漢文閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

Myakugaku shūyō brings together accounts of pulse diagnosis compiled by Taki Motoyasu (Tanba no Motoyasu). The Chiba University copy binds three parts in one volume and has a preface dated 1795. It moves from general discussions to named pulse qualities and sections on women, children and unusual pulses. Readers can compare quotations with editorial comments and study the medical books advertised in the appended publisher’s catalogue.

All 72 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.1** · [本版下載](https://github.com/poplolioi11/chiba-300054564-myakugaku-shuyo/releases/tag/v0.2.1) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054564) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054564/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054564-myakugaku-shuyo)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 第 003、004 幅為卷首及序，005 左及 006 右有目錄。卷上、卷中、卷下各自 006 左、023 左、059 左起。067 左起為萬笈堂藏版醫書目錄。
- 070 和 071 為同一開重攝，071 翻起書角。逐欄本保留兩幅，閱讀本略去 071。029 左二末及左三首的小字為跨欄書名「軒岐救正論」，逐欄本分記，閱讀本合讀。目錄中可識的合字如ヿ、𪜈保留原形，點下曲筆的ナリ展寫，疑似トキ的合字另標疑讀。

〖 〗為暫讀，□ 為未辨。逐欄本以〔 〕標小字與訓點，以｜隔雙行。閱讀本保留可辨的句讀及夾注，省去旁訓，不補現代標點。 共 1326 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。雙行小字按右、左順序合讀，與引用書名一樣，置圓括號內。細部請核對逐欄本及原圖。

The three parts start at 006 L, 023 L and 059 L. The catalogue of medical books starts at 067 L. Only the reading text and PDF omit the second photograph at 071.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 5739 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

校記中的 0.2.0-rc1 為未公開的中間稿。第 064 幅左一在首輪封存後另據原圖改判一處句點。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 47 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 47 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。逐欄本標示小字、旁訓和可辨句讀。另錄引用書名、雙行小注與書坊目錄。書眉和印記另見幅註。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The column text marks small print, glosses and visible punctuation. Quoted titles, interlinear notes and the appended catalogue are transcribed. Frame notes describe marginalia and seals.</p>

## Notes

<p>中醫笈成另有《脈學輯要》可讀電子稿。本資料按千葉藏本逐欄轉錄，保留可辨返點和卷末書目，未採該電子稿作底本。</p><p>A text of this work is also available in the Jicheng collection. This transcription is based on the Chiba copy and preserves its column divisions, visible reading marks and publisher’s list.</p><p>千葉大學藏 30251，國書書目題「脈学輯要」，卷首署「丹波元簡廉夫」。1795 是序年，不作本冊刊年。第 070、071 幅為同一開重攝，逐欄本保留兩幅，閱讀本略去第 071 幅。館方影像不隨附，僅供歷史研究。</p><p>Chiba University Library, Inohana Branch, 30251. Source DOI 10.20730/300054564. The date refers to the preface. The reading text omits the repeated photograph at frame 071. No source scans are distributed. For historical research.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《脈學輯要》三卷一冊（丹波元簡，寬政七年序，千葉大學附屬圖書館亥鼻分館，國書 300054564） / Myakugaku shūyō — A Compendium of Pulse Diagnosis by Taki Motoyasu (Preface dated 1795)*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300054564-myakugaku-shuyo/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054564-myakugaku-shuyo/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
