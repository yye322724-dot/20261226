---
title: 程式設計與實習（一）：期末專案　教育電玩　作業筆記

---


# 程式設計與實習（一）：期末專案　教育電玩　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://yye322724-dot.github.io/20261226/
📦 **程式碼壓縮檔下載**：https://yye322724-dot.github.io/20261226/%E7%B9%B3%E4%BA%A4/%E6%95%99%E8%82%B2%E9%9B%BB%E7%8E%A9_20261226/%E6%95%99%E8%82%B2%E9%9B%BB%E7%8E%A9_20261226_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/yye322724-dot/20261226
:::

## 詢問AI_1

> 求助（三句話問題描述）｜結果：成功｜2026/12/20 01:49:39

:::success
```tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】要繳交作業，hack筆記
【目前的程式】（.course.json）
'''
{
  "courseId": "p5-ab",
  "week": "期末專案",
  "assignment": "教育電玩",
  "title": "程式設計與實習（一）：期末專案　教育電玩",
  "deadline": "2027-01-04",
  "repoName": "20261220",
  "scaffold": "partial",
  "requiredFiles": [
    "index.html",
    "data/questions.csv",
    "專案報告書.md"
  ],
  "requirements": [
    "做一款和教學有關的電動玩具網頁：用 three.js 做 3D，或用 p5.js 圖片精靈做 2D，二選一。",
    "說清楚給幾歲（哪個年級）的學生、學什麼內容；遊戲裡要有問答或測驗等學習活動，題目至少 10 題，放在 data/questions.csv。",
    "至少 3 個遊戲場景（例如開場、關卡、結局），場景之間要有轉換。",
    "要有劇本：開場故事、角色、過程中的台詞或提示文字，以及成功和失敗兩種結局。",
    "要有計分或獎懲回饋：答對、答錯要有不同的畫面和音效。",
    "電腦和手機都能玩，放上 GitHub Pages。",
    "參考內容①：設計一個動畫，角色有玩家、提問者 1、提問者 2、提問者 3。",
    "參考內容②：每個提問者有兩個題目；玩家接近提問者時，從題庫抽題顯示並詢問玩家。",
    "參考內容③：設計一個提示角色，玩家不知道答案時可以請它出來，提出提示說明，幫助玩家解決問題。",
    "完成「專案報告書.md」：教學對象、教學內容與學習目標、設計理念、玩法、場景、劇本、素材來源、AI 協作歷程、測試與反思。"
  ],
  "fields": {
    "role": {
      "hint": "要 AI 扮演誰？",
      "example": "你是熟悉＿＿（p5.js／three.js）的教育遊戲設計師，請用大一同學聽得懂的話說明你做了什麼"
    },
    "goal": {
      "hint": "這次要 AI 做出什麼？",
      "example": "做一款教「＿＿（科目、單元）」的電動玩具，給＿＿歲（＿年級）學生玩，玩家要＿＿（玩法一句話）"
    },
    "audience": {
      "hint": "誰會玩？用什麼裝置？",
      "example": "＿＿歲的學生，在＿＿（課堂／家裡）用＿＿（電腦／平板／手機）玩，一局大約＿＿分鐘"
    },
    "content": {
      "hint": "有哪些場景、角色、題目？",
      "example": "場景：①＿＿（開場）②＿＿（關卡）③＿＿（結局）；角色：玩家＿＿、提問者 1～3（＿＿造型）、提示小幫手＿＿；題目在 data/questions.csv（題目, 選項A～D, 答案, 提示），每位提問者從題庫抽 2 題"
    },
    "layout": {
      "hint": "每個場景的畫面怎麼排？",
      "example": "全螢幕；分數放左上角；題目框在畫面＿＿；手機直立時＿＿"
    },
    "interaction": {
      "hint": "玩家怎麼操作？發生什麼？",
      "example": "開場按「開始」進入＿＿；用＿＿移動；接近提問者時停下來，依序問 2 題；不知道答案時按「提示」，提示小幫手出現並說明＿＿；答對＿＿（畫面＋音效），答錯＿＿；＿＿題後進入結局：答對＿＿題以上是成功結局，否則是失敗結局，可以再玩一次"
    },
    "constraints": {
      "hint": "用什麼技術？哪些不能動？",
      "example": "只用 lib/ 裡的＿＿（p5.min.js 或 three.module.js），不要用 CDN；圖片音效放 assets/、用相對路徑；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解"
    },
    "acceptance": {
      "hint": "做完怎麼檢查？",
      "example": "當我打開網頁，應該看到開場故事和「開始」按鈕\n當我接近提問者 1，應該看到題目出現，答完第 1 題接著問第 2 題\n當我按「提示」，應該看到提示小幫手出現並說明這一題\n當我答對，應該看到＿＿並聽到＿＿\n當我玩完＿＿題，應該看到成功或失敗的結局\n當我用 F12 切換成手機模式，應該可以操作"
    }
  },
  "acceptance": [],
  "checklist": [
    "GitHub 網址",
    "完整的程式碼壓縮檔",
    "HackMD 網址（遊戲功能介紹、操作過程、問 AI 過程）",
    "md 壓縮檔",
    "專案報告書.md 每一節都寫完（含劇本和至少 3 個場景）",
    "題庫至少 10 題",
    "答對、答錯有不同畫面和音效",
    "有成功和失敗兩種結局",
    "GitHub Pages 網址打得開，電腦和手機都能玩",
    "素材來源都寫進報告書",
    "至少 2 位試玩者的回饋寫進報告書"
  ]
}
'''

【回覆方式】
請先用白話說明可能的原因，再修正；提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明問題出在哪裡、你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**data/questions.csv**
```csv
id,question,optionA,optionB,optionC,optionD,answer,hint,category,type,explanation
1,"學校要開一門程式課，教師最先應蒐集哪些資料？","學習者背景、需求與現有能力","最後成績的排名","未來校園廣告版面","參賽者的服裝尺寸",A,"先確認學習者和學習需求。",Analysis,choice,"Analysis 階段要了解學習者需求、起點能力與教學限制。"
2,"哪一項最能代表需求分析的產出？","完整的需求與限制清單","正式上線後的成績表","已印好的測驗卷答案","課程結束後的合影",A,"需求分析先產生判斷依據。",Analysis,choice,"需求與限制清單是分析階段用來決定教學方向的重要產出。"
3,"團隊發現學習者已懂大部分內容，這項發現應影響什麼？","調整教學目標與內容深度","直接取消評鑑階段","只更換背景配色","永久使用同一份教材",A,"先備知識會影響內容範圍。",Analysis,choice,"了解學習者已有的知識，可以避免重複教學並調整目標與深度。"
4,"課程內容偏抽象，學習者喜歡動手操作，分析階段應優先考慮什麼？","內容呈現方式與適合的媒體","只挑選最昂貴的設備","忽略學習者偏好","先設計結業證書",A,"媒體與呈現方式要配合需求。",Analysis,choice,"分析階段應把學習者特徵、內容性質和媒體需求一起納入規劃。"
5,"某部門希望縮短新人上線時間，分析階段應先確認什麼？","目前流程、關鍵問題與理想工作結果","員工姓名順序","辦公室椅子的顏色","部門聚餐時間",A,"先釐清現況與效能落差。",Analysis,choice,"上線時間差距需要透過流程、問題與期望成效等分析來界定。"
6,"分析階段完成後，團隊最應先確定哪一項？","需達成的學習目標與內容範圍","正式營運後的營收","教材印刷廠商名稱","課後社群貼文日期",A,"分析會把需求轉成明確規劃基礎。",Analysis,choice,"需求、限制與學習者起點會引導後續目標和內容範圍。"
7,"請配對三個設計階段決策：學習目標、評量方式、學習活動。","目標=要達成什麼、評量=如何證明、活動=如何學習","目標=配色、評量=廣告、活動=印刷","目標=設備、評量=座位、活動=用餐","目標=場地、評量=人數、活動=裝潢",A,"設計決策要對應教學目的與證據。",Design,matching,"學習目標界定成效，評量蒐集證據，學習活動安排學習歷程。"
8,"課程要讓學習者在真實情境做決策，設計時最適合加入哪種活動？","情境模擬與角色任務","只朗讀章節","只背誦產品規格","只觀看無互動長片",A,"活動應讓學習者實際應用知識。",Design,choice,"情境模擬能讓學習者練習判斷，符合應用型學習目標。"
9,"下列何者最能說明良好的評量對齊？","評量題目直接檢核學習目標所描述的能力","評量只計算參與人數","評量只測驗讀取速度","評量完全不參考目標",A,"評量要和目標連結。",Design,choice,"對齊性要求評量能直接驗證學習目標所要求的知識或能力。"
10,"設計一堂分組課程時，先後安排「講解概念→示範→分組實作」，這是什麼工作？","規劃學習序列與活動","製作正式影片","大規模上線","課後成本結算",A,"活動順序也是設計藍圖的一部分。",Design,choice,"學習序列決定內容、示範與練習的順序，以支持漸進學習。"
11,"設計階段需要選擇教學策略，最適合的依據是什麼？","目標、學習者特徵與內容性質","只看裝潢預算","只看講師髮型","只看螢幕尺寸",A,"策略應由教學需求決定。",Design,choice,"教學策略應根據目標、學習者特徵、內容難度與情境選擇。"
12,"課程規劃完成後進行「藍圖審查」，目的在於什麼？","確認目標、活動、評量彼此一致","直接發送給所有學生","刪除所有回饋機制","只確認色彩主題",A,"藍圖審查可及早發現設計不一致。",Design,choice,"設計審查能確認目標、活動、評量與學習支援是否對齊且可行。"
13,"團隊把設計藍圖製作成互動簡報與練習檔，這屬於哪一階段？","Development 發展","Analysis 分析","Implementation 實施","Evaluation 評鑑",A,"製作教材與工具屬於發展。",Development,choice,"Development 會依設計藍圖開發教材、媒體與評量工具。"
14,"教材製作後只找同事看一眼，不進行試用；依最佳做法應先做什麼？","小規模試用並蒐集錯誤與操作回饋","直接公開所有課程","取消評量工具","移除所有提示",A,"發展階段需要內容測試與修正。",Development,choice,"小規模試用能及早發現操作、內容與理解上的問題，再進行修正。"
15,"開發評量工具時，題目應與哪一項同時對照檢查？","學習目標與完成表現","廣告曝光次數","座位排列","講師休息時間",A,"評量工具需要對齊目標。",Development,choice,"題目應能測量設計階段指定的能力，而不是偏離目標。"
16,"團隊發現教材按鈕位置容易誤觸，最適合的處置是什麼？","調整介面並重新試用","跳過發展階段直接上線","只修改課程標題","等課程結束再處理",A,"介面問題應在發展中修正。",Development,choice,"介面可用性問題屬於內容與工具測試範圍，應修正後再次驗證。"
17,"教材與評量工具開發完成後，還應準備什麼以支持實施？","操作指南、技術支援與進度安排","只有課程網址","只有最終成績表","只有裝飾海報",A,"實施需要支援資源。",Development,choice,"發展階段也應備妥操作指南、支援流程與檔案，以便順利實施。"
18,"版本管理與修改紀錄在教材開發中主要能降低什麼風險？","多人修改造成內容衝突或遺失","學習者答對太多","課程太容易購買房產","棋盤無法旋轉",A,"版本管理讓修改可追蹤與回復。",Development,choice,"版本紀錄能協助團隊追蹤修訂、比較差異並在需要時回復舊版。"
19,"課程正式開始、講師向學員解說並監控進度，屬於哪一階段？","Implementation 實施","Analysis 分析","Design 設計","Evaluation 評鑑",A,"正式執行教學計畫就是實施。",Implementation,choice,"Implementation 包含部署課程、提供支持、執行活動並監控進程。"
20,"實施中有學員因設備差異無法操作，講師應先做什麼？","提供替代方案並記錄問題","立即刪除所有練習","改寫所有學習目標","停止蒐集回饋",A,"現場支持與問題紀錄能維持學習進度。",Implementation,choice,"實施階段應即時提供支援並記錄問題，以調整支援方式或後續修正。"
21,"課程進行到一半發現部分學員進度落後，適合採取什麼做法？","提供補充示範或額外練習","直接判定全部學員不及格","忽略學習差異","取消剩餘內容",A,"實施要依學習進度提供支持。",Implementation,choice,"補充示範、練習或差異化支援可協助落後學員跟上。"
22,"實施階段應蒐集哪些資料以支持後續評鑑？","學習者表現、操作紀錄與回饋","只蒐集姓名拼音","只蒐集裝潢照片","只蒐集室外溫度",A,"實施資料是評鑑的重要來源。",Implementation,choice,"成績、觀察、操作紀錄與回饋可以在評鑑階段判斷課程成效。"
23,"講師在上課中依現場問題暫停並補充說明，這代表什麼？","實施中可監控並調整支持方式","已進入最終結案且不再上課","已經完成所有評鑑","課程已不需學習目標",A,"實施階段允許彈性調整。",Implementation,choice,"監控現場並調整支持可讓課程更符合學習者實際需要。"
24,"課程部署到多班時，團隊應如何維持一致性？","使用相同流程並記錄必要的情境調整","每班完全自由改動且不記錄","只放課程網址不提供指引","只要求學生自行摸索",A,"一致性與彈性需要同步管理。",Implementation,choice,"標準流程可維持品質，情境調整則應記錄並分析其成效。"
25,"課程結束後比較學習前後表現，主要屬於哪一階段？","Evaluation 評鑑","Analysis 分析","Design 設計","Implementation 實施",A,"評鑑檢查目標達成與課程成效。",Evaluation,choice,"Evaluation 會蒐集結果並判斷課程是否達成學習目標。"
26,"評鑑不只看成績，還應檢查哪些面向？","教學策略、科技、學習支援與後續效果","只看課程海報亮不亮","只看講師穿什麼","只看場地離地鐵多近",A,"評鑑應從策略與效果多面向檢核。",Evaluation,choice,"完整評鑑會檢查目標達成、活動有效性、科技支援與長期效果。"
27,"課後滿意度高，但學習者仍無法完成實作，應如何解讀？","滿意度不能取代能力成效證據","課程一定完全成功","只需再辦一次聚餐","應取消實作目標",A,"正面回饋不代表能力已提升。",Evaluation,choice,"評鑑需區分满意度與學習成效，實作表現更能證明能力是否建立。"
28,"評鑑發現教材操作太複雜，下一輪課程應如何處理？","回到設計或發展階段簡化流程並再測試","只刪除所有學習者回饋","永久保持原流程","只修改結業證書",A,"評鑑結果應形成下一輪改進。",Evaluation,choice,"評鑑是循環回饋：操作問題應回到設計與發展修正，再重新測試。"
29,"哪項資料最適合用來檢查長期學習轉移？","課後實務表現或一段時間後的應用結果","只看開課當天簽到數","只看教材封面點擊數","只看課堂秒數",A,"轉移能力需看課後實際應用。",Evaluation,choice,"學習轉移應在一段時間後觀察學習者是否能把知識用於實務情境。"
30,"評鑑完成後團隊決定簡化練習並更新教材，這個決策最符合哪個原則？","以證據優化下一輪教學設計","只增加課程價格","避免任何版本更新","完全取消學習目標",A,"評鑑應讓下一輪更有效。",Evaluation,choice,"ADDIE 是循環模型，評鑑證據應回饋設計與發展以持續優化。"
31,"ADDIE 的分析階段最主要要找出什麼？","學習者目前表現與預期目標之間的差距","教材完成後的美術風格","課程結束後的滿意度排名","教師使用的電腦品牌",A,"先比較現在會什麼與最後需要學會什麼。",Analysis,choice,"分析階段會確認學習需求、學習者現況與預期成果之間的差距。"
32,"老師準備設計線上課程，先調查學生是否有平板及網路是否穩定。這屬於哪個階段？","設計（Design）","發展（Develop）","評鑑（Evaluate）","分析（Analysis）",D,"這些資料是在確認學習環境與可用資源。",Analysis,scenario,"調查設備與網路條件屬於分析學習情境與環境。"
33,"了解學生的先備知識，最主要有什麼用途？","取代所有課程評量","決定學校行政制度","判斷教學內容應從哪個程度開始","直接決定課程最後成績",C,"先知道學生已經會什麼，才能安排合適的起點。",Analysis,choice,"先備知識有助於設定適切的教學起點與內容深度。"
34,"教學設計者訪談教師、觀察課堂並查看學生作業，藉此了解常見錯誤。這些做法屬於哪個階段？","評鑑（Evaluate）","分析（Analysis）","設計（Design）","實施（Implement）",B,"他正在蒐集資料，了解問題發生的原因。",Analysis,scenario,"訪談、觀察與檢視作品是分析學習需求的資料蒐集方式。"
35,"如果學生學不好某項技能，分析階段應先做什麼？","確認原因是否來自知識不足、練習不足或環境限制","立刻增加動畫和特效","直接把課程時間加倍","先決定期末成績",A,"不要急著選教學方法，先釐清問題原因。",Analysis,choice,"分析階段要釐清學習問題與可能成因。"
36,"一個清楚的學習目標最適合包含哪一項描述？","教師希望課程看起來很有趣","教材使用了多少種顏色","課程播放了幾段影片","學生完成課程後能做出的具體表現",D,"目標應讓人看得出學生學會了什麼。",Design,choice,"學習目標應描述可觀察或可評量的學習表現。"
37,"老師設定目標為學生能辨認 ADDIE 五個階段，並設計配對測驗確認是否達成。這展現哪項原則？","先做完動畫再決定目標","只要學生喜歡就不需要評量","學習目標、活動與評量互相對齊","教材越多越能提升學習",C,"檢查目標與測驗是不是在確認同一項能力。",Design,scenario,"評量應對應學習目標，才能判斷目標是否達成。"
38,"設計學習活動時，通常應如何安排內容順序？","只依教材頁數安排","依先備知識與概念難度，由基礎逐步到進階","完全隨機安排","先教最難的內容且不提供準備",B,"考慮學生需要先理解哪些基礎概念。",Design,choice,"依先備知識與難度安排順序，有助於逐步建立理解。"
39,"教學設計者在設計階段決定用前測、練習題和後測檢查學習成效。這是在規劃什麼？","評量方式","角色模型","網頁載入速度","課程宣傳標語",A,"這些工具用來確認學生學習前後的表現。",Design,choice,"評量方式與評量時機應在設計階段先行規劃。"
40,"設計者依照學生年齡、學習目標與使用設備，決定以短影片搭配互動練習呈現內容。這屬於哪個階段？","發展（Develop）","實施（Implement）","評鑑（Evaluate）","設計（Design）",D,"他正在決定教材呈現方式與學習活動。",Design,scenario,"選擇合適的教學媒體與活動形式屬於設計階段。"
41,"發展階段製作教材時，哪一種做法最適合？","等到課程結束才開始製作教材","只確認封面顏色，不檢查內容","先製作可試用的教材版本，再依檢查結果修正","不看設計規劃，直接完成全部內容",C,"可以先做出原型，檢查後再完善。",Development,choice,"發展階段會依設計規劃製作教材，並透過測試與修正改善品質。"
42,"互動教材完成初版後，設計者邀請幾位學生操作，觀察他們是否看得懂指示。這是哪個階段？","評鑑（Evaluate）","發展（Develop）","分析（Analysis）","實施（Implement）",B,"教材仍在製作與試用修正的過程中。",Development,scenario,"在教材開發期間進行原型試用與修正，屬於發展階段。"
43,"下列哪一項最適合在發展階段完成？","製作學生教材、教師指引與教學資源","正式招收學生並開始授課","確認學生最初的學習需求","統計整學期的最終成績",A,"這個階段會把規劃內容實際做成可使用的材料。",Development,choice,"發展階段會產出教材、教學資源及相關支持材料。"
44,"教材審查時發現按鈕文字不清楚，設計者修改標示並重新測試操作流程。這個修正最可能發生在哪個階段？","分析（Analysis）","實施（Implement）","課程結束後的總結","發展（Develop）",D,"教材還在檢查和調整，尚未正式使用。",Development,scenario,"開發過程中依審查與測試結果修改教材，屬於發展階段。"
45,"線上課程正式開放後，教師向學生說明登入方式、課程進度、作業繳交與求助管道。這屬於哪個階段？","設計（Design）","發展（Develop）","實施（Implement）","分析（Analysis）",C,"課程已經正式提供學習者使用。",Implementation,scenario,"正式執行課程並協助學生開始使用，屬於實施階段。"
46,"課程實施期間學生無法登入平台，教師協助排除問題並提供替代教材。這是哪個階段的工作？","評鑑（Evaluate）","實施（Implement）","設計（Design）","分析（Analysis）",B,"問題發生在課程進行中，教師正在提供即時支持。",Implementation,choice,"實施階段包含執行教學與提供學習者所需的支持。"
47,"課程正式上線前，確認學生帳號已建立、教材連結能開啟，教師也知道如何操作平台。最符合哪個階段？","實施（Implement）","評鑑（Evaluate）","分析（Analysis）","設計（Design）",A,"這是在確保課程能順利開始執行。",Implementation,choice,"課程部署與使用準備是實施階段的重要工作。"
48,"課程結束後，設計者比較前後測結果、分析學生作品並整理回饋，判斷課程是否有效。這是哪個階段？","發展（Develop）","設計（Design）","實施（Implement）","評鑑（Evaluate）",D,"他正在根據學習結果判斷課程成效。",Evaluation,scenario,"評鑑階段會蒐集證據，檢查學習目標與教學方案的成效。"
49,"形成性評鑑 Formative Evaluation 最主要的目的為何？","取代所有學習活動","只用來比較教師的教學速度","在設計或開發過程中及早發現問題並改善","只在課程結束後頒發成績",C,"形成性評鑑重點在於過程中持續修正。",Evaluation,choice,"形成性評鑑會在教學方案發展或執行過程中提供改善依據。"
50,"課程評鑑發現學生在某一單元普遍遇到困難，團隊回頭重新分析需求、修改目標與教材，再安排下一次教學。這說明 ADDIE 的哪個特性？","發展階段完成後就不能再改變","各階段可以依評鑑結果持續修正，形成循環","五個階段只能做一次，不能回頭","評鑑只用來決定學生排名",B,"評鑑結果可以成為下一輪分析與設計的依據。",Evaluation,scenario,"ADDIE 是可依回饋反覆調整的系統化流程。"
```
:::
:::info
**index.html**
```html=
<!doctype html>
<html lang="zh-Hant">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="theme-color" content="#f2f0ec">
  <title>ADDIE 星光地產戰｜教學設計大冒險</title>
  <style>
    /* 全域設定：讓遊戲畫面填滿瀏覽器，並使用容易閱讀的繁體中文字體。 */
    :root {
      color-scheme: light;
      font-family: "Noto Sans TC", "Microsoft JhengHei", system-ui, sans-serif;
      color: #526b7a;
      background: #dcedf3;
      font-synthesis: none;
      text-rendering: optimizeLegibility;
      -webkit-font-smoothing: antialiased;
      --ink: #526b7a;
      --blue: #8fc9e2;
      --blue-dark: #6eafcf;
      --cream: #fff9ed;
      --pink: #efbfd1;
      --shadow: 0 16px 42px rgba(75, 103, 122, .20);
    }

    /* 基礎版面：three.js 畫布在底層，HTML 介面疊在上層。 */
    * { box-sizing: border-box; }
    html, body { width: 100%; height: 100%; margin: 0; overflow: hidden; }
    body { min-width: 320px; }
    button { font: inherit; }
    #game {
      position: relative;
      width: 100%;
      height: 100%;
      min-height: 100svh;
      overflow: hidden;
      isolation: isolate;
      background: linear-gradient(145deg, #dceef4, #f8e9df 58%, #d7ead8);
    }
    #world {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
      touch-action: none;
    }
    .hidden { display: none !important; }

    /* 共用按鈕：提供清楚的觸控大小與鍵盤焦點提示。 */
    .button {
      min-height: 44px;
      border: 0;
      border-radius: 14px;
      padding: 10px 16px;
      color: var(--ink);
      background: #fff;
      box-shadow: 0 5px 14px rgba(39, 72, 90, .14);
      font-weight: 800;
      cursor: pointer;
      transition: transform .16s ease, box-shadow .16s ease, background .16s ease;
    }
    .button:hover { transform: translateY(-2px); box-shadow: 0 8px 18px rgba(39, 72, 90, .2); }
    .button:active { transform: translateY(1px) scale(.98); }
    .button:focus-visible, #character-select:focus-visible {
      outline: 3px solid #e8d9b8;
      outline-offset: 3px;
    }
    .button-primary {
      color: #fff;
      background: linear-gradient(135deg, #afd8e6, #91bfd0);
      color: #435e6b;
    }
    .button-soft { background: rgba(255,255,255,.9); }

    /* 開場與結局：用卡片把故事、角色選擇和下一步放在一起。 */
    .screen {
      position: absolute;
      z-index: 5;
      inset: 0;
      display: grid;
      place-items: center;
      padding: 22px;
      overflow: auto;
      background: rgba(239, 241, 237, .48);
      backdrop-filter: blur(2px);
    }
    .story-card {
      width: min(590px, 100%);
      padding: clamp(22px, 4vw, 38px);
      border: 1px solid rgba(255,255,255,.86);
      border-radius: 28px;
      background: rgba(255, 250, 243, .97);
      box-shadow: var(--shadow);
      text-align: center;
    }
    .eyebrow {
      margin: 0 0 8px;
      color: #83adbd;
      font-size: .82rem;
      font-weight: 900;
      letter-spacing: .16em;
    }
    h1, h2, p { margin-top: 0; }
    .story-card h1 { margin-bottom: 10px; font-size: clamp(1.7rem, 5vw, 2.7rem); line-height: 1.15; }
    .story-copy { max-width: 45ch; margin: 0 auto 20px; color: #526573; line-height: 1.75; }
    .start-note { min-height: 1.4em; margin: 14px 0 0; color: #7a5a35; font-size: .9rem; }
    .character-select-row { display: grid; justify-items: center; gap: 8px; margin: 20px 0; font-weight: 850; }
    #character-select {
      width: min(280px, 100%);
      min-height: 48px;
      border: 1px solid #d5e0e6;
      border-radius: 12px;
      padding: 8px 12px;
      color: var(--ink);
      background: #fff;
      font: inherit;
    }

    .mode-select-row { display: grid; justify-items: center; gap: 8px; margin: 16px 0 12px; font-weight: 850; }
    .mode-select-row select, .character-pick select {
      width: 100%; min-height: 46px; border: 1px solid #d5e0e6; border-radius: 12px;
      padding: 8px 12px; color: var(--ink); background: #fff; font: inherit;
    }
    #mode-select { width: min(390px, 100%); }
    .character-select-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin: 12px 0 16px; }
    .character-pick { display: grid; gap: 7px; text-align: left; font-weight: 850; }
    .character-pick.is-computer { opacity: .62; }
    .start-rules { display: grid; grid-template-columns: 1fr 1fr; gap: 7px; margin: 0 auto 18px; text-align: left; color: #536b78; font-size: .83rem; font-weight: 750; }
    .start-rules span { padding: 7px 9px; border-radius: 10px; background: #f0f4ef; }
    @media (max-width: 460px) { .character-select-grid, .start-rules { grid-template-columns: 1fr; } }
    .hud-main { display: grid; gap: 7px; max-width: 400px; }
    .duel-scoreboard { display: grid; grid-template-columns: 1fr 1fr; gap: 7px; }
    .player-summary { padding: 8px 10px; border: 2px solid rgba(169,210,226,.55); border-radius: 12px; background: rgba(237,246,248,.98); color: #58717d; font-size: .76rem; font-weight: 900; white-space: nowrap; box-shadow: 0 5px 15px rgba(39,72,90,.11); }
    .player-summary.is-player-two { border-color: rgba(232,203,214,.62); background: rgba(250,241,242,.96); color: #806975; }
    .player-summary.is-active { outline: 3px solid #e7d6ad; outline-offset: 1px; }

    /* 單人遊戲狀態列：星星、答對數、回合和位置固定在左上角。 */
    #hud {
      position: absolute;
      z-index: 3;
      inset: max(14px, env(safe-area-inset-top)) 16px auto;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
      width: auto;
      pointer-events: none;
    }
    .hud-card, .hud-actions { pointer-events: auto; }
    .hud-card {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      padding: 11px 16px;
      border: 1px solid rgba(255,255,255,.8);
      border-radius: 16px;
      background: rgba(255, 250, 243, .94);
      box-shadow: 0 8px 24px rgba(39,72,90,.13);
      font-weight: 850;
    }
    .hud-stat { white-space: nowrap; }
    .hud-stat small { display: block; color: #71818b; font-size: .68rem; font-weight: 700; }
    .hud-actions { display: flex; gap: 8px; }
    .hud-actions .button { min-height: 42px; padding: 8px 12px; }
    #rule-card {
      position: absolute;
      z-index: 3;
      top: max(14px, env(safe-area-inset-top));
      left: 50%;
      width: min(340px, calc(100vw - 460px));
      padding: 10px 14px;
      border: 1px solid rgba(224, 211, 177, .82);
      border-radius: 13px;
      color: #695b46;
      background: rgba(255, 249, 237, .96);
      box-shadow: 0 7px 20px rgba(103, 78, 35, .14);
      font-size: .82rem;
      font-weight: 800;
      line-height: 1.4;
      text-align: center;
      pointer-events: none;
      transform: translateX(-50%);
    }
    #rule-card strong { color: #9a8050; }
    #inventory-panel {
      --inventory-width: 274px;
      position: fixed; z-index: 14; top: 50%; right: 12px; transform: translateY(-50%);
      box-sizing: border-box; width: min(var(--inventory-width), calc(100vw - 68px)); max-width: calc(100vw - 68px);
      max-height: min(68svh, 560px); overflow-x: hidden; overflow-y: auto;
      overflow-wrap: anywhere; padding: 13px; border: 1px solid rgba(255,255,255,.94); border-radius: 20px;
      background: rgba(255,249,237,.98); box-shadow: 0 16px 38px rgba(53,83,103,.24);
      backdrop-filter: blur(12px);
    }
    #inventory-toggle {
      position: fixed; z-index: 16; top: 50%; right: 14px; transform: translateY(-50%);
      width: 48px; min-width: 48px; min-height: 48px; padding: 6px; border: 1px solid rgba(255,255,255,.95);
      border-radius: 16px; color: #526b7a; background: #fff9ed;
      box-shadow: 0 8px 22px rgba(53,83,103,.2); font-size: 1.28rem; font-weight: 900; cursor: pointer;
    }
    #inventory-toggle[aria-expanded="true"] { right: calc(min(274px, 100vw - 68px) + 24px); }
    #inventory-toggle:hover { transform: translateY(calc(-50% - 1px)); background: #fff; }
    #inventory-toggle:focus-visible { outline: 3px solid #8fc9e2; outline-offset: 3px; }
    #inventory-title { margin: 0 0 7px; font-size: .82rem; font-weight: 900; }
    #inventory-list { display: grid; gap: 7px; }
    .inventory-card {
      display: grid;
      grid-template-columns: minmax(0, 1fr) auto;
      align-items: start;
      gap: 5px 8px;
      width: 100%;
      max-width: 100%;
      min-width: 0;
      box-sizing: border-box;
      border: 1px solid #dce5e9;
      border-radius: 11px;
      padding: 7px 8px;
      color: var(--ink);
      background: #fff;
      font: inherit;
      text-align: left;
      white-space: normal;
      overflow-wrap: anywhere;
    }
    button.inventory-card { cursor: pointer; }
    button.inventory-card:disabled { cursor: not-allowed; }
    button.inventory-card:not(:disabled):hover { border-color: #b5d6df; background: #f2f8f8; }
    .inventory-card.has-items { border-color: #e0cc91; background: #fffdf6; }
    .inventory-card.is-empty { border-color: #e0e3e1; color: #75818a; background: #f1f2ef; filter: saturate(.48); opacity: .8; }
    .inventory-card:disabled:not(.is-empty) { cursor: not-allowed; }
    .inventory-heading { display: flex; align-items: center; flex-wrap: wrap; gap: 4px 6px; min-width: 0; }
    .inventory-badge { flex: 0 0 auto; border-radius: 7px; padding: 3px 5px; background: #e7f2f7; color: #285d78; font-size: .7rem; font-weight: 900; white-space: nowrap; }
    .inventory-badge-hint { background: #fff2cc; color: #795b18; }
    .inventory-badge-eliminate { background: #fbe2db; color: #8c483a; }
    .inventory-badge-protection { background: #e2f1e7; color: #35684b; }
    .inventory-icon { flex: 0 0 auto; font-size: 1rem; line-height: 1.2; }
    .inventory-name { min-width: 0; font-size: .78rem; line-height: 1.25; overflow-wrap: anywhere; }
    .inventory-count { justify-self: end; align-self: start; color: #4e6470; font-size: .76rem; white-space: nowrap; }
    .inventory-usage { grid-column: 1 / -1; color: #536871; font-size: .7rem; line-height: 1.38; overflow-wrap: anywhere; }
    #inventory-note { margin: 7px 0 0; color: #66808d; font-size: .66rem; line-height: 1.4; overflow-wrap: anywhere; }
    #hint-button:disabled { opacity: .58; cursor: not-allowed; transform: none; }
    #dice-button {
      position: fixed;
      z-index: 18;
      left: 50%; right: auto; bottom: max(24px, env(safe-area-inset-bottom));
      min-width: 190px; min-height: 60px; padding: 12px 22px;
      border: 2px solid rgba(255,255,255,.95); border-radius: 22px;
      color: #36586d;
      background: linear-gradient(135deg, #b8e4f5 0%, #9bd5ec 52%, #f8d9e5 100%);
      font-size: 1.08rem; font-weight: 950;
      box-shadow: 0 12px 28px rgba(56,105,132,.28), inset 0 2px 0 rgba(255,255,255,.75);
      transform: translateX(-50%); cursor: pointer; pointer-events: auto;
    }
    #dice-button:hover { transform: translate(-50%, -3px); }
    #dice-button:active { transform: translate(-50%, 1px) scale(.98); }
    #dice-button:disabled { opacity: .62; cursor: wait; transform: translateX(-50%); }

    /* 題目卡：把問題和選項放在畫面下方，不擋住棋盤的主要區域。 */
    #question-panel {
      position: absolute;
      z-index: 4;
      left: 50%;
      bottom: max(18px, env(safe-area-inset-bottom));
      width: min(680px, calc(100% - 340px));
      max-height: min(54vh, 500px);
      overflow: auto;
      padding: 18px 20px 16px;
      border: 1px solid rgba(255,255,255,.92);
      border-radius: 22px;
      background: rgba(255,250,243,.97);
      box-shadow: var(--shadow);
      transform: translateX(-50%);
    }
    .question-top { display: flex; justify-content: space-between; gap: 12px; color: #66808d; font-size: .82rem; font-weight: 800; }
    #question-text { margin: 9px 0 13px; font-size: clamp(1rem, 2.1vw, 1.22rem); line-height: 1.5; }
    #option-list { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    #challenge-area { display: grid; gap: 8px; }
    .challenge-row { display: grid; grid-template-columns: minmax(100px, 1fr) minmax(110px, 1fr); gap: 8px; align-items: center; }
    .challenge-row select { min-height: 40px; border: 1px solid #dce5e9; border-radius: 10px; padding: 6px 8px; color: var(--ink); background: #fff; font: inherit; }
    #challenge-submit { justify-self: start; }
    .option-button {
      min-height: 48px;
      padding: 9px 12px;
      border: 1px solid #dce5e9;
      border-radius: 12px;
      background: #fff;
      color: var(--ink);
      text-align: left;
      line-height: 1.4;
      cursor: pointer;
    }
    .option-button:hover:not(:disabled) { border-color: #b5d6df; background: #f2f8f8; }
    .option-button:disabled { cursor: default; opacity: .85; }
    .option-button.is-correct { border-color: #b8d7c2; background: #edf5ef; }
    .option-button.is-wrong { border-color: #e2c6bf; background: #f8efed; }
    .question-footer { display: flex; align-items: center; gap: 10px; margin-top: 12px; }
    #hint-button { min-height: 38px; padding: 7px 12px; font-size: .9rem; }
    #hint-message { flex: 1; margin: 0; color: #8a6534; font-size: .88rem; line-height: 1.45; }
    #answer-feedback { min-height: 1.35em; margin: 9px 0 0; font-size: .92rem; font-weight: 800; line-height: 1.5; }

    /* 提示和狀態訊息：短暫顯示事件結果，並以動畫吸引玩家注意。 */
    #toast {
      position: absolute;
      z-index: 6;
      top: 88px;
      left: 50%;
      max-width: min(90vw, 530px);
      padding: 11px 18px;
      border-radius: 999px;
      color: #fff;
      background: rgba(36, 76, 97, .91);
      box-shadow: 0 8px 20px rgba(23,56,74,.2);
      text-align: center;
      font-weight: 800;
      opacity: 0;
      pointer-events: none;
      transform: translate(-50%, -8px);
      transition: .22s ease;
    }
    #toast.is-visible { opacity: 1; transform: translate(-50%, 0); }
    #event-notice {
      position: absolute;
      z-index: 4;
      top: 50%;
      left: 50%;
      width: min(390px, calc(100vw - 36px));
      padding: 17px 20px;
      border: 2px solid rgba(255, 223, 145, .95);
      border-radius: 20px;
      color: #33434c;
      background: rgba(255, 251, 239, .97);
      box-shadow: 0 14px 38px rgba(38, 57, 69, .25);
      text-align: center;
      opacity: 0;
      pointer-events: none;
      transform: translate(-50%, calc(-50% + 10px)) scale(.97);
      transition: opacity .2s ease, transform .2s ease;
    }
    #event-notice.is-visible { opacity: 1; transform: translate(-50%, -50%) scale(1); }
    #event-notice-title { margin: 0 0 6px; color: #937a55; font-size: 1.16rem; font-weight: 950; }
    #event-notice-text { margin: 0; font-size: .98rem; font-weight: 800; line-height: 1.5; }
    #score-float {
      position: absolute;
      z-index: 5;
      left: 50%;
      top: 50%;
      color: #6f9b7d;
      font-size: clamp(1.2rem, 3vw, 1.7rem);
      font-weight: 950;
      line-height: 1;
      pointer-events: none;
      opacity: 0;
      text-shadow: 0 2px 6px rgba(255,255,255,.95), 0 4px 12px rgba(34,66,54,.22);
      transform: translate(-50%, 0) scale(.86);
    }
    #score-float.is-visible { animation: score-float-rise 1.2s ease-out forwards; }
    #score-float.score-float-loss { color: #b94e51; }
    #score-float.score-float-shield { color: #3e7291; font-size: clamp(.95rem, 2.4vw, 1.25rem); }
    @keyframes score-float-rise {
      12% { opacity: 1; transform: translate(-50%, -4px) scale(1); }
      100% { opacity: 0; transform: translate(-50%, -45px) scale(1.05); }
    }
    .pop { animation: pop .42s ease; }
    @keyframes pop { 45% { transform: scale(1.08); } }
    .result-icon { margin-bottom: 6px; font-size: 3rem; }
    #end-summary { margin: 12px auto 20px; color: #586a74; line-height: 1.7; }
    .award-card {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      width: min(430px, 100%);
      margin: 12px auto 17px;
      padding: 13px 15px;
      border: 4px double #d9c79f;
      border-radius: 14px;
      color: #76694f;
      background: linear-gradient(135deg, #fbf5e6, #f1e6c9);
      box-shadow: 0 7px 18px rgba(143, 101, 28, .2);
      text-align: left;
    }
    .award-seal { flex: 0 0 auto; font-size: 2.45rem; line-height: 1; }
    .award-copy p { margin: 0; }
    .award-kicker { color: #9b8962; font-size: .72rem; font-weight: 900; letter-spacing: .12em; }
    .award-recipient { margin: 2px 0 !important; color: #806f4c; font-size: 1.15rem; font-weight: 950; }
    .award-caption { color: #827763; font-size: .76rem; line-height: 1.35; }
    #game.is-sunset .screen {
      background: rgba(255,224,210,.24);
      backdrop-filter: blur(1px);
    }

    @media (max-width: 1100px) {
      #rule-card { top: 158px; width: min(460px, calc(100vw - 32px)); }
    }

    /* 小螢幕：HUD、規則卡分層排列，題目卡改為底部全寬。 */
    @media (max-width: 720px) {
      #hud { inset-inline: 9px; gap: 6px; }
      .hud-main { max-width: calc(100vw - 112px); }
      .hud-card { display: grid; grid-template-columns: repeat(3, max-content); gap: 5px 8px; max-width: calc(100vw - 120px); padding: 8px; border-radius: 13px; font-size: .76rem; }
      .duel-scoreboard { grid-template-columns: 1fr; gap: 4px; max-width: min(270px, calc(100vw - 120px)); }
      .player-summary { padding: 5px 7px; font-size: .65rem; }
      .hud-stat small { font-size: .61rem; }
      .hud-actions { gap: 5px; }
      .hud-actions .button { width: 42px; min-width: 42px; padding: 7px; overflow: hidden; font-size: 0; }
      .hud-actions .button span { font-size: 1rem; }
      #question-panel {
        bottom: max(10px, env(safe-area-inset-bottom));
        width: calc(100% - 18px);
        max-height: min(60svh, 470px);
        padding: 13px;
        border-radius: 18px;
      }
      #inventory-panel { --inventory-width: 245px; right: 9px; max-height: min(60svh, calc(100svh - 28px)); padding: 10px; }
      #inventory-toggle { right: 10px; width: 44px; min-width: 44px; min-height: 44px; border-radius: 14px; }
      #inventory-toggle[aria-expanded="true"] { right: calc(min(245px, 100vw - 68px) + 20px); }
      #rule-card {
        top: 210px;
        left: 50%;
        width: min(460px, calc(100vw - 18px));
        padding: 8px 10px;
        font-size: .72rem;
        transform: translateX(-50%);
      }
      .inventory-card { gap: 4px; min-height: 54px; padding: 5px; }
      .inventory-badge { font-size: .62rem; }
      .inventory-icon { font-size: 1rem; }
      .inventory-name { font-size: .72rem; }
      .inventory-usage { font-size: .64rem; }
      #question-text { margin: 7px 0 10px; font-size: 1rem; }
      .option-button { min-height: 44px; padding: 8px; font-size: .88rem; }
      #dice-button { left: 50%; right: auto; bottom: max(16px, env(safe-area-inset-bottom)); min-width: 150px; min-height: 52px; font-size: .94rem; }
      #toast { top: 76px; font-size: .88rem; }
    }
    @media (max-width: 420px) {
      .screen { padding: 12px; }
      .story-card { padding: 21px 17px; border-radius: 22px; }
      #inventory-panel { max-height: min(58svh, calc(100svh - 24px)); }
      #option-list { grid-template-columns: 1fr; gap: 6px; }
      #question-panel { max-height: min(64svh, 500px); }
      #dice-button { bottom: max(12px, env(safe-area-inset-bottom)); }
      .hud-card { gap: 6px; font-size: .73rem; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; transition-duration: .01ms !important; animation-duration: .01ms !important; }
    }
    /* ===== 星光頒獎典禮 ===== */

#end-screen.victory-screen {
  overflow: hidden;
  background: rgba(23, 29, 49, .42);
  backdrop-filter: blur(5px);
}

#end-screen .victory-card {
  position: relative;
  z-index: 2;
  width: min(760px, 100%);
  max-height: 91svh;
  overflow-y: auto;
  border: 2px solid #f2dba2;
  background: linear-gradient(
    145deg,
    #fffdf8,
    #fff5e5 55%,
    #f6eafa
  );
  box-shadow: 0 20px 65px rgba(25, 30, 60, .3);
}

.victory-ribbon {
  margin: 0;
  color: #a38caa;
  font-weight: 850;
  letter-spacing: .12em;
}

.victory-stage {
  position: relative;
  display: flex;
  min-height: 165px;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  margin: 10px auto;
}

.victory-stage::before {
  content: "";
  position: absolute;
  width: 150px;
  height: 150px;
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(255, 218, 133, .55),
    rgba(255, 218, 133, 0) 70%
  );
  opacity: 0;
}

.victory-stage::after {
  content: "✦  ✧  ✦";
  position: absolute;
  top: 12px;
  color: #e8c16c;
  font-size: 1.4rem;
  letter-spacing: 1.2rem;
  opacity: 0;
}

.victory-stage .result-icon {
  position: relative;
  z-index: 2;
  margin: 0;
  font-size: 5rem;
  line-height: 1.1;
  filter: drop-shadow(0 9px 9px rgba(175, 128, 42, .28));
  transform-origin: center bottom;
}

.victory-podium {
  width: 112px;
  height: 28px;
  margin-top: 7px;
  display: grid;
  place-items: center;
  border-radius: 9px 9px 5px 5px;
  color: #fff9e8;
  background: linear-gradient(90deg, #b58a49, #f2d68a, #b58a49);
  box-shadow: 0 7px 12px rgba(143, 104, 40, .22);
  font-size: .72rem;
  font-weight: 1000;
  opacity: 0;
}

.stage-star {
  position: absolute;
  color: #e3b950;
  font-size: 2.2rem;
  opacity: 0;
}

.stage-star-left {
  left: 26%;
  top: 22px;
}

.stage-star-right {
  right: 26%;
  bottom: 35px;
}

#end-title {
  color: #80649b;
  font-size: clamp(1.7rem, 4vw, 2.4rem);
  font-weight: 1000;
}

.victory-subtitle {
  margin-bottom: 16px;
  color: #817887;
  font-weight: 750;
}

#end-screen .award-card {
  width: min(440px, 100%);
  margin: 17px auto;
  border: 3px double #dfbd70;
  border-radius: 17px;
  background: linear-gradient(135deg, #fff4d5, #f5e6c4);
  box-shadow: 0 8px 24px rgba(185, 145, 65, .2);
}

#end-screen .award-seal {
  font-size: 3rem;
}

.end-stats {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 13px;
  margin: 18px auto 22px;
}

.end-stat-card {
  padding: 16px;
  border-radius: 18px;
  text-align: left;
  box-shadow: 0 7px 20px rgba(74, 90, 110, .11);
}

.end-stat-card.is-player-one {
  background: linear-gradient(145deg, #e5f4fc, #d5eaf7);
}

.end-stat-card.is-player-two {
  background: linear-gradient(145deg, #fbeaf0, #f1dce9);
}

.end-stat-card.is-champion {
  outline: 2px solid #e4bd61;
}

.end-stat-name {
  display: flex;
  justify-content: space-between;
  gap: 5px;
  font-weight: 950;
  color: #5c6f7d;
}

.end-stat-tag {
  color: #99773b;
  font-size: .72rem;
}

.end-stat-stars {
  margin: 12px 0;
  color: #b18a42;
}

.end-stat-stars strong {
  font-size: 2rem;
}

.end-stat-detail {
  display: flex;
  justify-content: space-between;
  gap: 5px;
  padding-top: 8px;
  color: #637783;
  font-size: .84rem;
}

.end-stat-detail strong {
  color: #536779;
}

#end-screen .victory-button {
  min-width: 190px;
  min-height: 52px;
  border-radius: 15px;
}

/* 只有頒獎開始時才依照時間播放各階段動畫。 */

#end-screen.is-celebrating .victory-card .eyebrow {
  animation: ceremony-rise .55s ease-out .1s both;
}

#end-screen.is-celebrating .victory-ribbon {
  animation: ceremony-rise .55s ease-out .25s both;
}

#end-screen.is-celebrating .victory-stage::before {
  animation: halo-pulse 1.5s ease-out .35s both;
}

#end-screen.is-celebrating .victory-stage::after {
  animation: star-shine .7s ease-out 1.05s both;
}

#end-screen.is-celebrating #result-icon {
  animation: trophy-drop .95s cubic-bezier(.18,.89,.32,1.35) .4s both;
}

#end-screen.is-celebrating .victory-podium {
  animation: podium-rise .65s ease-out .9s both;
}

#end-screen.is-celebrating .stage-star-left {
  animation: star-pop .65s ease-out 1.15s both;
}

#end-screen.is-celebrating .stage-star-right {
  animation: star-pop .65s ease-out 1.35s both;
}

#end-screen.is-celebrating #end-title {
  animation: title-reveal .7s ease-out 1.25s both;
}

#end-screen.is-celebrating .victory-subtitle {
  animation: ceremony-rise .65s ease-out 1.5s both;
}

#end-screen.is-celebrating .award-card:not(.hidden) {
  animation: award-delivery .85s cubic-bezier(.2,.8,.3,1.3) 1.8s both;
}

#end-screen.is-celebrating .end-stat-card:nth-child(1) {
  animation: stats-arrive .65s ease-out 2.45s both;
}

#end-screen.is-celebrating .end-stat-card:nth-child(2) {
  animation: stats-arrive .65s ease-out 2.7s both;
}

#end-screen.is-celebrating .victory-button {
  animation: button-arrive .65s ease-out 3.3s both;
}

@keyframes trophy-drop {
  0% {
    opacity: 0;
    transform: translateY(-100px) scale(.35) rotate(-22deg);
  }
  65% {
    opacity: 1;
    transform: translateY(10px) scale(1.2) rotate(8deg);
  }
  82% {
    transform: translateY(-7px) scale(.95);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@keyframes halo-pulse {
  0% { opacity: 0; transform: scale(.5); }
  50% { opacity: 1; transform: scale(1.15); }
  100% { opacity: .8; transform: scale(1); }
}

@keyframes podium-rise {
  from { opacity: 0; transform: translateY(25px) scaleX(.6); }
  to { opacity: 1; transform: translateY(0) scaleX(1); }
}

@keyframes star-pop {
  from { opacity: 0; transform: scale(.1) rotate(-45deg); }
  to { opacity: 1; transform: scale(1) rotate(15deg); }
}

@keyframes star-shine {
  from { opacity: 0; transform: scale(.5); }
  to { opacity: 1; transform: scale(1.15); }
}

@keyframes title-reveal {
  from { opacity: 0; transform: translateY(25px) scale(.8); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

@keyframes ceremony-rise {
  from { opacity: 0; transform: translateY(18px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes award-delivery {
  0% { opacity: 0; transform: translateY(-35px) scale(.75); }
  70% { opacity: 1; transform: translateY(6px) scale(1.05); }
  100% { opacity: 1; transform: translateY(0) scale(1); }
}

@keyframes stats-arrive {
  from { opacity: 0; transform: translateY(28px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes button-arrive {
  from { opacity: 0; transform: scale(.8); }
  to { opacity: 1; transform: scale(1); }
}

/* 從上方飄落的彩帶與星星。 */

.victory-confetti {
  position: absolute;
  z-index: 1;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
}

.victory-confetti i {
  position: absolute;
  top: -20px;
  width: 8px;
  height: 13px;
  border-radius: 3px;
  opacity: 0;
  animation: confetti-fall var(--fall-time) linear var(--fall-delay) forwards;
}

.victory-confetti i:nth-child(3n) {
  width: 7px;
  height: 7px;
  border-radius: 50%;
}

@keyframes confetti-fall {
  0% {
    opacity: 0;
    transform: translateY(-10vh) rotate(0);
  }
  12% { opacity: 1; }
  100% {
    opacity: .9;
    transform: translate3d(var(--drift), 110vh, 0) rotate(720deg);
  }
}

@media (max-width: 600px) {
  .end-stats { gap: 8px; }
  .end-stat-card { padding: 10px; }
  .end-stat-stars strong { font-size: 1.5rem; }
  .end-stat-name { font-size: .82rem; }
}

@media (prefers-reduced-motion: reduce) {
  #end-screen.is-celebrating *,
  #end-screen.is-celebrating *::before,
  #end-screen.is-celebrating *::after {
    animation-duration: .01ms !important;
  }
}
  </style>
</head>
<body>
  <!-- 主遊戲容器：3D 場景和所有操作介面都放在這個全螢幕區域。 -->
  <main id="game" aria-label="ADDIE 星光地產戰遊戲">
    <canvas id="world" aria-label="可拖曳旋轉、滾輪縮放的 3D ADDIE 棋盤"></canvas>

    <!-- 開場場景：選擇單人角色後開始冒險。 -->
    <section id="start-screen" class="screen" aria-labelledby="game-title">
      <div class="story-card">
        <p class="eyebrow">EDTECH · LEARNING QUEST</p>
        <h1 id="game-title">ADDIE 星光地產戰</h1>
        <p class="story-copy">
          星光小鎮的房子都失去光芒了！在 7×7 棋盤上回答 ADDIE 問題、購買十二間特色房產，
          再用道具和升級策略提高過路費，成為星光小鎮的地產王！
        </p>
        <div class="mode-select-row">
          <label for="mode-select">選擇遊戲模式</label>
          <select id="mode-select" aria-label="選擇遊戲模式">
            <option value="local">雙人同機（輪流操作）</option>
            <option value="cpu">單人對戰電腦（離線）</option>
          </select>
        </div>
        <div class="character-select-grid">
          <div class="character-pick">
            <label for="player1-character-select">玩家 1 角色</label>
            <select id="player1-character-select" aria-label="玩家一角色">
              <option value="cinnamoroll">大耳狗</option>
              <option value="pompom">布丁狗</option>
            </select>
          </div>
          <div class="character-pick">
            <label for="player2-character-select">玩家 2 角色</label>
            <select id="player2-character-select" aria-label="玩家二角色">
              <option value="pompom">布丁狗</option>
              <option value="cinnamoroll">大耳狗</option>
            </select>
          </div>
        </div>
        <div class="start-rules">
          <span>🏠 答對題目後花 10 星購屋</span>
          <span>⭐ 升級費：Lv.1→Lv.2 10 星；Lv.2→Lv.3 15 星</span>
          <span>💰 房租 Lv.1 付 10 星，升級後 15／20 星</span>
          <span>🎒 路障、偷星、反轉道具可干擾對手</span>
        </div>
        <button id="start-button" class="button button-primary" disabled>開始對戰</button>
        <p id="start-note" class="start-note" role="status">每人起始 30 顆星；答對題目、經過起點與道具都會影響資產，對手破產即勝利。</p>
      </div>
    </section>

    <!-- 單人 HUD：顯示星星、答對數、回合與目前位置。 -->
    <header id="hud" class="hidden">
      <div class="hud-main">
        <div class="hud-card" aria-live="polite">
          <span class="hud-stat"><small>目前玩家</small><strong id="current-player-value">玩家 1</strong></span>
          <span class="hud-stat"><small>星星</small>⭐ <span id="score-value">30</span></span>
          <span class="hud-stat"><small>答對</small><span id="correct-value">0</span></span>
          <span class="hud-stat"><small>回合</small><span id="turn-value">1 回合</span></span>
          <span class="hud-stat"><small>位置</small><span id="position-value">1 / 24</span></span>
        </div>
        <div id="duel-scoreboard" class="duel-scoreboard" aria-live="polite">
          <div id="player1-summary" class="player-summary is-active">玩家 1　⭐ 30　🏠 0　資產 30</div>
          <div id="player2-summary" class="player-summary is-player-two">玩家 2　⭐ 30　🏠 0　資產 30</div>
        </div>
      </div>
      <div class="hud-actions">
        <button id="camera-button" class="button button-soft" aria-label="重置鏡頭" title="重置鏡頭"><span aria-hidden="true">⟳</span> 重置鏡頭</button>
        <button id="restart-button" class="button button-soft" aria-label="重新開始" title="重新開始"><span aria-hidden="true">↻</span> 重新開始</button>
      </div>
    </header>
    <aside id="rule-card" class="hidden" aria-label="遊戲規則">
      <strong>購屋 10 星</strong>・<strong>升級 Lv.1→Lv.2 10 星；Lv.2→Lv.3 15 星</strong>・房租 10／15／20 星；對手破產即勝利。
    </aside>
    <button id="inventory-toggle" class="hidden" type="button" aria-label="開啟道具欄" title="開啟道具欄" aria-controls="inventory-panel" aria-expanded="false">🎒</button>
    <aside id="inventory-panel" class="hidden" aria-label="玩家道具欄">
      <p id="inventory-title">🎒 道具欄</p>
      <div id="inventory-list"></div>
      <p id="inventory-note">提示／消去卡需在適合的答題時機使用；保護卡遇到負面命運時會自動抵銷並消耗。</p>
    </aside>

    <!-- 擲骰控制：支援點擊按鈕，也能在非輸入欄位時按空白鍵。 -->
    <button id="dice-button" class="button hidden" type="button" aria-label="擲骰前進">🎲 擲骰前進 <small>(Space)</small></button>

    <!-- 問答場景：踩到問答格時出題，選項下方顯示提示和正誤解析。 -->
    <section id="question-panel" class="hidden" aria-labelledby="question-text">
      <div class="question-top">
        <span id="question-label">ADDIE 問答</span>
        <span id="question-count">題庫挑戰</span>
      </div>
      <h2 id="question-text">載入題目中……</h2>
      <div id="option-list"></div>
      <div id="challenge-area" class="hidden"></div>
      <div class="question-footer">
        <button id="hint-button" class="button button-soft">💡 提示</button>
        <p id="hint-message" role="status"></p>
      </div>
      <p id="answer-feedback" role="status" aria-live="polite"></p>
    </section>

    <!-- 即時事件：顯示骰子、機會格和得分回饋。 -->
    <div id="toast" role="status" aria-live="polite"></div>
    <aside id="event-notice" role="status" aria-live="assertive" aria-atomic="true">
      <p id="event-notice-title"></p>
      <p id="event-notice-text"></p>
    </aside>
    <div id="score-float" aria-hidden="true"></div>

    <!-- 星光小鎮頒獎典禮 -->
<section id="end-screen" class="screen hidden victory-screen">

  <div class="victory-confetti" aria-hidden="true"></div>

  <div class="story-card victory-card">

    <p class="eyebrow">✦ STARLIGHT AWARDS ✦</p>

    <p class="victory-ribbon">本局冒險圓滿落幕</p>

    <div class="victory-stage">
      <span class="stage-star stage-star-left">✦</span>

      <div id="result-icon" class="result-icon">
        🏆
      </div>

      <span class="stage-star stage-star-right">✧</span>

      <div class="victory-podium">
        <span>NO. 1</span>
      </div>
    </div>

    <h2 id="end-title">星光冠軍！</h2>

    <p id="end-subtitle" class="victory-subtitle">
      恭喜成為星光小鎮的地產大亨！
    </p>

    <div id="award-card" class="award-card hidden">
      <div class="award-seal">🏅</div>

      <div class="award-copy">
        <p class="award-kicker">STARLAND CHAMPION</p>
        <p id="end-award-winner" class="award-recipient"></p>
        <p class="award-caption">
          星光小鎮地產大亨榮譽獎章
        </p>
      </div>
    </div>

    <div id="end-summary" class="end-stats"></div>

    <button
      id="play-again-button"
      class="button button-primary victory-button"
    >
      🔄 再玩一次
    </button>

  </div>
</section>
  </main>
  <!-- 使用專案內的 Three.js ES Module，不連接外部 CDN。 -->
  <script type="module" src="./main.js"></script>
</body>
</html>
```
:::
:::info
**main.js**
```javascript=
// 本檔以本機 three.js 建立 3D 棋盤，並負責題目、移動、計分、音效和響應式介面。
import * as THREE from "./lib/three.module.js";
import { MeshoptDecoder } from "./lib/meshopt_decoder.mjs";

// 遊戲資產都使用專案內的相對路徑，不呼叫 CDN 或外部服務。
const ASSET_ROOT = "./assets/範例素材/";
const MODEL_PATHS = {
  cinnamoroll: `${ASSET_ROOT}models/cinnamoroll-v1.glb`,
  pompom: `${ASSET_ROOT}models/pompom-v1.glb`,
};
const CINNAMOROLL_Y_OFFSET = 0; // 大耳狗模型正面以 +X 朝向畫面右方；只校正大耳狗。
const POMPOM_Y_OFFSET = 0; // 布丁狗初始朝向校正（可自行每次加減 Math.PI / 2 微調）
const PLAYER_SURFACE_Y = 0.235; // 棋格表面高度；playerRoot 原點仍固定在 y = 0。
const SOUND_PATHS = {
  correct: `${ASSET_ROOT}sounds/correct.wav`,
  wrong: `${ASSET_ROOT}sounds/wrong.wav`,
};
// ADDIE 單人題庫：情境題與唯一配對題都以四選一呈現，沿用同一套答題、提示與消去流程。
// 題庫改由 data/questions.csv 載入，避免程式內與 CSV 出現兩份不同版本。


// 角色只允許使用這兩個既有模型代號。
/** @typedef {"cinnamoroll" | "pompom"} CharacterKind */

// 依選角回傳獨立的模型面向校正角度。
/** @param {CharacterKind} characterKey */
function getCharacterFacingOffset(characterKey) {
  if (characterKey === "cinnamoroll") return CINNAMOROLL_Y_OFFSET;
  if (characterKey === "pompom") return POMPOM_Y_OFFSET;
  throw new Error(`不支援的角色代號：${characterKey}`);
}

// 取得介面節點，後續事件只操作既有元素，不重複建立按鈕。
const ui = {
  game: document.querySelector("#game"),
  canvas: document.querySelector("#world"),
  startScreen: document.querySelector("#start-screen"),
  startButton: document.querySelector("#start-button"),
  startNote: document.querySelector("#start-note"),
  modeSelect: document.querySelector("#mode-select"),
  player1CharacterSelect: document.querySelector("#player1-character-select"),
  player2CharacterSelect: document.querySelector("#player2-character-select"),
  currentPlayer: document.querySelector("#current-player-value"),
  player1Summary: document.querySelector("#player1-summary"),
  player2Summary: document.querySelector("#player2-summary"),
  hud: document.querySelector("#hud"),
  score: document.querySelector("#score-value"),
  correct: document.querySelector("#correct-value"),
  turn: document.querySelector("#turn-value"),
  position: document.querySelector("#position-value"),
  inventoryPanel: document.querySelector("#inventory-panel"),
  inventoryToggle: document.querySelector("#inventory-toggle"),
  inventoryTitle: document.querySelector("#inventory-title"),
  inventoryList: document.querySelector("#inventory-list"),
  inventoryNote: document.querySelector("#inventory-note"),
  ruleCard: document.querySelector("#rule-card"),
  diceButton: document.querySelector("#dice-button"),
  cameraButton: document.querySelector("#camera-button"),
  restartButton: document.querySelector("#restart-button"),
  questionPanel: document.querySelector("#question-panel"),
  questionLabel: document.querySelector("#question-label"),
  questionCount: document.querySelector("#question-count"),
  questionText: document.querySelector("#question-text"),
  optionList: document.querySelector("#option-list"),
  challengeArea: document.querySelector("#challenge-area"),
  hintButton: document.querySelector("#hint-button"),
  hintMessage: document.querySelector("#hint-message"),
  answerFeedback: document.querySelector("#answer-feedback"),
  toast: document.querySelector("#toast"),
  eventNotice: document.querySelector("#event-notice"),
  eventNoticeTitle: document.querySelector("#event-notice-title"),
  eventNoticeText: document.querySelector("#event-notice-text"),
  scoreFloat: document.querySelector("#score-float"),
  endScreen: document.querySelector("#end-screen"),
  resultIcon: document.querySelector("#result-icon"),
  awardCard: document.querySelector("#award-card"),
  endTitle: document.querySelector("#end-title"),
  endSubtitle: document.querySelector("#end-subtitle"),
  endAwardWinner: document.querySelector("#end-award-winner"),
  endSummary: document.querySelector("#end-summary"),
  playAgainButton: document.querySelector("#play-again-button"),
};

// 以單一狀態物件管理回合，讓重新開始時能完整清除上一局進度。
const state = {
  questions: [],
  scene: "start",
  players: [],
  currentPlayerIndex: 0,
  turnCount: 1,
  completedTurns: 0,
  mode: "local",
  properties: new Map(),
  pendingPropertyAction: null,
  cpuTimer: 0,
  generation: 0,
  isRolling: false,
  isMoving: false,
  answerOpen: false,
  challengeOpen: false,
  currentQuestion: null,
  answeredQuestionIds: new Set(),
  lastQuestionId: null,
  answerTimer: 0,
  toastTimer: 0,
  eventNoticeTimer: 0,
  scoreFloatTimer: 0,
  lapNoticeUntil: 0,
};

// 建立 Three.js 場景和相機，背景色由場景本身繪製，結局時才能平滑轉成夕陽色。
const renderer = new THREE.WebGLRenderer({
  canvas: ui.canvas,
  alpha: true,
  antialias: true,
  powerPreference: "high-performance",
});
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.75));
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.0;
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;

const scene = new THREE.Scene();
const DAY_BACKGROUND = new THREE.Color(0xdcecf4);
const SUNSET_BACKGROUND = new THREE.Color(0xf3e3df);
const SUNSET_FOG_COLOR = new THREE.Color(0xe9dfe8);
const DAY_SUN_COLOR = new THREE.Color(0xfff7e8);
const SUNSET_SUN_COLOR = new THREE.Color(0xf4dfc4);
const DAY_HEMISPHERE_COLOR = new THREE.Color(0xf4fbff);
const SUNSET_HEMISPHERE_COLOR = new THREE.Color(0xf2e3eb);
const DAY_GROUND_COLOR = new THREE.Color(0xc9c0b5);
const SUNSET_GROUND_COLOR = new THREE.Color(0xcdbec2);
const DAY_SUN_POSITION = new THREE.Vector3(-5, 10, 7);
const SUNSET_SUN_POSITION = new THREE.Vector3(-7, 5, 4);
// 三個全場共用的時間階段。
const WORLD_PHASES = [
  {
    name: "晴朗",
    background: new THREE.Color(0x82bee8),
    fog: new THREE.Color(0xb3d8eb),
    sun: new THREE.Color(0xfff0d6),
    hemisphere: new THREE.Color(0xdcefff),
    ground: new THREE.Color(0xaabd9e),
    sunPosition: new THREE.Vector3(-5, 10, 7),
    sunIntensity: 2.35,
    hemisphereIntensity: 1.65
  },
  {
  name: "微醺",
  background: new THREE.Color(0xd9ad9b),
  fog: new THREE.Color(0xe8c9bb),
  sun: new THREE.Color(0xffe2ce),
  hemisphere: new THREE.Color(0xf7dfd2),
  ground: new THREE.Color(0xa99488),
  sunPosition: new THREE.Vector3(-6, 7, 5),
  sunIntensity: 1.75,
  hemisphereIntensity: 1.3
},
  {
  name: "夜晚",
  background: new THREE.Color(0x202e49),
  fog: new THREE.Color(0x34445e),
  sun: new THREE.Color(0xb0c2e8),
  hemisphere: new THREE.Color(0x8197bd),
  ground: new THREE.Color(0x46546b),
  sunPosition: new THREE.Vector3(-4, 6, 2),
  sunIntensity: 0.72,
  hemisphereIntensity: 0.9
}
];
scene.background = DAY_BACKGROUND.clone();
scene.fog = new THREE.Fog(DAY_BACKGROUND, 50, 112);
const camera = new THREE.PerspectiveCamera(36, window.innerWidth / window.innerHeight, 0.1, 180);
const cameraTarget = new THREE.Vector3(0, 0.55, 0.9);
const defaultCamera = { theta: 0.05, phi: 0.75, radius: 58 };
const cameraOrbit = { ...defaultCamera };
let boardGroup;
// 傳送卡直接點擊棋盤格子所需資料。
let boardTileGroups = [];
let teleportSelection = null;

const teleportRaycaster = new THREE.Raycaster();
const teleportPointer = new THREE.Vector2();
let playerRoot;
let modelPivot;
let playerModelPrototypes = new Map();
let propertyVisuals = new Map();
// 棋盤房產編號與外圍城市建築的對應資料。
let cityPropertyVisuals = new Map();
let diceGroup;
let sunLight;
let hemisphereLight;
let fireworksGroup;
let fireworks = [];
let sunsetStartedAt = null;
let sceneryAnimations = [];
let lapEffects = [];
let lapEffectSequence = 0;
let activeTileAura;
let startTileSurfaceMaterial;
let startTileLight;
let startTileLightUntil = 0;
let walkAnimationId = 0;
let audioContext;
let bgmTimer = null;
let bgmGainNode = null;
let bgmStep = 0;
let startingGame = false;
let victoryDance = null;
let nightStartedAt = null;
let starLampCaps = [];
let starLampStars = [];
let starLampLights = [];
let nightStarField = null;
let nightWindowMaterials = [];
let rideLedBulbs = [];

const NIGHT_WINDOW_EMISSIVE = new THREE.Color(0xffd98a);

let worldStage = 0;
let previousWorldStage = 0;
let worldStageStartedAt = 0;

// 7×7 棋盤外圈共 24 格；中央 5×5 區域配置噴泉廣場與擲骰展示區。
const route = [
  [-6.3, -6.3], [-4.2, -6.3], [-2.1, -6.3], [0, -6.3], [2.1, -6.3], [4.2, -6.3], [6.3, -6.3],
  [6.3, -4.2], [6.3, -2.1], [6.3, 0], [6.3, 2.1], [6.3, 4.2], [6.3, 6.3],
  [4.2, 6.3], [2.1, 6.3], [0, 6.3], [-2.1, 6.3], [-4.2, 6.3], [-6.3, 6.3],
  [-6.3, 4.2], [-6.3, 2.1], [-6.3, 0], [-6.3, -2.1], [-6.3, -4.2],
].map(([x, z]) => new THREE.Vector3(x, 0, z));
const ROUTE_FACE_YAWS = route.map((point, index) => {
  const next = route[(index + 1) % route.length];
  return Math.atan2(-(next.z - point.z), next.x - point.x);
});
const PROPERTY_TILE_INDICES = [
  // 原本的八間房產，保留原位置。
  1, 5, 17, 13, 22, 8, 21, 11,

  // 新增四間房產：棋盤第 4、10、16、20 格。
  3, 9, 15, 19
];
// 12 間可購買特色房產的名稱，順序對應 PROPERTY_TILE_INDICES。
const PROPERTY_NAMES = [
  "雲朵咖啡",
  "布丁甜點",
  "星星郵局",
  "月光旅店",
  "星星麵包",
  "薄荷花店",
  "藍天書店",
  "彩虹雜貨",
  "櫻花茶屋",
  "星光書屋",
  "月光花園",
  "雲朵旅宿"
];
const PROPERTY_TILE_COLORS = [
  "#bfe4f2",
  "#f7df9f",
  "#f4cbd9",
  "#c8e8d2",
  "#d9d0f0",
  "#f0bfc9",
  "#bde6d1",
  "#ecdca7",
  "#e7cce8",
  "#a9d9df",
  "#f4d6b5",
  "#c5d5ef"
];

const QUESTION_TILE_INDICES = [2, 20, 23];

const BOARD_TILES = route.map((_, index) => {
  if (index === 0) {
    return {
      index,
      type: "start",
      emoji: "🏁",
      label: "起點",
      color: "#f5cbd8"
    };
  }

  if (PROPERTY_TILE_INDICES.includes(index)) {
    const propertyNumber = PROPERTY_TILE_INDICES.indexOf(index);

    return {
      index,
      type: "property",
      emoji: "🏠",
      label: PROPERTY_NAMES[propertyNumber],
      color: PROPERTY_TILE_COLORS[propertyNumber]
    };
  }

  if (QUESTION_TILE_INDICES.includes(index)) {
    return {
      index,
      type: "question",
      emoji: "❓",
      label: "ADDIE 問答",
      color: "#bfe6f4"
    };
  }

  if ([4, 6, 7, 10, 14, 16, 18].includes(index)) {
    return {
      index,
      type: "chance",
      emoji: "🎁",
      label: "道具補給",
      color: "#c9e9d6"
    };
  }

  if (index === 12) {
    return {
      index,
      type: "shop",
      emoji: "🛍️",
      label: "道具商店",
      color: "#e8d5f5"
    };
  }

  return {
    index,
    type: "bonus",
    emoji: "✨",
    label: "星光獎勵",
    color: "#f7e3a9"
  };
});

const TILE_BY_INDEX = new Map(
  BOARD_TILES.map((tile) => [tile.index, tile])
);
const MAX_TOTAL_TURNS = null; // 不再以回合數直接結束；勝負只由破產決定。
const INITIAL_STARS = 30;
const PROPERTY_COST = 10;
// 房屋升級費依目前等級計算。
const UPGRADE_COST_BY_LEVEL = Object.freeze({
  1: 10,
  2: 15
});

function getUpgradeCost(property) {
  return property
    ? (UPGRADE_COST_BY_LEVEL[property.level] ?? 0)
    : 0;
}

// 計算房產本身的投入價值，供最後資產結算使用。
function getPropertyInvestmentValue(property) {
  let value = PROPERTY_COST;

  if (property.level >= 2) {
    value += UPGRADE_COST_BY_LEVEL[1];
  }

  if (property.level >= 3) {
    value += UPGRADE_COST_BY_LEVEL[2];
  }

  return value;
}
const MAX_PROPERTY_LEVEL = 3;
const BASE_RENT = 10; // Lv.1 過路費 10 星，每升一級再增加 5 星。
const RENT_INCREASE_PER_LEVEL = 5;
const WINNING_STARS = 40; // 用於場景夕陽色調的視覺參考值，不是勝利門檻。
const QUESTION_REWARD = 5;
const PASS_START_BONUS = 5;
const PLAYER_COLORS = [0x9fd5ef, 0xf3d98d];

const CHARACTER_COLORS = {
  cinnamoroll: 0x9fd5ef, // 大耳狗：淺天空藍
  pompom: 0xf3d98d,      // 布丁狗：淺奶油黃
};
const PROPERTY_ROOF_COLORS = [
  0x9b87bc,
  0x789b83,
  0x536f91,
  0xb68162,
  0xb76f78,
  0x628b8a,
  0x806c9b,
  0xa46e52,
  0xc18dbd,
  0x6fa7b2,
  0xd29b76,
  0x718ebc
];
const LAP_EFFECT_DURATION = 1550;
const LAP_STAGES = [
  { name: "晴朗", warmth: 0.03, lightColor: 0xf0e3c2 },
  { name: "微醺", warmth: 0.15, lightColor: 0xe9d5c7 },
  { name: "夜晚", warmth: 0.34, lightColor: 0xe7cbd4 },
];
const ADDIE_STAGES = ["Analyze（分析）", "Design（設計）", "Develop（發展）", "Implement（實施）", "Evaluate（評鑑）"];
const ITEM_DEFINITIONS = {
  hint: { emoji: "💡", badge: "提示", label: "提示卡", purpose: "提供目前題目的提示。", usage: "答題時點擊，顯示本題提示。", timing: "答題時可點擊使用" },
 teleport: {
    emoji: "🌀",
    badge: "傳送",
    label: "星際傳送卡",
    purpose: "可以自由選擇棋盤上的任意一格前往。",
    usage: "使用後選擇目標格子，立即移動到該位置。"
},

  cone: { emoji: "🚧", badge: "路障", label: "路障卡", purpose: "讓對手跳過下一回合。", usage: "在自己的回合點擊，對手下回合停一次。", timing: "自己的回合可點擊使用" },
  steal: { emoji: "🪄", badge: "偷星", label: "偷星卡", purpose: "從對手身上取得最多 8 顆星星。", usage: "在自己的回合點擊，最多拿走對手 8 顆星。", timing: "自己的回合可點擊使用" },
  reverse: { emoji: "🔄", badge: "反轉", label: "反轉卡", purpose: "讓對手下一回合反方向移動。", usage: "在自己的回合點擊，對手下次擲骰逆向走。", timing: "自己的回合可點擊使用" },
};
const ITEM_ORDER = [
  "hint",
  "teleport",
  "cone",
  "steal",
  "reverse"
];
const SHOP_ITEM_PRICES = {
  hint: 4,
  teleport: 8,
  protection: 6,
  cone: 6,
  steal: 7,
  reverse: 6
};

// 共用材質與幾何工具，避免棋盤物件重複建立相同資源。
const materials = {
  grass: new THREE.MeshStandardMaterial({ color: 0xaed3a8, roughness: 0.96 }),
  cityGround: new THREE.MeshStandardMaterial({ color: 0xd7d1c7, roughness: 0.98 }),
  board: new THREE.MeshStandardMaterial({ color: 0xfff4e4, roughness: 0.88 }),
  blue: new THREE.MeshStandardMaterial({ color: 0xaedcf0, roughness: 0.78 }),
  pink: new THREE.MeshStandardMaterial({ color: 0xf3c8d8, roughness: 0.78 }),
  yellow: new THREE.MeshStandardMaterial({ color: 0xf5df9e, roughness: 0.78 }),
  mint: new THREE.MeshStandardMaterial({ color: 0xc5e8d1, roughness: 0.78 }),
  dark: new THREE.MeshStandardMaterial({ color: 0x71828d, roughness: 0.72 }),
  white: new THREE.MeshStandardMaterial({ color: 0xfffdf8, roughness: 0.82 }),
};

// 為棋盤建立共用立體方塊。
function addBox(parent, size, position, material) {
  const geometry = new THREE.BoxGeometry(size[0], size[1], size[2]);
  const mesh = new THREE.Mesh(geometry, material);
  mesh.position.set(position[0], position[1], position[2]);
  mesh.castShadow = true;
  mesh.receiveShadow = true;
  parent.add(mesh);
  return mesh;
}

// 將格子底色、Emoji 與短字畫進 Canvas，貼圖直接成為棋格頂面。
function createTileTexture(tile) {
  const canvas = document.createElement("canvas");

  // 提高貼圖解析度。
  canvas.width = 1024;
  canvas.height = 1024;

  const context = canvas.getContext("2d");

  if (!context) {
    throw new Error("無法建立棋盤文字貼圖");
  }

  context.fillStyle = tile.color;
  context.fillRect(0, 0, 1024, 1024);

  // 棋格邊框。
  context.strokeStyle = "rgba(255,255,255,0.9)";
  context.lineWidth = 20;
  context.strokeRect(20, 20, 984, 984);

  context.textAlign = "center";
  context.textBaseline = "middle";
  context.lineJoin = "round";

  // 統一的清晰粗體文字。
  function drawLabel(label, y, size) {
    context.font = `bold ${size}px 'Microsoft JhengHei', 'Noto Sans TC', sans-serif`;
    context.lineWidth = 14;
    context.strokeStyle = "rgba(255,255,255,0.95)";
    context.strokeText(label, 512, y);

    context.fillStyle = "#354a58";
    context.fillText(label, 512, y);
  }

  if (tile.type === "question") {
    context.font = "bold 280px system-ui, sans-serif";
    context.lineWidth = 25;
    context.strokeStyle = "rgba(255,255,255,0.9)";
    context.strokeText("?", 512, 365);

    context.fillStyle = "#477f9a";
    context.fillText("?", 512, 365);

    drawLabel("ADDIE 問答", 790, 86);

  } else if (tile.type === "property") {

    drawLabel(tile.label, 790, 92);

  } else {

    context.font = "250px 'Segoe UI Emoji', sans-serif";
    context.fillText(tile.emoji, 512, 365);

    drawLabel(tile.label, 790, 84);
  }

  const texture = new THREE.CanvasTexture(canvas);

  texture.colorSpace = THREE.SRGBColorSpace;
  texture.anisotropy = renderer.capabilities.getMaxAnisotropy();

  return texture;
}

// 在十二個地產格建立小房子；購買後會依玩家顏色改變屋頂，並顯示等級。
function createPropertySignTexture(label, background = "#f4f5f7") {
  const canvas = document.createElement("canvas");
  canvas.width = 512;
  canvas.height = 144;
  const context = canvas.getContext("2d");
  if (!context) throw new Error("無法建立房產標籤 Canvas。");
  context.fillStyle = background;
  context.fillRect(0, 0, canvas.width, canvas.height);
  context.fillStyle = "#263d4b";
  context.textAlign = "center";
  context.textBaseline = "middle";
  context.font = "bold 66px 'Microsoft JhengHei', sans-serif";
  context.fillText(label, 256, 74);
  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  return texture;
}


// ============================================
// 十二間特色房產的專屬外觀裝飾
// ============================================
function addPropertyThemeDecor(building, label, width, depth, height) {
  const frontZ = depth / 2 + 0.16;
  const roofY = height + 0.53;

  function mat(color, emissive = 0x000000) {
    return new THREE.MeshStandardMaterial({
      color,
      emissive,
      emissiveIntensity: emissive ? 0.35 : 0,
      roughness: 0.72
    });
  }

  function add(geometry, color, position, scale = [1, 1, 1]) {
    const mesh = new THREE.Mesh(geometry, mat(color));
    mesh.position.set(...position);
    mesh.scale.set(...scale);
    mesh.castShadow = true;
    building.add(mesh);
    return mesh;
  }

  function cloud(x, y, z, size = 1) {
    const group = new THREE.Group();
    group.position.set(x, y, z);
    building.add(group);

    [
      [-0.2, 0, 0, 0.22],
      [0, 0.09, 0, 0.29],
      [0.23, 0, 0, 0.2]
    ].forEach(([cx, cy, cz, radius]) => {
      const puff = new THREE.Mesh(
        new THREE.SphereGeometry(radius * size, 14, 12),
        mat(0xfffdf7)
      );
      puff.position.set(cx * size, cy * size, cz);
      group.add(puff);
    });

    return group;
  }

  function flower(x, y, z, color, size = 1) {
    const group = new THREE.Group();
    group.position.set(x, y, z);
    building.add(group);

    const petalMaterial = mat(color);
    for (let i = 0; i < 5; i++) {
      const angle = (i / 5) * Math.PI * 2;
      const petal = new THREE.Mesh(
        new THREE.SphereGeometry(0.105 * size, 10, 8),
        petalMaterial
      );
      petal.position.set(
        Math.cos(angle) * 0.12 * size,
        Math.sin(angle) * 0.12 * size,
        0
      );
      petal.scale.set(1, 0.65, 0.5);
      group.add(petal);
    }

    const center = new THREE.Mesh(
      new THREE.SphereGeometry(0.065 * size, 10, 8),
      mat(0xffd77e)
    );
    group.add(center);
    return group;
  }

  // 雲朵咖啡：屋頂雲朵與咖啡杯。
  if (label.includes("雲朵咖啡")) {
    cloud(-0.35, roofY, 0, 1.0);
    cloud(0.4, roofY + 0.08, 0.12, 0.72);

    add(
      new THREE.CylinderGeometry(0.18, 0.14, 0.22, 20),
      0xfff5e8,
      [0, height + 0.38, frontZ + 0.18]
    );

    add(
      new THREE.TorusGeometry(0.17, 0.035, 8, 20),
      0x9b6953,
      [0, height + 0.50, frontZ + 0.18]
    );
  }

  // 布丁甜點：焦糖布丁、奶油和櫻桃。
  else if (label.includes("布丁")) {
    add(
      new THREE.CylinderGeometry(0.26, 0.38, 0.34, 24),
      0xffd77d,
      [0, roofY, 0]
    );

    add(
      new THREE.CylinderGeometry(0.27, 0.27, 0.055, 24),
      0xb8733f,
      [0, roofY + 0.19, 0]
    );

    add(
      new THREE.SphereGeometry(0.09, 14, 12),
      0xe85d65,
      [0.08, roofY + 0.29, 0]
    );

    add(
      new THREE.TorusGeometry(0.1, 0.025, 8, 16),
      0xfff0d0,
      [-0.18, height + 0.5, frontZ + 0.05]
    );
  }

  // 星星郵局：金色星星及小郵筒。
  else if (label.includes("星星郵局")) {
    add(
      new THREE.OctahedronGeometry(0.36, 0),
      0xffd66f,
      [0, roofY, 0],
      [1, 1.15, 0.55]
    );

    add(
      new THREE.BoxGeometry(0.35, 0.43, 0.25),
      0xd77d80,
      [width * 0.3, 0.43, frontZ + 0.12]
    );

    add(
      new THREE.BoxGeometry(0.22, 0.045, 0.035),
      0x624b57,
      [width * 0.3, 0.55, frontZ + 0.26]
    );

    add(
      new THREE.BoxGeometry(0.17, 0.12, 0.025),
      0xfff2d0,
      [width * 0.3, 0.83, frontZ + 0.13]
    );
  }

  // 月光旅店：彎月和小星星。
  else if (label.includes("月光旅店")) {
    const moon = add(
      new THREE.TorusGeometry(0.36, 0.09, 12, 32, Math.PI * 1.55),
      0xffdf91,
      [0, roofY, 0]
    );
    moon.rotation.z = -Math.PI / 2;

    [
      [-0.48, roofY + 0.2, 0.05],
      [0.45, roofY + 0.23, 0.05],
      [0.48, roofY - 0.2, 0.05]
    ].forEach(pos => {
      add(
        new THREE.OctahedronGeometry(0.09, 0),
        0xffe6a8,
        pos
      );
    });
  }

  // 星星麵包：可愛的小麵包和烘焙割線。
  else if (label.includes("星星麵包")) {
    const loaf = add(
      new THREE.SphereGeometry(0.34, 20, 14),
      0xd99b60,
      [0, roofY, 0],
      [1.3, 0.78, 0.85]
    );

    for (let i = -1; i <= 1; i++) {
      const slash = add(
        new THREE.BoxGeometry(0.045, 0.018, 0.3),
        0xf8d69c,
        [i * 0.16, roofY + 0.22, 0]
      );
      slash.rotation.z = -0.3;
    }
  }

  // 薄荷花店：大型薄荷葉和花朵。
  else if (label.includes("薄荷花店")) {
    [-0.38, 0, 0.38].forEach((x, i) => {
      const leaf = add(
        new THREE.SphereGeometry(0.24, 16, 12),
        0x7fbf9c,
        [x, roofY - 0.1, 0],
        [0.6, 1.35, 0.35]
      );
      leaf.rotation.z = (i - 1) * 0.48;
    });

    flower(-0.45, height + 0.35, frontZ + 0.08, 0xf1b5cb, 0.9);
    flower(0.45, height + 0.35, frontZ + 0.08, 0xffdf9c, 0.9);
  }

  // 藍天書店：打開的書本。
  else if (label.includes("藍天書店")) {
    [-1, 1].forEach(side => {
      const page = add(
        new THREE.BoxGeometry(0.42, 0.055, 0.48),
        0xfff8e8,
        [side * 0.2, roofY, 0],
        [1, 1, 1]
      );
      page.rotation.z = side * 0.13;
    });

    add(
      new THREE.BoxGeometry(0.09, 0.1, 0.5),
      0x669bd0,
      [0, roofY - 0.035, 0]
    );
  }

  // 彩虹雜貨：三層彩虹拱門。
  else if (label.includes("彩虹雜貨")) {
    [
      [0.48, 0xe88ca5],
      [0.37, 0xf0c66e],
      [0.26, 0x83c6a6]
    ].forEach(([radius, color]) => {
      add(
        new THREE.TorusGeometry(radius, 0.045, 8, 28, Math.PI),
        color,
        [0, height * 0.66, frontZ + 0.13]
      );
    });

    cloud(-0.5, height * 0.66, frontZ + 0.13, 0.55);
    cloud(0.5, height * 0.66, frontZ + 0.13, 0.55);
  }

  // 櫻花茶屋：櫻花樹與持續飄落的花瓣。
  else if (label.includes("櫻花茶屋")) {
    const treeX = width / 2 + 0.17;
    const treeZ = depth / 2 + 0.16;

    add(
      new THREE.CylinderGeometry(0.07, 0.11, 1.15, 10),
      0x98745d,
      [treeX, 0.62, treeZ]
    );

    [
      [-0.2, 1.25, 0],
      [0.12, 1.42, 0.04],
      [0.36, 1.2, 0.02],
      [0.05, 1.05, -0.15]
    ].forEach(([x, y, z], i) => {
      add(
        new THREE.SphereGeometry(0.34, 16, 12),
        0xf3b5ce,
        [treeX + x, y, treeZ + z],
        [1, 0.85, 0.9]
      );
    });

    const petals = [];
    const petalMaterial = mat(0xf5b7ce);

    for (let i = 0; i < 9; i++) {
      const petal = new THREE.Mesh(
        new THREE.SphereGeometry(0.055, 8, 6),
        petalMaterial
      );

      petal.scale.set(1.3, 0.35, 0.8);
      building.add(petal);

      petals.push({
        mesh: petal,
        phase: i * 0.73
      });
    }

    sceneryAnimations.push({
      update(now) {
        petals.forEach(({ mesh, phase }) => {
          const t = (now * 0.00022 + phase) % 1;

          mesh.position.set(
            treeX + Math.sin(now * 0.001 + phase) * 0.48,
            1.85 - t * 1.55,
            treeZ + Math.cos(now * 0.0008 + phase) * 0.5
          );

          mesh.rotation.z = now * 0.001 + phase;
          mesh.rotation.x = Math.sin(now * 0.0012 + phase) * 0.6;
        });
      }
    });
  }

  // 星光書屋：星星燈和書本。
  else if (label.includes("星光書屋")) {
    add(
      new THREE.OctahedronGeometry(0.38, 0),
      0xffdb7d,
      [0, roofY, 0]
    );

    [-0.32, 0, 0.32].forEach((x, i) => {
      add(
        new THREE.BoxGeometry(0.22, 0.12, 0.3),
        [0x8ebbd7, 0xe9a9bd, 0xe7cb81][i],
        [x, height + 0.35, frontZ + 0.12]
      );
    });
  }

  // 月光花園：彎月、花叢和暖色小燈。
  else if (label.includes("月光花園")) {
    const moon = add(
      new THREE.TorusGeometry(0.3, 0.075, 10, 28, Math.PI * 1.5),
      0xffdf91,
      [0, roofY, 0]
    );
    moon.rotation.z = -Math.PI / 2;

    [-0.55, 0, 0.55].forEach((x, i) => {
      flower(
        x,
        0.55,
        frontZ + 0.2,
        [0xe9a8bd, 0xffdf9c, 0xb9d9d1][i],
        0.85
      );
    });
  }

  // 雲朵旅宿：大型雲朵與懸掛星星。
  else if (label.includes("雲朵旅宿")) {
    cloud(-0.3, roofY, 0, 1.0);
    cloud(0.35, roofY + 0.13, 0.08, 0.85);

    [-0.42, 0.42].forEach((x, i) => {
      add(
        new THREE.OctahedronGeometry(0.12, 0),
        0xffdf91,
        [x, height + 0.65, frontZ + 0.12]
      );
    });
  }
}

 
function createPropertyMarker(tileGroup, index) {
  const house = new THREE.Group();

  // 房子固定在棋格中央
  house.position.set(0, 0.24, 0);
  house.scale.setScalar(0.54);

  const bodyMaterial = new THREE.MeshStandardMaterial({
    color: 0xfffaf2,
    roughness: 0.86
  });

  const roofMaterial = new THREE.MeshStandardMaterial({
    color: PROPERTY_ROOF_COLORS[PROPERTY_TILE_INDICES.indexOf(index)],
    roughness: 0.82
  });

  const trimMaterial = new THREE.MeshStandardMaterial({
    color: 0xc9b5a5,
    roughness: 0.86
  });

  const body = new THREE.Mesh(
    new THREE.BoxGeometry(0.66, 0.56, 0.62),
    bodyMaterial
  );

  body.position.y = 0.34;
  body.castShadow = true;
  house.add(body);

  const roof = new THREE.Mesh(
    new THREE.ConeGeometry(0.55, 0.42, 4),
    roofMaterial
  );

  roof.rotation.y = Math.PI / 4;
  roof.position.y = 0.82;
  roof.castShadow = true;
  house.add(roof);

  const levelMarkers = new THREE.Group();

  const levelMarkerMaterial = new THREE.MeshStandardMaterial({
    color: 0xf3cb67,
    metalness: 0.12,
    roughness: 0.48
  });

  [-0.2, 0, 0.2].forEach((x, level) => {
    const marker = new THREE.Mesh(
      new THREE.SphereGeometry(0.075, 12, 10),
      levelMarkerMaterial
    );

    marker.position.set(x, 1.04, 0.04);
    marker.visible = false;
    levelMarkers.add(marker);
  });

  house.add(levelMarkers);

  const door = new THREE.Mesh(
    new THREE.BoxGeometry(0.16, 0.28, 0.035),
    trimMaterial
  );

  door.position.set(0, 0.14, 0.327);
  house.add(door);

  const windowMaterial = new THREE.MeshStandardMaterial({
    color: 0xc5e4ed,
    emissive: 0x8bb8c8,
    emissiveIntensity: 0.08,
    roughness: 0.55
  });
  nightWindowMaterials.push({
  material: windowMaterial,
  dayEmissive: new THREE.Color(0x8bb8c8),
  dayIntensity: 0.08,
  propertyIndex: index
});

  [-0.2, 0.2].forEach((x) => {
    const windowMesh = new THREE.Mesh(
      new THREE.BoxGeometry(0.13, 0.13, 0.035),
      windowMaterial
    );

    windowMesh.position.set(x, 0.42, 0.327);
    house.add(windowMesh);
  });

  const signMaterial = new THREE.SpriteMaterial({
    map: createPropertySignTexture("待售"),
    transparent: true,
    depthTest: true
  });

  const sign = new THREE.Sprite(signMaterial);
  sign.position.set(0, 1.27, 0);
  sign.scale.set(0.58, 0.17, 1);
  house.add(sign);

  tileGroup.add(house);

  propertyVisuals.set(index, {
    house,
    roof,
    roofMaterial,
    levelMarkers,
    sign,
    signMaterial
  });
}
function updatePropertyVisual(index) {
  const visual = propertyVisuals.get(index);
  if (!visual) return;

  const property = state.properties.get(index) || {
    ownerId: null,
    level: 0
  };

  const owner = state.players.find(
    player => player.id === property.ownerId
  );

  // 未購買使用地產預設色，購買後使用角色專屬色。
  const roofColor = owner
    ? CHARACTER_COLORS[owner.character]
    : PROPERTY_ROOF_COLORS[PROPERTY_TILE_INDICES.indexOf(index)];

  visual.roofMaterial.color.setHex(roofColor);

   // 房屋升級只增加高度，寬度與深度固定。
  const level = owner ? property.level : 0;

  const heightScale =
    level <= 1 ? 1 :
    level === 2 ? 1.15 : 1.30;

  visual.house.scale.set(
    0.54,
    0.54 * heightScale,
    0.54
  );

  // 屋頂不可再另外放大，避免超出棋格。
  visual.roof.scale.set(1, 1, 1);

  // 顯示目前房屋等級。
  visual.levelMarkers.children.forEach((marker, i) => {
    marker.visible = i < level;
  });

  // 顯示擁有者及房屋狀態。
  const label = owner
    ? `${owner.shortName} Lv.${property.level}`
    : "待售";

  const bg = !owner
    ? "#f5f1ea"
    : owner.character === "cinnamoroll"
      ? "#e2f1f7"
      : "#f5ecd2";

  const oldTexture = visual.signMaterial.map;

  visual.signMaterial.map = createPropertySignTexture(label, bg);
  visual.signMaterial.needsUpdate = true;

  if (oldTexture) oldTexture.dispose();
}

function updateAllPropertyVisuals() {
  PROPERTY_TILE_INDICES.forEach(index => {
    updatePropertyVisual(index);
  });
}
// ============================================
// 星光小鎮 360 度城市擴建
// ============================================

function createFourDirectionCity() {
  const roadMat = new THREE.MeshStandardMaterial({
    color: 0x8999a2,
    roughness: 0.94
  });

  const sidewalkMat = new THREE.MeshStandardMaterial({
    color: 0xe8dfd5,
    roughness: 0.9
  });

  const grassMat = new THREE.MeshStandardMaterial({
    color: 0xa9c995,
    roughness: 0.95
  });

  const wallColors = [
    0xfff0df, 0xe9f3f5, 0xf5e8f0,
    0xf2eddb, 0xe8e6f5, 0xf6e5d5
  ];

  const roofColors = [
    0x8db9d4, 0xe5a5b9, 0x9bc5a5,
    0xe4c77d, 0xa99acb, 0xd99478
  ];

  // 四個方向的延伸道路。
  [
    { size: [1.35, 0.08, 29], pos: [-18.4, -0.16, 0] },
    { size: [1.35, 0.08, 29], pos: [18.4, -0.16, 0] },
    { size: [37, 0.08, 1.35], pos: [0, -0.16, 18.5] },
    { size: [37, 0.08, 1.35], pos: [0, -0.16, -35.5] }
  ].forEach(({ size, pos }) => {
    addBox(boardGroup, size, pos, roadMat);
  });

  // 人行道。
  [
    [-17.45, 0], [-19.35, 0],
    [17.45, 0], [19.35, 0]
  ].forEach(([x, z]) => {
    addBox(
      boardGroup,
      [0.38, 0.055, 29],
      [x, -0.105, z],
      sidewalkMat
    );
  });

  addBox(
    boardGroup,
    [37, 0.055, 0.38],
    [0, -0.105, 17.55],
    sidewalkMat
  );

  addBox(
    boardGroup,
    [37, 0.055, 0.38],
    [0, -0.105, -34.55],
    sidewalkMat
  );

  // 連接中央城鎮和左右街區。
  [-11, 11].forEach(z => {
    [-15.75, 15.75].forEach(x => {
      addBox(
        boardGroup,
        [5.3, 0.08, 1.25],
        [x, -0.15, z],
        roadMat
      );
    });
  });
  
  // ============================================
// 精緻主題店面：咖啡廳、花店、甜點店、書店等
// ============================================

const districtProfiles = [
  { label: "雲朵咖啡", kind: "cafe", accent: 0xd99bb5 },
  { label: "星星花店", kind: "flower", accent: 0x9fc99e },
  { label: "藍天書屋", kind: "book", accent: 0x91bad8 },

  { label: "布丁甜點", kind: "dessert", accent: 0xe6bf73 },
  { label: "月光選物", kind: "shop", accent: 0xaaa0cb },
  { label: "星星文具", kind: "shop", accent: 0xd995aa },

  { label: "棉花糖冰店", kind: "dessert", accent: 0x91c8d9 },
  { label: "彩虹雜貨", kind: "shop", accent: 0xd6a5bd },
  { label: "午茶麵包", kind: "bakery", accent: 0xd9a16e },

  { label: "月亮紀念品", kind: "shop", accent: 0xa99acb },
  { label: "星光玩具", kind: "toy", accent: 0xe5b6c6 },
  { label: "森林小食", kind: "cafe", accent: 0x98bd91 }
];

let districtProfileIndex = 0;
// 專門製作四周商店街的招牌。
function makeDistrictBuildingLabel(label) {
  const canvas = document.createElement("canvas");
  canvas.width = 512;
  canvas.height = 128;

  const context = canvas.getContext("2d");
  if (!context) return null;

  context.fillStyle = "#fffaf3";
  context.beginPath();
  context.roundRect(8, 8, 496, 112, 28);
  context.fill();

  context.strokeStyle = "rgba(190,180,176,.65)";
  context.lineWidth = 6;
  context.stroke();

  context.fillStyle = "#624c5c";
  context.font = "bold 58px 'Microsoft JhengHei', sans-serif";
  context.textAlign = "center";
  context.textBaseline = "middle";
  context.fillText(label, 256, 67);

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;

  return texture;
}
function createDistrictBuilding(
  x, z, rotation, wallColor, roofColor, height = 2.8
) {
  
  // 記錄目前建立到第幾間街區建築。
const currentDistrictIndex = districtProfileIndex;

// 南側連續四間建築，作為新增的四間可購買房產。
const isAdditionalProperty =
  currentDistrictIndex >= 7 && currentDistrictIndex <= 10;

// 對應新增的四個棋盤房產編號。
const mappedPropertyIndex = isAdditionalProperty
  ? PROPERTY_TILE_INDICES[8 + currentDistrictIndex - 7]
  : null;

// 只有新增的四間房產使用棋盤房產名稱。
// 其他八間保留原本的裝飾店名稱。
const profile = {
  ...districtProfiles[currentDistrictIndex],
  label: isAdditionalProperty
    ? PROPERTY_NAMES[8 + currentDistrictIndex - 7]
    : districtProfiles[currentDistrictIndex].label
};

districtProfileIndex += 1;

  const building = new THREE.Group();
  building.position.set(x, -0.23, z);
  building.rotation.y = rotation;

  const width = 3.25;
  const depth = 2.85;
  const frontZ = depth / 2;

  const wallMaterial = new THREE.MeshStandardMaterial({
    color: wallColor,
    roughness: 0.84
  });

  const accentMaterial = new THREE.MeshStandardMaterial({
    color: profile.accent,
    roughness: 0.72
  });

  const creamMaterial = new THREE.MeshStandardMaterial({
    color: 0xfff8ed,
    roughness: 0.82
  });

  // 建築底座。
  addBox(
    building,
    [width + 0.42, 0.16, depth + 0.42],
    [0, 0.12, 0],
    new THREE.MeshStandardMaterial({
      color: 0xa6c89b,
      roughness: 0.92
    })
  );

  // 主體牆面。
  const body = new THREE.Mesh(
    new THREE.BoxGeometry(width, height, depth),
    wallMaterial
  );

  body.position.y = height / 2 + 0.18;
  body.castShadow = true;
  body.receiveShadow = true;
  building.add(body);

  // 屋頂立體檐口。
  addBox(
    building,
    [width + 0.3, 0.16, depth + 0.3],
    [0, height + 0.18, 0],
    creamMaterial
  );

  // 彩色屋頂。
  const roof = new THREE.Mesh(
    new THREE.BoxGeometry(width + 0.12, 0.2, depth + 0.12),
    new THREE.MeshStandardMaterial({
      color: roofColor,
      roughness: 0.72
    })
  );

  roof.position.y = height + 0.34;
  roof.castShadow = true;
  building.add(roof);

  // 正面左右立柱，讓外觀有立面層次。
  [-1, 1].forEach(side => {
    addBox(
      building,
      [0.13, height - 0.2, 0.13],
      [side * 1.52, height / 2 + 0.18, frontZ + 0.035],
      accentMaterial
    );
  });

  // 大面積玻璃櫥窗。
  const windowMaterial = new THREE.MeshStandardMaterial({
    color: 0xc5e2e8,
    emissive: 0x8eb9c2,
    emissiveIntensity: 0.06,
    metalness: 0.08,
    roughness: 0.28
  });

 nightWindowMaterials.push({
  material: windowMaterial,
  dayEmissive: new THREE.Color(0x8eb9c2),
  dayIntensity: 0.06,
  ...(mappedPropertyIndex !== null
    ? { propertyIndex: mappedPropertyIndex }
    : {})
});

  [-0.98, 0.98].forEach(wx => {
    // 白色窗框。
    addBox(
      building,
      [0.88, 0.92, 0.12],
      [wx, 1.2, frontZ + 0.055],
      creamMaterial
    );

    // 玻璃。
    const pane = new THREE.Mesh(
      new THREE.BoxGeometry(0.72, 0.76, 0.035),
      windowMaterial
    );

    pane.position.set(wx, 1.2, frontZ + 0.125);
    building.add(pane);

    // 十字窗格。
    addBox(
      building,
      [0.045, 0.76, 0.045],
      [wx, 1.2, frontZ + 0.15],
      creamMaterial
    );

    addBox(
      building,
      [0.72, 0.045, 0.045],
      [wx, 1.2, frontZ + 0.15],
      creamMaterial
    );

    // 櫥窗裡的展示架。
    addBox(
      building,
      [0.65, 0.1, 0.28],
      [wx, 0.82, frontZ - 0.25],
      accentMaterial
    );

    // 展示商品。
    [0xd9a5ba, 0xe5c77d, 0x9fc7b1].forEach((color, i) => {
      const product = new THREE.Mesh(
        new THREE.BoxGeometry(0.13, 0.2, 0.13),
        new THREE.MeshStandardMaterial({ color, roughness: 0.65 })
      );

      product.position.set(
        wx - 0.2 + i * 0.2,
        0.97,
        frontZ - 0.24
      );

      building.add(product);
    });

    // 窗台。
    addBox(
      building,
      [0.98, 0.1, 0.22],
      [wx, 0.69, frontZ + 0.11],
      accentMaterial
    );
  });

  // 中央玻璃入口。
  addBox(
    building,
    [0.72, 1.32, 0.12],
    [0, 0.75, frontZ + 0.06],
    accentMaterial
  );

  const doorGlassMaterial = new THREE.MeshStandardMaterial({
    color: 0xb9dce3,
    emissive: 0x729eac,
    emissiveIntensity: 0.08,
    roughness: 0.3
  });

  nightWindowMaterials.push({
  material: doorGlassMaterial,
  dayEmissive: new THREE.Color(0x729eac),
  dayIntensity: 0.08,
  ...(mappedPropertyIndex !== null
    ? { propertyIndex: mappedPropertyIndex }
    : {})
});
  const doorGlass = new THREE.Mesh(
    new THREE.BoxGeometry(0.55, 1.13, 0.035),
    doorGlassMaterial
  );

  doorGlass.position.set(0, 0.77, frontZ + 0.135);
  building.add(doorGlass);

  // 門把。
  const doorKnob = new THREE.Mesh(
    new THREE.SphereGeometry(0.055, 12, 10),
    new THREE.MeshStandardMaterial({
      color: 0xe3c47e,
      metalness: 0.5,
      roughness: 0.35
    })
  );

  doorKnob.position.set(0.2, 0.72, frontZ + 0.18);
  building.add(doorKnob);

  // 店面實體招牌，不再漂浮在屋頂上。
  const signY = Math.min(height - 0.5, 2.1);

  addBox(
    building,
    [2.65, 0.55, 0.16],
    [0, signY, frontZ + 0.09],
    accentMaterial
  );

  const signTexture = makeDistrictBuildingLabel(profile.label);

  if (signTexture) {
    const signFace = new THREE.Mesh(
      new THREE.PlaneGeometry(2.48, 0.4),
      new THREE.MeshBasicMaterial({
        map: signTexture,
        transparent: true,
        side: THREE.DoubleSide,
        toneMapped: false
      })
    );

    signFace.position.set(0, signY, frontZ + 0.18);
    building.add(signFace);
  }

  // 彩色遮雨棚。
  addBox(
    building,
    [3.65, 0.15, 0.68],
    [0, 1.57, frontZ + 0.38],
    accentMaterial
  );

  // 遮雨棚下緣的奶油白與主題色條紋。
  for (let i = 0; i < 9; i++) {
    addBox(
      building,
      [0.39, 0.15, 0.09],
      [-1.6 + i * 0.4, 1.45, frontZ + 0.72],
      i % 2 === 0 ? creamMaterial : accentMaterial
    );
  }

  // 棚下小吊燈。
  for (let i = 0; i < 5; i++) {
    const bulb = new THREE.Mesh(
      new THREE.SphereGeometry(0.075, 12, 10),
      new THREE.MeshStandardMaterial({
        color: 0xfff0bf,
        emissive: 0xffd98a,
        emissiveIntensity: 0.22
      })
    );

    bulb.position.set(-1.2 + i * 0.6, 1.32, frontZ + 0.43);
    building.add(bulb);
  }

  // 花盆裝飾。
  [-1.5, 1.5].forEach(px => {
    const pot = new THREE.Mesh(
      new THREE.CylinderGeometry(0.16, 0.12, 0.28, 12),
      new THREE.MeshStandardMaterial({ color: 0xc58e83 })
    );

    pot.position.set(px, 0.28, frontZ + 0.95);
    building.add(pot);

    const plant = new THREE.Mesh(
      new THREE.SphereGeometry(0.22, 14, 12),
      new THREE.MeshStandardMaterial({
        color: 0x9fc99e,
        roughness: 0.9
      })
    );

    plant.position.set(px, 0.55, frontZ + 0.95);
    plant.scale.set(1, 1.2, 1);
    building.add(plant);
  });

  // 咖啡廳、甜點店、茶屋、麵包店提供戶外座位。
  if (["cafe", "dessert", "tea", "bakery"].includes(profile.kind)) {
    [-1.0, 1.0].forEach(tx => {
      const table = new THREE.Group();
      table.position.set(tx, 0, frontZ + 1.75);
      building.add(table);

      const tableTop = new THREE.Mesh(
        new THREE.CylinderGeometry(0.4, 0.4, 0.1, 24),
        creamMaterial
      );

      tableTop.position.y = 0.78;
      table.add(tableTop);

      const tableLeg = new THREE.Mesh(
        new THREE.CylinderGeometry(0.07, 0.1, 0.72, 10),
        accentMaterial
      );

      tableLeg.position.y = 0.38;
      table.add(tableLeg);

      // 兩張小椅子。
      [-0.5, 0.5].forEach(cx => {
        const chair = new THREE.Group();
        chair.position.set(cx, 0, 0.35);
        table.add(chair);

        addBox(
          chair,
          [0.34, 0.09, 0.34],
          [0, 0.43, 0],
          accentMaterial
        );

        addBox(
          chair,
          [0.34, 0.38, 0.09],
          [0, 0.63, -0.13],
          accentMaterial
        );
      });

      // 桌上的小咖啡杯。
      const cup = new THREE.Mesh(
        new THREE.CylinderGeometry(0.085, 0.07, 0.13, 14),
        new THREE.MeshStandardMaterial({
          color: 0xfffaf3,
          roughness: 0.4
        })
      );

      cup.position.set(0, 0.88, 0);
      table.add(cup);
    });
  }

  // 花店額外增加門口花架。
  if (profile.kind === "flower") {
    for (let i = 0; i < 3; i++) {
      const pot = new THREE.Mesh(
        new THREE.CylinderGeometry(0.15, 0.11, 0.3, 12),
        accentMaterial
      );

      pot.position.set(-1 + i, 0.3, frontZ + 1.15);
      building.add(pot);

      const blossom = new THREE.Mesh(
        new THREE.SphereGeometry(0.2, 12, 10),
        new THREE.MeshStandardMaterial({
          color: [0xe9a8bd, 0xf2d58d, 0xa9cfaa][i]
        })
      );

      blossom.position.set(-1 + i, 0.58, frontZ + 1.15);
      building.add(blossom);
    }
  }
  
  // 新增四間特色房產的獨立光源。
if (mappedPropertyIndex !== null) {
  const cityGlowLight = new THREE.PointLight(
    0xffd98a,
    0,
    7,
    1.7
  );

  cityGlowLight.position.set(0, 1.45, depth / 2 + 1.1);
  building.add(cityGlowLight);

  cityPropertyVisuals.set(mappedPropertyIndex, {
    glowLight: cityGlowLight,
    accentMaterial
  });
}
// 街區主題店面也使用相同的名稱特色裝飾。
addPropertyThemeDecor(
  building,
  profile.label,
  width,
  depth,
  height
);

boardGroup.add(building);
}
// 北側：對應棋盤北邊四間房產。
[
  [-12, 0xfff0df, 0x8db9d4, 2.5],
  [-4, 0xf5e8f0, 0xe5a5b9, 3.1],
  [4, 0xf2eddb, 0x9bc5a5, 2.7],
  [12, 0xfff0df, 0xe4c77d, 2.8]
].forEach(([x, wall, roof, height]) => {
  createDistrictBuilding(x, -41, 0, wall, roof, height);
});

// 東側：對應棋盤右邊三間房產。
[
  [-8, 0xfff0df, 0xd99478, 2.7],
  [0, 0xe9f3f5, 0x8db9d4, 3.2],
  [8, 0xf6e5d5, 0xe4c77d, 2.6]
].forEach(([z, wall, roof, height]) => {
  createDistrictBuilding(24, z, -Math.PI / 2, wall, roof, height);
});

// 南側：對應棋盤下邊四間房產。
[
  [12, 0xf5e8f0, 0xe5a5b9, 2.5],
  [4, 0xe9f3f5, 0x9bc5a5, 2.35],
  [-4, 0xf2eddb, 0xe4c77d, 2.7],
  [-12, 0xfff0df, 0x8db9d4, 2.5]
].forEach(([x, wall, roof, height]) => {
  createDistrictBuilding(x, 24, Math.PI, wall, roof, height);
});

// 西側：對應棋盤左邊的一間房產。
createDistrictBuilding(
  -24, 0, Math.PI / 2,
  0xf6e5d5, 0xd99478, 2.5
);

  // 兩側小公園的樹木。
  function createCityTree(x, z, phase) {
    const tree = new THREE.Group();
    tree.position.set(x, -0.2, z);

    const trunk = new THREE.Mesh(
      new THREE.CylinderGeometry(0.12, 0.17, 0.9, 10),
      new THREE.MeshStandardMaterial({ color: 0xb99b83 })
    );

    trunk.position.y = 0.45;
    tree.add(trunk);

    const crownMaterial = new THREE.MeshStandardMaterial({
      color: 0xbcd5b2,
      roughness: 0.94
    });

    [
      [0, 1.15, 0, 0.8],
      [-0.38, 1.0, 0.05, 0.58],
      [0.38, 1.0, -0.05, 0.58]
    ].forEach(([tx, ty, tz, scale]) => {
      const crown = new THREE.Mesh(
        new THREE.SphereGeometry(0.65, 14, 12),
        crownMaterial
      );

      crown.position.set(tx, ty, tz);
      crown.scale.setScalar(scale);
      tree.add(crown);
    });

    boardGroup.add(tree);

    sceneryAnimations.push({
      object: tree,
      kind: "sway",
      phase,
      amplitude: 0.025
    });
  }

  [
    [-29, -12], [-29, 12],
    [29, -12], [29, 12],
    [-15, 30], [15, 30],
    [-15, -45], [15, -45]
  ].forEach(([x, z], i) => {
    createCityTree(x, z, i * 0.8);
  });

  // 前方公園：小池塘。
  const pondWater = new THREE.Mesh(
    new THREE.CylinderGeometry(2.3, 2.3, 0.09, 48),
    new THREE.MeshStandardMaterial({
      color: 0x85c9dd,
      roughness: 0.25,
      metalness: 0.08
    })
  );

  pondWater.position.set(0, -0.12, 31);
  boardGroup.add(pondWater);

  const pondRim = new THREE.Mesh(
    new THREE.TorusGeometry(2.35, 0.13, 10, 48),
    new THREE.MeshStandardMaterial({
      color: 0xf5e8df,
      roughness: 0.8
    })
  );

  pondRim.rotation.x = Math.PI / 2;
  pondRim.position.set(0, -0.035, 31);
  boardGroup.add(pondRim);

  // 東側：公車站棚。
  const busStop = new THREE.Group();
  busStop.position.set(29, -0.15, 0);
  boardGroup.add(busStop);

  [-1.4, 1.4].forEach(x => {
    const post = new THREE.Mesh(
      new THREE.BoxGeometry(0.12, 2.0, 0.12),
      new THREE.MeshStandardMaterial({ color: 0xa8b8bd })
    );

    post.position.set(x, 1.0, 0);
    busStop.add(post);
  });

  const shelterRoof = new THREE.Mesh(
    new THREE.BoxGeometry(3.3, 0.18, 1.8),
    new THREE.MeshStandardMaterial({ color: 0x8ebbd7 })
  );

  shelterRoof.position.y = 2.05;
  busStop.add(shelterRoof);

  const busBench = new THREE.Mesh(
    new THREE.BoxGeometry(2.0, 0.14, 0.48),
    new THREE.MeshStandardMaterial({ color: 0xc99b7b })
  );

  busBench.position.set(0, 0.58, 0);
  busStop.add(busBench);
}
// 建立遊樂設施的彩色 LED 燈泡。
function addRideLEDBulb(parent, x, y, z, phase = 0, size = 0.085) {
  const material = new THREE.MeshStandardMaterial({
    color: 0xffffff,
    emissive: 0xffffff,
    emissiveIntensity: 0.03,
    roughness: 0.25,
    toneMapped: false
  });

  const bulb = new THREE.Mesh(
    new THREE.SphereGeometry(size, 12, 10),
    material
  );

  bulb.position.set(x, y, z);
  parent.add(bulb);

  rideLedBulbs.push({ material, phase });

  return bulb;
}
// 建立 5×5 外圈路線、房產小屋、中央平台與外圍裝飾。
function buildBoard() {
  boardGroup = new THREE.Group();
  scene.add(boardGroup);
  boardTileGroups = [];
  hemisphereLight = new THREE.HemisphereLight(DAY_HEMISPHERE_COLOR, DAY_GROUND_COLOR, 1.15);
  scene.add(hemisphereLight);

  sunLight = new THREE.DirectionalLight(DAY_SUN_COLOR, 2.05);
  sunLight.position.copy(DAY_SUN_POSITION);
  sunLight.castShadow = true;
  sunLight.shadow.mapSize.set(2048, 2048);
  sunLight.shadow.camera.left = -18;
  sunLight.shadow.camera.right = 18;
  sunLight.shadow.camera.top = 18;
  sunLight.shadow.camera.bottom = -18;
  sunLight.shadow.camera.near = 0.5;
  sunLight.shadow.camera.far = 42;
  scene.add(sunLight);

  const ground = new THREE.Mesh(new THREE.PlaneGeometry(160, 160), materials.cityGround);
  ground.rotation.x = -Math.PI / 2;
  ground.position.y = -0.23;
  ground.receiveShadow = true;
  boardGroup.add(ground);

  route.forEach((point, index) => {

    const tile = new THREE.Group();
    tile.userData.boardIndex = index;

    boardTileGroups.push(tile);
    tile.position.set(point.x, 0, point.z);
    const tileData = TILE_BY_INDEX.get(index);
    const tileColor = new THREE.MeshStandardMaterial({
      color: new THREE.Color(tileData.color),
      roughness: 0.76,
    });
    addBox(tile, [1.98, 0.36, 1.98], [0, 0, 0], tileColor);
    const surfaceMaterial = new THREE.MeshStandardMaterial({
      map: createTileTexture(tileData),
      roughness: 0.76,
    });
    if (index === 0) startTileSurfaceMaterial = surfaceMaterial;
    const tileMesh = addBox(tile, [1.76, 0.055, 1.76], [0, 0.208, 0], surfaceMaterial);
    tileMesh.name = `tileMesh-${index}`;
    if (tileData.type === "property") createPropertyMarker(tile, index);

    boardGroup.add(tile);
  });

  // 以薄光環柔和標示目前格位，並保持在棋格頂面上方避免閃爍。
  activeTileAura = new THREE.Mesh(
    new THREE.RingGeometry(0.94, 1.08, 48),
    new THREE.MeshBasicMaterial({
      color: 0xe7d7ad,
      transparent: true,
      opacity: 0.32,
      depthWrite: false,
      toneMapped: false,
    }),
  );
  activeTileAura.rotation.x = -Math.PI / 2;
  activeTileAura.position.y = PLAYER_SURFACE_Y + 0.008;
  activeTileAura.renderOrder = 2;
  activeTileAura.visible = false;
  boardGroup.add(activeTileAura);

  // 起點的點光源平時關閉，完成一圈時才短暫照亮起點格。
  startTileLight = new THREE.PointLight(0xf4e5bd, 0, 4.8, 2);
  startTileLight.position.set(route[0].x, 1.05, route[0].z);
  boardGroup.add(startTileLight);

  // 中央四格鋪成城市廣場，骰子與噴泉各自保留清楚的展示空間。
  const centerTile = new THREE.Group();
  addBox(centerTile, [5.82, 0.08, 5.82], [0, -0.17, 0], new THREE.MeshStandardMaterial({ color: 0xd6c6d9, roughness: 0.88 }));
  addBox(centerTile, [5.68, 0.04, 5.68], [0, -0.105, 0], new THREE.MeshStandardMaterial({
    color: 0xe7d9ca,
    roughness: 0.82,
  }));
  addBox(centerTile, [5.52, 0.04, 5.52], [0, -0.08, 0], materials.board);
  const plazaStone = new THREE.MeshStandardMaterial({ color: 0xf2e5d7, roughness: 0.84 });
  for (let index = -2; index <= 2; index += 1) {
    addBox(centerTile, [0.07, 0.012, 0.62], [index * 0.95, -0.035, -2.05], plazaStone);
    addBox(centerTile, [0.07, 0.012, 0.62], [index * 0.95, -0.035, 2.05], plazaStone);
    addBox(centerTile, [0.62, 0.012, 0.07], [-2.05, -0.035, index * 0.95], plazaStone);
    addBox(centerTile, [0.62, 0.012, 0.07], [2.05, -0.035, index * 0.95], plazaStone);
  }
  boardGroup.add(centerTile);
  createDice();
  createEnvironmentDecorations();
  createFourDirectionCity();
  createNightStarField();
  fireworksGroup = new THREE.Group();
  scene.add(fireworksGroup);
  console.info("7×7 棋盤外圈 24 格；十二個地產格：", PROPERTY_TILE_INDICES);
  resetCamera();
}

// 在棋盤外圍草地放置低矮多邊形樹、灌木和小花，與路線保持距離。
function createEnvironmentDecorations() {
  sceneryAnimations = [];

  const trunkMaterial = new THREE.MeshStandardMaterial({ color: 0xb99b83, roughness: 0.92 });
  const foliageMaterials = [
    new THREE.MeshStandardMaterial({ color: 0xc5d9bd, roughness: 0.92 }),
    new THREE.MeshStandardMaterial({ color: 0xd1e2c8, roughness: 0.92 }),
    new THREE.MeshStandardMaterial({ color: 0xb9d2c0, roughness: 0.92 }),
  ];
  const flowerMaterials = [
    new THREE.MeshStandardMaterial({ color: 0xe9cbd7, roughness: 0.8 }),
    new THREE.MeshStandardMaterial({ color: 0xf0e2bd, roughness: 0.8 }),
    new THREE.MeshStandardMaterial({ color: 0xd2e4e9, roughness: 0.8 }),
    new THREE.MeshStandardMaterial({ color: 0xe5e0ef, roughness: 0.8 }),
  ];
  const flowerCenterMaterial = new THREE.MeshStandardMaterial({ color: 0xe8d4a8, roughness: 0.8 });
  const pathMaterial = new THREE.MeshStandardMaterial({ color: 0x9eb4c0, roughness: 0.94 });
  const pathMarkMaterial = new THREE.MeshStandardMaterial({ color: 0xf9f4e9, roughness: 0.9 });

  // 一圈柔和石板步道，讓棋盤看起來像小鎮中的立體遊戲地圖。
  const pathY = -0.145;
  [
    { size: [18.4, 0.065, 0.78], pos: [0, pathY, -8.25] },
    { size: [18.4, 0.065, 0.78], pos: [0, pathY, 8.25] },
    { size: [0.78, 0.065, 18.4], pos: [-8.25, pathY, 0] },
    { size: [0.78, 0.065, 18.4], pos: [8.25, pathY, 0] },
  ].forEach(({ size, pos }) => addBox(boardGroup, size, pos, pathMaterial));

  // 步道上點綴小小的奶油白石磚，不使用強烈發光的路線效果。
  for (let step = -5; step <= 5; step += 1) {
    [-8.25, 8.25].forEach((z) => {
      addBox(boardGroup, [0.22, 0.018, 0.055], [step * 1.08, -0.105, z], pathMarkMaterial);
    });
    [-8.25, 8.25].forEach((x) => {
      addBox(boardGroup, [0.055, 0.018, 0.22], [x, -0.105, step * 1.08], pathMarkMaterial);
    });
  }

  // 外圈道路以外的商店與街區建築，與 7×7 棋格保持明確距離。
  const buildingConfigs = [
    { x: -10.55, z: -10.55, width: 2.15, depth: 1.9, height: 2.45, body: 0xfff5e8, roof: 0x79b8d2, accent: 0xf1d6e0, label: "雲朵咖啡", style: "shop" },
    { x: 10.55, z: -10.55, width: 2.0, depth: 1.9, height: 2.8, body: 0xfff5df, roof: 0xd7a64e, accent: 0xf3db9d, label: "布丁甜點", style: "gable" },
    { x: -10.55, z: 10.55, width: 2.05, depth: 1.9, height: 2.55, body: 0xfff2ee, roof: 0xd984a1, accent: 0xd4e7d8, label: "星星郵局", style: "shop" },
    { x: 10.55, z: 10.55, width: 2.0, depth: 1.9, height: 3.15, body: 0xf6f0ff, roof: 0x9383bd, accent: 0xe8d8de, label: "月光旅店", style: "gable" },
    { x: -10.75, z: -4.45, width: 2.0, depth: 1.8, height: 2.3, body: 0xfff6e8, roof: 0xdf9a71, accent: 0xf3d9bd, label: "星星麵包", style: "shop" },
    { x: 10.75, z: -4.45, width: 1.95, depth: 1.8, height: 2.65, body: 0xfff5ec, roof: 0x8db99a, accent: 0xd3e7d5, label: "薄荷花店", style: "shop" },
    { x: -10.75, z: 4.45, width: 1.95, depth: 1.8, height: 2.55, body: 0xf5f8ff, roof: 0x789fd1, accent: 0xd8e3f4, label: "藍天書店", style: "gable" },
    { x: 10.75, z: 4.45, width: 2.0, depth: 1.8, height: 2.25, body: 0xfff1f0, roof: 0xd78391, accent: 0xf0d4db, label: "彩虹雜貨", style: "shop" },
  ];

  const avenueMaterial = new THREE.MeshStandardMaterial({ color: 0x788c99, roughness: 0.93 });
  const avenueLineMaterial = new THREE.MeshStandardMaterial({ color: 0xffe6a8, roughness: 0.85 });
  [
    { size: [27.2, 0.07, 0.92], pos: [0, -0.16, -13.1] },
    { size: [27.2, 0.07, 0.92], pos: [0, -0.16, 13.1] },
    { size: [0.92, 0.07, 27.2], pos: [-13.1, -0.16, 0] },
    { size: [0.92, 0.07, 27.2], pos: [13.1, -0.16, 0] },
  ].forEach(({ size, pos }) => addBox(boardGroup, size, pos, avenueMaterial));
  for (let mark = -5; mark <= 5; mark += 1) {
    [-13.1, 13.1].forEach((z) => addBox(boardGroup, [0.58, 0.012, 0.055], [mark * 2.2, -0.116, z], avenueLineMaterial));
    [-13.1, 13.1].forEach((x) => addBox(boardGroup, [0.055, 0.012, 0.58], [x, -0.116, mark * 2.2], avenueLineMaterial));
  }

  // 四條短街道把棋盤步道、店家街廓和外環幹道連成同一張城市路網。
  const connectorRoadMaterial = new THREE.MeshStandardMaterial({ color: 0x8798a1, roughness: 0.92 });
  const sidewalkMaterial = new THREE.MeshStandardMaterial({ color: 0xe9e1d6, roughness: 0.9 });
  const roadY = -0.15;
  const connectorOffset = (8.25 + 13.1) / 2;
  const connectorLength = 13.1 - 8.25;
  [
    { horizontal: true, x: -connectorOffset, z: 0 },
    { horizontal: true, x: connectorOffset, z: 0 },
    { horizontal: false, x: 0, z: -connectorOffset },
    { horizontal: false, x: 0, z: connectorOffset },
  ].forEach(({ horizontal, x, z }) => {
    const roadSize = horizontal
      ? [connectorLength, 0.08, 1.35]
      : [1.35, 0.08, connectorLength];
    addBox(boardGroup, roadSize, [x, roadY, z], connectorRoadMaterial);
    [-0.92, 0.92].forEach((side) => {
      const sidewalkSize = horizontal
        ? [connectorLength, 0.05, 0.32]
        : [0.32, 0.05, connectorLength];
      const sidewalkPosition = horizontal
        ? [x, roadY + 0.055, z + side]
        : [x + side, roadY + 0.055, z];
      addBox(boardGroup, sidewalkSize, sidewalkPosition, sidewalkMaterial);
    });
    for (let dash = -1; dash <= 1; dash += 1) {
      if (horizontal) {
        addBox(boardGroup, [0.42, 0.014, 0.055], [x + dash * 1.1, roadY + 0.047, z], avenueLineMaterial);
      } else {
        addBox(boardGroup, [0.055, 0.014, 0.42], [x, roadY + 0.047, z + dash * 1.1], avenueLineMaterial);
      }
    }
  });

  function makeBuildingLabel(label) {
    const canvas = document.createElement("canvas");
    canvas.width = 512;
    canvas.height = 128;
    const context = canvas.getContext("2d");
    if (!context) return null;
    context.fillStyle = "rgba(255,250,243,.96)";
    context.beginPath();
    context.roundRect(8, 8, 496, 112, 38);
    context.fill();
    context.strokeStyle = "rgba(190,180,176,.65)";
    context.lineWidth = 7;
    context.stroke();
    context.fillStyle = "#72828a";
    context.font = "bold 62px 'Microsoft JhengHei', 'Noto Sans TC', sans-serif";
    context.textAlign = "center";
    context.textBaseline = "middle";
    context.fillText(label, 256, 67);
    const texture = new THREE.CanvasTexture(canvas);
    texture.colorSpace = THREE.SRGBColorSpace;
    return texture;
  }

  buildingConfigs.forEach((config, buildingIndex) => {
  const propertyIndex = PROPERTY_TILE_INDICES[buildingIndex];
    const building = new THREE.Group();
    building.position.set(config.x, -0.23, config.z);
    building.rotation.y = Math.atan2(-config.x, -config.z);
    const width = config.width || 1.9;
    const depth = config.depth || 1.6;
    const height = config.height || 2.3;

    const garden = new THREE.Mesh(
      new THREE.BoxGeometry(width + 0.66, 0.08, depth + 0.66),
      new THREE.MeshStandardMaterial({ color: 0x9fc996, roughness: 0.94 }),
    );
    garden.position.y = 0.04;
    garden.receiveShadow = true;
    building.add(garden);

    const bodyMaterial = new THREE.MeshStandardMaterial({ color: config.body, roughness: 0.88 });
    const roofMaterial = new THREE.MeshStandardMaterial({ color: config.roof, roughness: 0.82 });
    const accentMaterial = new THREE.MeshStandardMaterial({ color: config.accent, roughness: 0.82 });
    const body = new THREE.Mesh(new THREE.BoxGeometry(width, height, depth), bodyMaterial);
    body.position.y = height / 2 + 0.08;
    body.castShadow = true;
    body.receiveShadow = true;
    building.add(body);

    const eave = new THREE.Mesh(new THREE.BoxGeometry(width + 0.2, 0.14, depth + 0.2), accentMaterial);
    eave.position.y = height + 0.10;
    building.add(eave);
    if (config.style === "gable") {
      const roof = new THREE.Mesh(new THREE.ConeGeometry(Math.max(width, depth) * 0.72, 0.78, 4), roofMaterial);
      roof.rotation.y = Math.PI / 4;
      roof.position.y = height + 0.54;
      roof.castShadow = true;
      building.add(roof);
    } else {
      const roof = new THREE.Mesh(new THREE.BoxGeometry(width + 0.08, 0.17, depth + 0.08), roofMaterial);
      roof.position.y = height + 0.23;
      roof.castShadow = true;
      building.add(roof);
      const awning = new THREE.Mesh(new THREE.BoxGeometry(width * 0.86, 0.15, 0.42), accentMaterial);
      awning.position.set(0, Math.min(1.65, height * 0.66), depth / 2 + 0.18);
      awning.castShadow = true;
      building.add(awning);
    }

    const door = new THREE.Mesh(
      new THREE.BoxGeometry(0.32, 0.64, 0.055),
      new THREE.MeshStandardMaterial({ color: 0xd8c4b3, roughness: 0.88 }),
    );
    door.position.set(0, 0.45, depth / 2 + 0.04);
    building.add(door);

    const windowMaterial = new THREE.MeshStandardMaterial({ color: 0xc5e2e8, emissive: 0x8eb9c2, emissiveIntensity: 0.07, roughness: 0.52 });
    nightWindowMaterials.push({
  material: windowMaterial,
  dayEmissive: new THREE.Color(0x8eb9c2),
  dayIntensity: 0.06,
  propertyIndex: propertyIndex
});
   // 每間店的兩扇精緻窗戶。
[-width * 0.27, width * 0.27].forEach((x) => {
  const windowY = Math.min(1.05, height * 0.46);

  // 白色窗框。
  const windowFrame = new THREE.Mesh(
    new THREE.BoxGeometry(0.36, 0.42, 0.07),
    new THREE.MeshStandardMaterial({
      color: 0xfffdf7,
      roughness: 0.86
    })
  );

  windowFrame.position.set(x, windowY, depth / 2 + 0.04);
  building.add(windowFrame);

  // 玻璃窗。
  const windowPane = new THREE.Mesh(
    new THREE.BoxGeometry(0.25, 0.31, 0.025),
    windowMaterial
  );

  windowPane.position.set(x, windowY, depth / 2 + 0.085);
  building.add(windowPane);

  // 窗框十字裝飾。
  const windowTrim = new THREE.MeshStandardMaterial({
    color: 0xfff8ed,
    roughness: 0.72
  });

  addBox(
    building,
    [0.035, 0.29, 0.035],
    [x, windowY, depth / 2 + 0.112],
    windowTrim
  );

  addBox(
    building,
    [0.23, 0.035, 0.035],
    [x, windowY, depth / 2 + 0.112],
    windowTrim
  );

  // 窗台花箱。
  const flowerBox = new THREE.Mesh(
    new THREE.BoxGeometry(0.48, 0.12, 0.18),
    new THREE.MeshStandardMaterial({
      color: 0xc58e83,
      roughness: 0.86
    })
  );

  flowerBox.position.set(x, windowY - 0.27, depth / 2 + 0.14);
  building.add(flowerBox);

  // 三種顏色的小花。
  [0xe9a8bd, 0xf2d58d, 0xa9cfaa].forEach((color, flowerIndex) => {
    const flower = new THREE.Mesh(
      new THREE.SphereGeometry(0.065, 10, 8),
      new THREE.MeshStandardMaterial({ color })
    );

    flower.position.set(
      x + (flowerIndex - 1) * 0.13,
      windowY - 0.13,
      depth / 2 + 0.16
    );

    building.add(flower);
  });

  // 高樓的第二層窗戶。
  if (height > 2.7) {
    const upperWindow = windowFrame.clone();
    upperWindow.position.y = Math.min(height - 0.45, 2.05);
    building.add(upperWindow);

    const upperPane = windowPane.clone();
    upperPane.position.y = upperWindow.position.y;
    building.add(upperPane);
  }
});
const signTexture = makeBuildingLabel(config.label);

if (signTexture) {
  const signY = Math.min(1.75, height - 0.28);

  const signFrame = new THREE.Mesh(
    new THREE.BoxGeometry(width * 0.96, 0.44, 0.11),
    accentMaterial
  );

  signFrame.position.set(
    0,
    signY,
    depth / 2 + 0.055
  );

  building.add(signFrame);

  const signFace = new THREE.Mesh(
    new THREE.PlaneGeometry(width * 0.86, 0.32),
    new THREE.MeshBasicMaterial({
      map: signTexture,
      transparent: true,
      side: THREE.DoubleSide,
      toneMapped: false
    })
  );

  signFace.position.set(
    0,
    signY,
    depth / 2 + 0.116
  );

  building.add(signFace);
}

// 建築正面兩側的裝飾立柱。
const facadeTrimMaterial = new THREE.MeshStandardMaterial({
  color: config.accent,
  roughness: 0.76
});

[-1, 1].forEach(side => {
  addBox(
    building,
    [0.085, height - 0.2, 0.08],
    [side * (width * 0.46), height / 2 + 0.04, depth / 2 + 0.025],
    facadeTrimMaterial
  );
});

    const roofBall = new THREE.Mesh(new THREE.SphereGeometry(0.13, 16, 12), accentMaterial);
    roofBall.position.y = height + (config.style === "gable" ? 1.02 : 0.43);
    roofBall.castShadow = true;
    building.add(roofBall);
    // 依房產名稱加入專屬主題裝飾。
addPropertyThemeDecor(
  building,
  config.label,
  width,
  depth,
  height
);

   // 八間特色房產各自的點光源。
const cityGlowLight = new THREE.PointLight(
  0xffd98a,
  0,
  7,
  1.7
);

cityGlowLight.position.set(0, 1.45, depth / 2 + 1.1);
building.add(cityGlowLight);

// 將這間大型房子綁定到棋盤房產編號。
cityPropertyVisuals.set(propertyIndex, {
  glowLight: cityGlowLight,
  accentMaterial
});
    boardGroup.add(building);
  });

  // 廣場中心的大型水池與多層噴泉，骰子固定在廣場右前側避免遮擋。
  const fountain = new THREE.Group();
  fountain.position.set(0, -0.08, 0);
  const stoneMaterial = new THREE.MeshStandardMaterial({ color: 0xd1c4b8, roughness: 0.78 });
  const rimMaterial = new THREE.MeshStandardMaterial({ color: 0xffe6d9, roughness: 0.72 });
  const waterMaterial = new THREE.MeshStandardMaterial({ color: 0x79c6df, roughness: 0.24, metalness: 0.05 });
  const jetMaterial = new THREE.MeshStandardMaterial({ color: 0xc5f0f5, emissive: 0x72bfd2, emissiveIntensity: 0.16, transparent: true, opacity: 0.82, roughness: 0.2 });
  const poolBase = new THREE.Mesh(new THREE.CylinderGeometry(1.72, 1.78, 0.2, 56), stoneMaterial);
  poolBase.position.y = 0.12;
  poolBase.receiveShadow = true;
  fountain.add(poolBase);
  const poolRim = new THREE.Mesh(new THREE.TorusGeometry(1.58, 0.13, 12, 56), rimMaterial);
  poolRim.rotation.x = Math.PI / 2;
  poolRim.position.y = 0.28;
  poolRim.castShadow = true;
  fountain.add(poolRim);
  const poolWater = new THREE.Mesh(new THREE.CylinderGeometry(1.48, 1.48, 0.055, 56), waterMaterial);
  poolWater.position.y = 0.22;
  fountain.add(poolWater);
  const innerTier = new THREE.Mesh(new THREE.CylinderGeometry(0.68, 0.82, 0.24, 40), rimMaterial);
  innerTier.position.y = 0.38;
  innerTier.castShadow = true;
  fountain.add(innerTier);
  const innerWater = new THREE.Mesh(new THREE.CylinderGeometry(0.62, 0.62, 0.045, 40), waterMaterial);
  innerWater.position.y = 0.51;
  fountain.add(innerWater);
  const fountainStem = new THREE.Mesh(new THREE.CylinderGeometry(0.13, 0.2, 0.62, 18), stoneMaterial);
  fountainStem.position.y = 0.82;
  fountain.add(fountainStem);
  const upperBowl = new THREE.Mesh(new THREE.CylinderGeometry(0.43, 0.56, 0.18, 32), rimMaterial);
  upperBowl.position.y = 1.18;
  upperBowl.castShadow = true;
  fountain.add(upperBowl);
  const upperWater = new THREE.Mesh(new THREE.CylinderGeometry(0.38, 0.38, 0.035, 32), waterMaterial);
  upperWater.position.y = 1.29;
  fountain.add(upperWater);
  const fountainTop = new THREE.Mesh(new THREE.SphereGeometry(0.14, 20, 16), new THREE.MeshStandardMaterial({ color: 0xffd987, emissive: 0xe5b45d, emissiveIntensity: 0.12, roughness: 0.38 }));
  fountainTop.position.y = 1.55;
  fountain.add(fountainTop);
  const mainJet = new THREE.Mesh(new THREE.CylinderGeometry(0.018, 0.045, 0.58, 10), jetMaterial);
  mainJet.position.y = 1.87;
  fountain.add(mainJet);
  const sideJetPositions = [[-0.58, 0.38], [0.58, 0.38], [-0.58, -0.38], [0.58, -0.38]];
  sideJetPositions.forEach(([x, z], index) => {
    const jet = new THREE.Mesh(new THREE.CylinderGeometry(0.012, 0.035, 0.36 + (index % 2) * 0.08, 8), jetMaterial);
    jet.position.set(x, 0.66, z);
    fountain.add(jet);
  });
  const outerAccent = new THREE.Mesh(new THREE.TorusGeometry(1.35, 0.025, 8, 56), new THREE.MeshStandardMaterial({ color: 0xf9f4e9, roughness: 0.72 }));
  outerAccent.rotation.x = Math.PI / 2;
  outerAccent.position.y = 0.26;
  fountain.add(outerAccent);
  boardGroup.add(fountain);

  // 小型方形街角花園填入道路連接處旁的街廓，不再放置孤立圓形水池。
  const planterMaterial = new THREE.MeshStandardMaterial({ color: 0x8dbd83, roughness: 0.94 });
  const shrubMaterial = new THREE.MeshStandardMaterial({ color: 0x689b70, roughness: 0.92 });
  [[-11.8, -1.8], [11.8, -1.8], [-11.8, 1.8], [11.8, 1.8]].forEach(([x, z], index) => {
    const park = new THREE.Group();
    park.position.set(x, -0.23, z);
    const lawn = new THREE.Mesh(new THREE.BoxGeometry(1.3, 0.06, 1.05), planterMaterial);
    lawn.position.y = 0.035;
    lawn.receiveShadow = true;
    park.add(lawn);
    [[-0.35, 0.24, -0.2], [0, 0.29, 0.18], [0.36, 0.23, -0.17]].forEach(([px, py, pz], shrubIndex) => {
      const shrub = new THREE.Mesh(new THREE.SphereGeometry(0.22, 12, 10), shrubIndex === index % 3 ? foliageMaterials[index % foliageMaterials.length] : shrubMaterial);
      shrub.position.set(px, py, pz);
      shrub.scale.set(1.2, 0.8, 1);
      shrub.castShadow = true;
      park.add(shrub);
    });
    boardGroup.add(park);
  });

  // 柔和圓球樹冠取代尖銳樹形，色彩以鼠尾草綠、奶油綠為主。
  const treePositions = [
    [-12.0, -7.35], [12.0, 7.35], [-12.0, 7.35], [12.0, -7.35],
  ];
  treePositions.forEach(([x, z], index) => {
    const tree = new THREE.Group();
    tree.position.set(x, -0.2, z);
    const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.16, 0.72, 8), trunkMaterial);
    trunk.position.y = 0.36;
    tree.add(trunk);
    [[0, 0.94, 0, 0.68], [-0.34, 0.82, 0.05, 0.48], [0.34, 0.82, -0.02, 0.48]].forEach(([tx, ty, tz, scale]) => {
      const crown = new THREE.Mesh(new THREE.SphereGeometry(0.58, 14, 12), foliageMaterials[index % foliageMaterials.length]);
      crown.position.set(tx, ty, tz);
      crown.scale.setScalar(scale);
      crown.castShadow = true;
      tree.add(crown);
    });
    boardGroup.add(tree);
    sceneryAnimations.push({ object: tree, kind: "sway", phase: index * 1.3 + 0.4, amplitude: 0.018 });
  });

  // 雲朵裝飾是抽象柔軟雲團，不額外複製角色模型。
  const cloudMaterial = new THREE.MeshStandardMaterial({ color: 0xfffdf8, roughness: 0.94 });
  [
    [-8.25, 2.4, -1.5], [8.2, 2.25, 1.7], [-5.9, 2.9, 8.1], [5.9, 2.7, -8.1],
  ].forEach(([x, y, z], index) => {
    const cloud = new THREE.Group();
    cloud.position.set(x, y, z);
    [[0, 0, 0, 0.42], [-0.34, -0.04, 0, 0.29], [0.34, -0.05, 0.02, 0.31]].forEach(([cx, cy, cz, size]) => {
      const puff = new THREE.Mesh(new THREE.SphereGeometry(size, 16, 12), cloudMaterial);
      puff.position.set(cx, cy, cz);
      puff.scale.y = 0.76;
      cloud.add(puff);
    });
    boardGroup.add(cloud);
    sceneryAnimations.push({ object: cloud, kind: "float", phase: index * 1.7, amplitude: 0.055, baseY: y });
  });

  // 小花圃與奶油色路燈，補足小鎮生活感，但不使用螢光色。
  const flowerGeometry = new THREE.SphereGeometry(0.09, 12, 10);
  const stemGeometry = new THREE.CylinderGeometry(0.018, 0.024, 0.22, 6);
  const flowerPositions = [
    [-8.0, -10.0], [8.0, -10.0], [-8.0, 10.0], [8.0, 10.0],
    [-11.5, -2.2], [11.5, 2.2], [-11.5, 2.2], [11.5, -2.2],
  ];
  flowerPositions.forEach(([x, z], index) => {
    const bed = new THREE.Group();
    bed.position.set(x, -0.19, z);
    for (let bloom = 0; bloom < 4; bloom += 1) {
      const offsetX = (bloom - 1.5) * 0.19;
      const stem = new THREE.Mesh(stemGeometry, trunkMaterial);
      stem.position.set(offsetX, 0.12, (bloom % 2) * 0.13 - 0.06);
      bed.add(stem);
      const petal = new THREE.Mesh(flowerGeometry, flowerMaterials[(index + bloom) % flowerMaterials.length]);
      petal.position.set(offsetX, 0.27 + (bloom % 2) * 0.035, (bloom % 2) * 0.13 - 0.06);
      petal.castShadow = true;
      bed.add(petal);
      const center = new THREE.Mesh(new THREE.SphereGeometry(0.035, 10, 8), flowerCenterMaterial);
      center.position.copy(petal.position);
      bed.add(center);
    }
    boardGroup.add(bed);
    sceneryAnimations.push({ object: bed, kind: "breathe", phase: index * 0.9, amplitude: 0.018 });
  });

  const lampPostMaterial = new THREE.MeshStandardMaterial({ color: 0xc7b9b0, roughness: 0.82 });
  const lampGlowMaterial = new THREE.MeshStandardMaterial({ color: 0xfff4d8, emissive: 0xe9d6a8, emissiveIntensity: 0.16, roughness: 0.42 });
    const lampStarShape = new THREE.Shape();

  for (let point = 0; point < 10; point++) {
    const angle = -Math.PI / 2 + point * Math.PI / 5;
    const radius = point % 2 === 0 ? 0.19 : 0.085;

    const x = Math.cos(angle) * radius;
    const y = Math.sin(angle) * radius;

    if (point === 0) {
      lampStarShape.moveTo(x, y);
    } else {
      lampStarShape.lineTo(x, y);
    }
  }

  lampStarShape.closePath();

  const lampStarGeometry = new THREE.ShapeGeometry(lampStarShape);

  const lampStarMaterial = new THREE.MeshStandardMaterial({
    color: 0xffe39a,
    emissive: 0xffc94d,
    emissiveIntensity: 0.03,
    roughness: 0.45,
    side: THREE.DoubleSide
  });
   [
    [-8.9, -5.5],
    [-8.9, 5.5],
    [8.9, -5.5],
    [8.9, 5.5],
    [-5.5, -8.9],
    [5.5, -8.9],
    [-5.5, 8.9],
    [5.5, 8.9]
  ].forEach(([x, z]) => {
    const lamp = new THREE.Group();
    lamp.position.set(x, -0.17, z);
    const base = new THREE.Mesh(new THREE.CylinderGeometry(0.19, 0.23, 0.12, 12), lampPostMaterial);
    base.position.y = 0.06;
    lamp.add(base);
    const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.055, 0.075, 1.18, 10), lampPostMaterial);
    pole.position.y = 0.68;
    lamp.add(pole);
    const cap = new THREE.Mesh(new THREE.SphereGeometry(0.22, 16, 12), lampGlowMaterial);
    cap.position.y = 1.35;
    lamp.add(cap);
        starLampCaps.push(cap);

    const star = new THREE.Mesh(
      lampStarGeometry,
      lampStarMaterial
    );

    star.position.set(0, 1.67, 0.02);
    lamp.add(star);
    starLampStars.push(star);

    const lampLight = new THREE.PointLight(
  0xffdfa0,
  0,
  7.2,
  1.6
);
    lampLight.position.set(0, 1.42, 0);
    lamp.add(lampLight);
    starLampLights.push(lampLight);
    const top = new THREE.Mesh(new THREE.SphereGeometry(0.07, 12, 10), lampPostMaterial);
    top.position.y = 1.61;
    lamp.add(top);
    boardGroup.add(lamp);
  });
  // 外圍道路的車輛行駛路線。
const carRoadPath = [
  [-12.4, -0.135, -13.1],
  [12.4, -0.135, -13.1],
  [13.1, -0.135, -12.4],
  [13.1, -0.135, 12.4],
  [12.4, -0.135, 13.1],
  [-12.4, -0.135, 13.1],
  [-13.1, -0.135, 12.4],
  [-13.1, -0.135, -12.4]
].map(([x, y, z]) => new THREE.Vector3(x, y, z));

// 建立沿外環道路行駛的小車。
function createMovingCar(color, phase, speed) {
  const car = new THREE.Group();

  const bodyMaterial = new THREE.MeshStandardMaterial({
    color,
    roughness: 0.68
  });

  const glassMaterial = new THREE.MeshStandardMaterial({
    color: 0xbde2ec,
    roughness: 0.28
  });

  const wheelMaterial = new THREE.MeshStandardMaterial({
    color: 0x515866,
    roughness: 0.9
  });

  const body = new THREE.Mesh(
    new THREE.BoxGeometry(1.15, 0.35, 0.64),
    bodyMaterial
  );

  body.position.y = 0.34;
  body.castShadow = true;
  car.add(body);

  const cabin = new THREE.Mesh(
    new THREE.BoxGeometry(0.62, 0.34, 0.52),
    glassMaterial
  );

  cabin.position.set(-0.03, 0.65, 0);
  car.add(cabin);

  const wheels = [];

  [-1, 1].forEach(sideZ => {
    [-0.36, 0.36].forEach(x => {
      const wheel = new THREE.Mesh(
        new THREE.CylinderGeometry(0.14, 0.14, 0.12, 12),
        wheelMaterial
      );

      wheel.rotation.x = Math.PI / 2;
      wheel.position.set(x, 0.15, sideZ * 0.31);

      car.add(wheel);
      wheels.push(wheel);
    });
  });

  // 車頭燈。
  const headlightMaterial = new THREE.MeshStandardMaterial({
    color: 0xfff1c9,
    emissive: 0xffd77a,
    emissiveIntensity: 0.6
  });

  [-0.19, 0.19].forEach(z => {
    const light = new THREE.Mesh(
      new THREE.SphereGeometry(0.055, 10, 8),
      headlightMaterial
    );

    light.position.set(0.59, 0.36, z);
    car.add(light);
  });

  boardGroup.add(car);

  // 車輛動畫交給 updateEnvironmentDecorations 更新。
  sceneryAnimations.push({
    update(now) {
      const progress = (
        now * 0.000023 * speed + phase
      ) % 1;

      const segment = progress * carRoadPath.length;
      const index = Math.floor(segment);
      const fraction = segment - index;

      const from = carRoadPath[index];
      const to = carRoadPath[(index + 1) % carRoadPath.length];

      car.position.lerpVectors(from, to, fraction);

      car.rotation.y = Math.atan2(
        -(to.z - from.z),
        to.x - from.x
      );

      wheels.forEach(wheel => {
        wheel.rotation.z = now * 0.002 * speed;
      });
    }
  });
}

// ======================================
// 星光遊樂園：摩天輪、旋轉木馬、售票亭
// ======================================

const amusementFloorMaterial = new THREE.MeshStandardMaterial({
  color: 0xf0dce5,
  roughness: 0.88
});

const amusementEdgeMaterial = new THREE.MeshStandardMaterial({
  color: 0xd7b8cc,
  roughness: 0.82
});

// 摩天輪獨立圓形地面。
const ferrisPad = new THREE.Mesh(
  new THREE.CylinderGeometry(3.1, 3.1, 0.08, 48),
  amusementFloorMaterial
);

ferrisPad.position.set(0, -0.18, -21.7);
boardGroup.add(ferrisPad);

// 連接原本城市道路的入口步道。
addBox(
  boardGroup,
  [3.4, 0.055, 5.3],
  [0, -0.12, -15.0],
  pathMaterial
);

// 遊樂園入口兩根柱子。
[-2.7, 2.7].forEach(x => {
  addBox(
    boardGroup,
    [0.24, 2.1, 0.24],
    [x, 0.98, -17.5],
    amusementEdgeMaterial
  );
});

// 入口橫樑。
addBox(
  boardGroup,
  [5.65, 0.3, 0.3],
  [0, 2.05, -17.5],
  amusementEdgeMaterial
);




// ======================================
// A. 摩天輪
// ======================================

const ferrisWheel = new THREE.Group();

ferrisWheel.position.set(0, 3.05, -21.7);
boardGroup.add(ferrisWheel);

const ferrisFrameMaterial = new THREE.MeshStandardMaterial({
  color: 0x91a6c9,
  metalness: 0.18,
  roughness: 0.55
});

const ferrisRingMaterial = new THREE.MeshStandardMaterial({
  color: 0xf1b8cd,
  metalness: 0.12,
  roughness: 0.52
});

const ferrisHubMaterial = new THREE.MeshStandardMaterial({
  color: 0xffd879,
  metalness: 0.22,
  roughness: 0.38
});

// 摩天輪圓環。
const ferrisRing = new THREE.Mesh(
  new THREE.TorusGeometry(2.5, 0.12, 12, 64),
  ferrisRingMaterial
);

ferrisWheel.add(ferrisRing);
// 摩天輪外圈 32 顆 LED。
for (let i = 0; i < 32; i++) {
  const angle = i / 32 * Math.PI * 2;

  addRideLEDBulb(
    ferrisWheel,
    Math.cos(angle) * 2.5,
    Math.sin(angle) * 2.5,
    0.16,
    i / 32,
    0.085
  );
}

// 八根輪輻。
for (let i = 0; i < 8; i++) {
  const angle = i * Math.PI / 4;

  const spoke = new THREE.Mesh(
    new THREE.CylinderGeometry(0.045, 0.045, 4.8, 8),
    ferrisFrameMaterial
  );

  spoke.rotation.z = angle - Math.PI / 2;
  ferrisWheel.add(spoke);
}

// 中央圓心。
const ferrisHub = new THREE.Mesh(
  new THREE.SphereGeometry(0.34, 24, 18),
  ferrisHubMaterial
);

ferrisWheel.add(ferrisHub);

// 八個彩色車廂。
const ferrisCabinColors = [
  0xe99bb4, 0x8fc5d9, 0xe8c56f, 0x9fc9a8,
  0xa99acb, 0xe9b58d, 0x89b6b0, 0xf0c9d8
];

for (let i = 0; i < 8; i++) {
  const angle = i * Math.PI / 4;

  const cabin = new THREE.Group();

  cabin.position.set(
    Math.sin(angle) * 2.5,
    Math.cos(angle) * 2.5,
    0
  );

  const cabinMaterial = new THREE.MeshStandardMaterial({
    color: ferrisCabinColors[i],
    roughness: 0.66
  });

  const basket = new THREE.Mesh(
    new THREE.BoxGeometry(0.48, 0.38, 0.42),
    cabinMaterial
  );

  basket.position.y = -0.34;
  cabin.add(basket);

  const hanger = new THREE.Mesh(
    new THREE.CylinderGeometry(0.035, 0.035, 0.25, 8),
    ferrisFrameMaterial
  );

  hanger.position.y = -0.12;
  cabin.add(hanger);

  ferrisWheel.add(cabin);
}

// 摩天輪支架。
function addFerrisSupport(start, end) {
  const direction = new THREE.Vector3().subVectors(end, start);

  const support = new THREE.Mesh(
    new THREE.CylinderGeometry(0.13, 0.16, direction.length(), 10),
    ferrisFrameMaterial
  );

  support.position.copy(start).add(end).multiplyScalar(0.5);

  support.quaternion.setFromUnitVectors(
    new THREE.Vector3(0, 1, 0),
    direction.normalize()
  );

  boardGroup.add(support);
}

addFerrisSupport(
  new THREE.Vector3(-1.9, 0, -21.7),
  new THREE.Vector3(-0.35, 3, -21.7)
);

addFerrisSupport(
  new THREE.Vector3(1.9, 0, -21.7),
  new THREE.Vector3(0.35, 3, -21.7)
);

// 摩天輪持續緩慢旋轉。
sceneryAnimations.push({
  update(now) {
    ferrisWheel.rotation.z = now * 0.00022;
  }
});


// ======================================
// B. 旋轉木馬
// ======================================

const carouselPosition = new THREE.Vector3(-6, -0.12, -21.4);

const carouselBase = new THREE.Mesh(
  new THREE.CylinderGeometry(2.05, 2.1, 0.2, 48),
  amusementEdgeMaterial
);

carouselBase.position.copy(carouselPosition);
boardGroup.add(carouselBase);

const carouselRotator = new THREE.Group();

carouselRotator.position.set(-6, 0, -21.4);
boardGroup.add(carouselRotator);

// 中央支柱。
const carouselPole = new THREE.Mesh(
  new THREE.CylinderGeometry(0.15, 0.22, 1.9, 18),
  ferrisHubMaterial
);

carouselPole.position.y = 0.95;
carouselRotator.add(carouselPole);

// 頂部彩色屋頂。
const carouselRoof = new THREE.Mesh(
  new THREE.ConeGeometry(2.0, 0.85, 12),
  new THREE.MeshStandardMaterial({
    color: 0xe8adc6,
    roughness: 0.6
  })
);

carouselRoof.position.y = 2.05;
carouselRoof.rotation.y = Math.PI / 12;
carouselRotator.add(carouselRoof);
// 旋轉木馬屋頂的環形 LED。
for (let i = 0; i < 24; i++) {
  const angle = i / 24 * Math.PI * 2;

  addRideLEDBulb(
    carouselRotator,
    Math.cos(angle) * 1.75,
    2.12,
    Math.sin(angle) * 1.75,
    i / 24,
    0.07
  );
}

// 木馬。
const carouselHorseColors = [
  0x8fc5d9,
  0xe8c56f,
  0xe99bb4,
  0x9fc9a8,
  0xa99acb,
  0xe9b58d
];

const carouselHorses = [];

for (let i = 0; i < 6; i++) {
  const angle = i * Math.PI / 3;

  const horse = new THREE.Group();

  horse.position.set(
    Math.cos(angle) * 1.38,
    0.78,
    Math.sin(angle) * 1.38
  );

  const horseBody = new THREE.Mesh(
    new THREE.BoxGeometry(0.42, 0.25, 0.2),
    new THREE.MeshStandardMaterial({
      color: carouselHorseColors[i],
      roughness: 0.65
    })
  );

  horse.add(horseBody);

  const horseHead = new THREE.Mesh(
    new THREE.SphereGeometry(0.14, 12, 10),
    horseBody.material
  );

  horseHead.position.set(0.19, 0.15, 0);
  horse.add(horseHead);

  const horsePole = new THREE.Mesh(
    new THREE.CylinderGeometry(0.035, 0.035, 0.7, 8),
    ferrisHubMaterial
  );

  horsePole.position.y = -0.42;
  horse.add(horsePole);

  carouselRotator.add(horse);

  carouselHorses.push({
    object: horse,
    baseY: 0.78,
    phase: i * 1.05
  });
}

// 旋轉木馬持續旋轉，木馬上下起伏。
sceneryAnimations.push({
  update(now) {
    carouselRotator.rotation.y = now * 0.00038;

    carouselHorses.forEach(({ object, baseY, phase }) => {
      object.position.y =
        baseY + Math.sin(now * 0.003 + phase) * 0.09;
    });
  }
});


// ======================================
// C. 遊樂園售票亭
// ======================================

const ticketBooth = new THREE.Group();

ticketBooth.position.set(6.2, -0.15, -21.4);
boardGroup.add(ticketBooth);

const ticketBody = new THREE.Mesh(
  new THREE.BoxGeometry(2.5, 1.9, 1.65),
  new THREE.MeshStandardMaterial({
    color: 0xffeee5,
    roughness: 0.83
  })
);

ticketBody.position.y = 0.95;
ticketBooth.add(ticketBody);

// 售票亭屋頂。
const ticketRoof = new THREE.Mesh(
  new THREE.BoxGeometry(2.75, 0.2, 1.85),
  new THREE.MeshStandardMaterial({
    color: 0xd88fac,
    roughness: 0.72
  })
);

ticketRoof.position.y = 1.95;
ticketBooth.add(ticketRoof);

// 售票窗口。
const ticketWindow = new THREE.Mesh(
  new THREE.BoxGeometry(1.25, 0.55, 0.06),
  new THREE.MeshStandardMaterial({
    color: 0xa8d8e8,
    emissive: 0x6eafc2,
    emissiveIntensity: 0.12,
    roughness: 0.35
  })
);

ticketWindow.position.set(0, 1.28, 0.85);
ticketBooth.add(ticketWindow);


// 三輛不同顏色的車，錯開時間行駛。
createMovingCar(0xe99bb4, 0.02, 0.82);
createMovingCar(0x8fc5d9, 0.37, 1.0);
createMovingCar(0xe8c56f, 0.69, 0.9);
// ============================================
// 星光遊樂園第二期：完整設施擴建
// ============================================

const ridePink = new THREE.MeshStandardMaterial({ color: 0xe7a9c3, roughness: 0.65 });
const rideBlue = new THREE.MeshStandardMaterial({ color: 0x8ebbd7, roughness: 0.65 });
const rideGold = new THREE.MeshStandardMaterial({ color: 0xf0cf7a, roughness: 0.62 });
const rideMint = new THREE.MeshStandardMaterial({ color: 0x9ecbb3, roughness: 0.7 });
const rideWhite = new THREE.MeshStandardMaterial({ color: 0xfff8ed, roughness: 0.8 });

// 1. 雲霄飛車：右側遊樂區
const coasterCurve = new THREE.CatmullRomCurve3([
  new THREE.Vector3(10, 0.5, -18),
  new THREE.Vector3(12, 2.5, -17.5),
  new THREE.Vector3(15, 3.7, -19),
  new THREE.Vector3(18, 2.8, -22),
  new THREE.Vector3(20, 1.1, -25),
  new THREE.Vector3(18, 0.7, -26),
  new THREE.Vector3(14, 1.6, -24),
  new THREE.Vector3(11, 0.6, -21)
], true);

const coasterTrack = new THREE.Mesh(
  new THREE.TubeGeometry(coasterCurve, 180, 0.1, 8, true),
  rideBlue
);
boardGroup.add(coasterTrack);
for (let i = 0; i < 40; i++) {
  const point = coasterCurve.getPointAt(i / 40);

  addRideLEDBulb(
    boardGroup,
    point.x,
    point.y + 0.13,
    point.z,
    i / 40,
    0.065
  );
}

for (let i = 0; i < 16; i++) {
  const point = coasterCurve.getPointAt(i / 16);
  const height = Math.max(0.35, point.y);

  const support = new THREE.Mesh(
    new THREE.CylinderGeometry(0.07, 0.09, height, 8),
    rideWhite
  );

  support.position.set(point.x, height / 2, point.z);
  boardGroup.add(support);
}

const coasterCart = new THREE.Group();

const coasterCartBody = new THREE.Mesh(
  new THREE.BoxGeometry(0.9, 0.38, 0.65),
  ridePink
);
coasterCartBody.position.y = 0.2;
coasterCart.add(coasterCartBody);

const coasterCartSeat = new THREE.Mesh(
  new THREE.BoxGeometry(0.55, 0.22, 0.48),
  rideGold
);
coasterCartSeat.position.y = 0.49;
coasterCart.add(coasterCartSeat);

boardGroup.add(coasterCart);

sceneryAnimations.push({
  update(now) {
    const t = (now * 0.000045) % 1;
    coasterCart.position.copy(coasterCurve.getPointAt(t));

    const tangent = coasterCurve.getTangentAt(t);
    coasterCart.rotation.y = Math.atan2(-tangent.z, tangent.x);
  }
});


// 2. 海盜船：左側遊樂區
const pirateRide = new THREE.Group();
pirateRide.position.set(-15, 0, -21.5);
boardGroup.add(pirateRide);

[-1.5, 1.5].forEach(x => {
  const support = new THREE.Mesh(
    new THREE.CylinderGeometry(0.12, 0.15, 2.8, 10),
    rideWhite
  );
  support.position.set(x, 1.25, 0);
  pirateRide.add(support);
});

const pirateAxle = new THREE.Mesh(
  new THREE.CylinderGeometry(0.13, 0.13, 3.6, 12),
  rideGold
);
pirateAxle.rotation.z = Math.PI / 2;
pirateAxle.position.y = 2.35;
pirateRide.add(pirateAxle);

const pirateShip = new THREE.Group();
pirateShip.position.y = 2.35;
pirateRide.add(pirateShip);

const pirateHull = new THREE.Mesh(
  new THREE.BoxGeometry(3, 0.45, 1.05),
  ridePink
);
pirateShip.add(pirateHull);

const pirateDeck = new THREE.Mesh(
  new THREE.BoxGeometry(2.5, 0.18, 0.9),
  rideGold
);
pirateDeck.position.y = 0.3;
pirateShip.add(pirateDeck);

sceneryAnimations.push({
  update(now) {
    pirateShip.rotation.z = Math.sin(now * 0.0011) * 0.28;
  }
});


// 3. 碰碰車：遊樂園後方
const bumperFloor = new THREE.Mesh(
  new THREE.BoxGeometry(7, 0.12, 5.4),
  rideWhite
);
bumperFloor.position.set(0, -0.12, -30);
boardGroup.add(bumperFloor);

[
  { size: [7.2, 0.42, 0.15], pos: [0, 0.12, -32.7] },
  { size: [7.2, 0.42, 0.15], pos: [0, 0.12, -27.3] },
  { size: [0.15, 0.42, 5.4], pos: [-3.6, 0.12, -30] },
  { size: [0.15, 0.42, 5.4], pos: [3.6, 0.12, -30] }
].forEach(({ size, pos }) => {
  addBox(boardGroup, size, pos, ridePink);
});

const bumperCars = [];

[ridePink, rideBlue, rideGold].forEach((material, index) => {
  const car = new THREE.Group();

  const body = new THREE.Mesh(
    new THREE.BoxGeometry(0.9, 0.34, 0.65),
    material
  );
  body.position.y = 0.3;
  car.add(body);

  const seat = new THREE.Mesh(
    new THREE.BoxGeometry(0.4, 0.28, 0.42),
    rideWhite
  );
  seat.position.y = 0.56;
  car.add(seat);

  boardGroup.add(car);
  bumperCars.push(car);
});

sceneryAnimations.push({
  update(now) {
    bumperCars.forEach((car, index) => {
      const angle = now * 0.0006 + index * Math.PI * 2 / 3;

      car.position.set(
        Math.cos(angle) * 2,
        0,
        -30 + Math.sin(angle) * 1.15
      );

      car.rotation.y = -angle;
    });
  }
});


// 4. 兩間可愛小吃攤
function createFoodStall(x, z, bodyColor, roofColor) {
  const stall = new THREE.Group();
  stall.position.set(x, -0.15, z);
  boardGroup.add(stall);

  const body = new THREE.Mesh(
    new THREE.BoxGeometry(2, 1.25, 1.35),
    new THREE.MeshStandardMaterial({ color: bodyColor, roughness: 0.82 })
  );
  body.position.y = 0.63;
  stall.add(body);

  const roof = new THREE.Mesh(
    new THREE.BoxGeometry(2.25, 0.2, 1.6),
    new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.7 })
  );
  roof.position.y = 1.32;
  stall.add(roof);

  const counter = new THREE.Mesh(
    new THREE.BoxGeometry(1.65, 0.25, 0.12),
    rideGold
  );
  counter.position.set(0, 0.67, 0.73);
  stall.add(counter);

  const stallWindow = new THREE.Mesh(
    new THREE.BoxGeometry(1.2, 0.48, 0.05),
    rideBlue
  );
  stallWindow.position.set(0, 1.0, 0.69);
  stall.add(stallWindow);
}

createFoodStall(-7.3, -30, 0xfff0df, 0xe7a9c3);
createFoodStall(7.3, -30, 0xf2f4e8, 0x91bfa7);


// 5. 公園長椅
function createParkBench(x, z, rotation = 0) {
  const bench = new THREE.Group();
  bench.position.set(x, -0.12, z);
  bench.rotation.y = rotation;
  boardGroup.add(bench);

  const seat = new THREE.Mesh(
    new THREE.BoxGeometry(1.3, 0.12, 0.42),
    new THREE.MeshStandardMaterial({ color: 0xc99b7b, roughness: 0.85 })
  );
  seat.position.y = 0.48;
  bench.add(seat);

  const back = new THREE.Mesh(
    new THREE.BoxGeometry(1.3, 0.48, 0.1),
    ridePink
  );
  back.position.set(0, 0.74, -0.17);
  bench.add(back);

  [-0.48, 0.48].forEach(x => {
    const leg = new THREE.Mesh(
      new THREE.BoxGeometry(0.1, 0.48, 0.1),
      rideWhite
    );
    leg.position.set(x, 0.23, 0);
    bench.add(leg);
  });
}

createParkBench(-17.5, -17.5, Math.PI / 4);
createParkBench(17.5, -17.5, -Math.PI / 4);
createParkBench(-17.5, -28, 0);
createParkBench(17.5, -28, 0);


// 6. 四位會走動的小鎮行人
const pedestrianPath = new THREE.CatmullRomCurve3([
  new THREE.Vector3(-19, -0.12, -16),
  new THREE.Vector3(-20, -0.12, -22),
  new THREE.Vector3(-18, -0.12, -29),
  new THREE.Vector3(0, -0.12, -34),
  new THREE.Vector3(18, -0.12, -29),
  new THREE.Vector3(20, -0.12, -22),
  new THREE.Vector3(19, -0.12, -16),
  new THREE.Vector3(0, -0.12, -15)
], true);

function createPedestrian(color, phase) {
  const person = new THREE.Group();

  const body = new THREE.Mesh(
    new THREE.CylinderGeometry(0.14, 0.2, 0.52, 10),
    new THREE.MeshStandardMaterial({ color, roughness: 0.82 })
  );
  body.position.y = 0.55;
  person.add(body);

  const head = new THREE.Mesh(
    new THREE.SphereGeometry(0.19, 14, 12),
    new THREE.MeshStandardMaterial({ color: 0xffddc5, roughness: 0.8 })
  );
  head.position.y = 0.95;
  person.add(head);

  const legs = [];

  [-0.09, 0.09].forEach(x => {
    const leg = new THREE.Mesh(
      new THREE.CylinderGeometry(0.055, 0.06, 0.35, 8),
      rideBlue
    );
    leg.position.set(x, 0.18, 0);
    person.add(leg);
    legs.push(leg);
  });

  boardGroup.add(person);

  sceneryAnimations.push({
    update(now) {
      const t = (now * 0.000018 + phase) % 1;
      const point = pedestrianPath.getPointAt(t);
      const tangent = pedestrianPath.getTangentAt(t);

      person.position.copy(point);
      person.rotation.y = Math.atan2(-tangent.z, tangent.x);

      const walk = Math.sin(now * 0.009 + phase * 10);

      legs[0].rotation.z = walk * 0.35;
      legs[1].rotation.z = -walk * 0.35;
      person.position.y = -0.12 + Math.abs(walk) * 0.035;
    }
  });
}

createPedestrian(0xe7a9c3, 0.05);
createPedestrian(0x8ebbd7, 0.38);
createPedestrian(0xe7c77d, 0.68);
createPedestrian(0x9ecbb3, 0.86);

// 7. 中央噴泉水柱動態
sceneryAnimations.push({
  update(now) {
    const wave = Math.sin(now * 0.004);

    mainJet.scale.y = 0.75 + (wave + 1) * 0.25;
    mainJet.position.y = 1.72 + Math.abs(wave) * 0.12;

    fountainTop.position.y = 1.55 + Math.sin(now * 0.003) * 0.035;
  }
});
}

// 讓外圍樹冠輕輕搖曳，灌木和花叢微幅呼吸，不影響棋子移動。
function updateEnvironmentDecorations(now) {
  sceneryAnimations.forEach(animation => {

    // 有自訂 update 的物件，例如車子。
    if (typeof animation.update === "function") {
      animation.update(now);
      return;
    }

    const {
      object,
      kind,
      phase = 0,
      amplitude = 0,
      baseY = 0
    } = animation;

    const motion = Math.sin(
      now * 0.0017 + phase
    ) * amplitude;

    if (kind === "sway") {
      object.rotation.z = motion;
      object.rotation.x =
        Math.sin(now * 0.0013 + phase * 0.7) *
        amplitude * 0.42;

    } else if (kind === "float") {
      object.position.y = baseY + motion;

    } else {
      object.scale.setScalar(1 + motion);
    }
  });
}
// 建立夜晚才會顯示的星空粒子。
function createNightStarField() {
  const count = 190;
  const positions = new Float32Array(count * 3);

  for (let i = 0; i < count; i++) {
    const offset = i * 3;

    positions[offset] = (Math.random() - 0.5) * 55;
    positions[offset + 1] = 9 + Math.random() * 16;
    positions[offset + 2] = (Math.random() - 0.5) * 55;
  }

  const geometry = new THREE.BufferGeometry();

  geometry.setAttribute(
    "position",
    new THREE.BufferAttribute(positions, 3)
  );

  const material = new THREE.PointsMaterial({
    color: 0xfff2c2,
    size: 0.19,
    transparent: true,
    opacity: 0,
    depthWrite: false,
    sizeAttenuation: true
  });

  nightStarField = new THREE.Points(geometry, material);
  nightStarField.visible = false;

  scene.add(nightStarField);
}
// 光環跟隨棋子目前所在格，並用低幅度脈動避免搶過棋盤內容。
function updateCurrentTileAura(now) {
  if (!activeTileAura) return;
  const player = getCurrentPlayer();
  if (!player?.root) {
    activeTileAura.visible = false;
    return;
  }
  activeTileAura.visible = true;
  activeTileAura.position.x = player.root.position.x;
  activeTileAura.position.z = player.root.position.z;
  const pulse = (Math.sin(now * 0.0025) + 1) * 0.5;
  const scale = 0.97 + pulse * 0.07;
  activeTileAura.scale.set(scale, scale, 1);
  activeTileAura.material.opacity = 0.23 + pulse * 0.15;
}

// 每次順時針跨過第 11 格回到第 0 格，都以小彩點和擴散光圈慶祝一圈完成。
function createLapCelebration() {
  const center = route[0];
  let seed = 173 * (++lapEffectSequence) + 529;
  const nextVisualRandom = () => {
    seed = (seed * 9301 + 49297) % 233280;
    return seed / 233280;
  };
  const ringMaterial = new THREE.MeshBasicMaterial({
    color: 0xe9d9b4,
    transparent: true,
    opacity: 0.8,
    side: THREE.DoubleSide,
    depthWrite: false,
    toneMapped: false,
  });
  const ring = new THREE.Mesh(new THREE.RingGeometry(0.34, 0.43, 40), ringMaterial);
  ring.rotation.x = -Math.PI / 2;
  ring.position.set(center.x, PLAYER_SURFACE_Y + 0.025, center.z);
  ring.renderOrder = 3;
  boardGroup.add(ring);

  const palette = [0xe8d7a9, 0xe9cbd7, 0xc6dfeb, 0xd2e5d7, 0xfffaf1];
  const count = 28;
  const origins = new Float32Array(count * 3);
  const velocities = new Float32Array(count * 3);
  const positions = new Float32Array(count * 3);
  const colors = new Float32Array(count * 3);
  for (let index = 0; index < count; index += 1) {
    const offset = index * 3;
    const angle = nextVisualRandom() * Math.PI * 2;
    const speed = 0.65 + nextVisualRandom() * 0.95;
    origins[offset] = Math.cos(angle) * 0.12;
    origins[offset + 1] = nextVisualRandom() * 0.12;
    origins[offset + 2] = Math.sin(angle) * 0.12;
    velocities[offset] = Math.cos(angle) * speed;
    velocities[offset + 1] = 1.15 + nextVisualRandom() * 0.9;
    velocities[offset + 2] = Math.sin(angle) * speed;
    new THREE.Color(palette[index % palette.length]).toArray(colors, offset);
  }
  positions.set(origins);
  const geometry = new THREE.BufferGeometry();
  geometry.setAttribute("position", new THREE.BufferAttribute(positions, 3));
  geometry.setAttribute("color", new THREE.BufferAttribute(colors, 3));
  const material = new THREE.PointsMaterial({
    size: 0.14,
    vertexColors: true,
    transparent: true,
    opacity: 0.95,
    sizeAttenuation: true,
    depthWrite: false,
  });
  const confetti = new THREE.Points(geometry, material);
  confetti.position.set(center.x, PLAYER_SURFACE_Y + 0.04, center.z);
  boardGroup.add(confetti);

  lapEffects.push({
    ring,
    confetti,
    origins,
    velocities,
    startAt: performance.now(),
  });
}

// 推進光圈和彩點，結束後釋放這次特效的幾何與材質。
function updateLapEffects(now) {
  for (let index = lapEffects.length - 1; index >= 0; index -= 1) {
    const effect = lapEffects[index];
    const elapsed = Math.max(0, (now - effect.startAt) / 1000);
    const progress = THREE.MathUtils.clamp(elapsed * 1000 / LAP_EFFECT_DURATION, 0, 1);
    const position = effect.confetti.geometry.attributes.position;
    for (let particle = 0; particle < effect.origins.length / 3; particle += 1) {
      const offset = particle * 3;
      position.array[offset] = effect.origins[offset] + effect.velocities[offset] * elapsed;
      position.array[offset + 1] = effect.origins[offset + 1]
        + effect.velocities[offset + 1] * elapsed
        - 1.25 * elapsed * elapsed;
      position.array[offset + 2] = effect.origins[offset + 2] + effect.velocities[offset + 2] * elapsed;
    }
    position.needsUpdate = true;
    effect.confetti.material.opacity = (1 - progress) * 0.95;
    effect.ring.scale.setScalar(0.55 + progress * 1.75);
    effect.ring.material.opacity = (1 - progress) * 0.8;
    if (progress < 1) continue;

    boardGroup.remove(effect.ring, effect.confetti);
    effect.ring.geometry.dispose();
    effect.ring.material.dispose();
    effect.confetti.geometry.dispose();
    effect.confetti.material.dispose();
    lapEffects.splice(index, 1);
  }
}

// 回到起點時讓格面與近旁點光源一起閃亮，之後自動柔和熄滅。
function updateStartTileLight(now) {
  if (!startTileSurfaceMaterial || !startTileLight) return;
  const remaining = startTileLightUntil - now;
  if (remaining <= 0) {
    startTileSurfaceMaterial.emissiveIntensity = 0;
    startTileLight.intensity = 0;
    return;
  }
  // 使用全場共同的天色階段，不再看個別玩家圈數。
const stage = LAP_STAGES[
  Math.min(worldStage, LAP_STAGES.length - 1)
];
  const fade = THREE.MathUtils.clamp(remaining / LAP_EFFECT_DURATION, 0, 1);
  const pulse = (Math.sin(now * 0.018) + 1) * 0.5;
  startTileSurfaceMaterial.emissive.setHex(stage.lightColor);
  startTileSurfaceMaterial.emissiveIntensity = fade * (0.08 + pulse * 0.2);
  startTileLight.color.setHex(stage.lightColor);
  startTileLight.intensity = fade * (0.45 + pulse * 0.75);
}

// 記錄圈數並為本圈選擇「晴朗、微醺、晚霞」的天空色溫階段。
function completeLap(player) {
  player.lapsCompleted += 1;

  // 本圈沒有取得道具，經過起點保證補一張。
  if (!player.itemObtainedThisLap) {
    const availableItems = ITEM_ORDER.filter(itemType => {
      const count = player.inventory.filter(
        item => item === itemType
      ).length;

      return count < 3;
    });

    if (availableItems.length > 0) {
      const itemType = availableItems[
        Math.floor(Math.random() * availableItems.length)
      ];

      player.inventory.push(itemType);
      showEventNotice(
        "🏁 繞圈補給！",
        `獲得 ${ITEM_DEFINITIONS[itemType].label}！`
      );

      playGameSound(itemType);
      updateHud();
    }
  }

  player.itemObtainedThisLap = false;

  // 任何一位玩家進入下一圈，全場環境跟著升級。
  const nextStage = Math.min(player.lapsCompleted, 2);

  if (nextStage > worldStage) {
    previousWorldStage = worldStage;
    worldStage = nextStage;
    worldStageStartedAt = performance.now();

    if (worldStage === 1) {
      showEventNotice(
        "🌅 微醺時刻！",
        "星光小鎮染上溫暖的橘色夕陽！"
      );
    }

    if (worldStage === 2) {
      showEventNotice(
        "🌙 夜幕降臨！",
        "星星出現了，星星路燈全部亮起！"
      );
    }
  }

  celebrateStartArrival(player, true);
}

// 任何實際進入起點格都會亮燈與擴散；只有順時針繞滿一圈才提升圈數階段。
function celebrateStartArrival(player, completedLap) {
  startTileLightUntil = performance.now() + LAP_EFFECT_DURATION;
  createLapCelebration();
  // 提示文字和實際天空使用同一個全場階段。
const stageIndex = Math.min(worldStage, LAP_STAGES.length - 1);
const stage = LAP_STAGES[stageIndex];
const currentRound = worldStage + 1;
  state.lapNoticeUntil = performance.now() + 2100;
  const message = completedLap
  ? `🏁 即將進入第 ${currentRound} 圈：${stage.name}！`
  : `🏁 回到起點・目前第 ${currentRound} 圈：${stage.name}！`;
  showToast(message, 2500);
}

// 清理上一局未播完的回圈慶祝特效。
function clearLapEffects() {
  lapEffects.forEach(({ ring, confetti }) => {
    boardGroup.remove(ring, confetti);
    ring.geometry.dispose();
    ring.material.dispose();
    confetti.geometry.dispose();
    confetti.material.dispose();
  });
  lapEffects = [];
  lapEffectSequence = 0;
  startTileLightUntil = 0;
  if (startTileSurfaceMaterial) {
    startTileSurfaceMaterial.emissive.setHex(0x000000);
    startTileSurfaceMaterial.emissiveIntensity = 0;
  }
  if (startTileLight) startTileLight.intensity = 0;
}

// 用 Canvas 將 1～6 點畫在平面貼圖上，骰子表面不再放凸起的圓點網格。
function createDiceFaceTexture(value) {
  const canvas = document.createElement("canvas");
  canvas.width = 256;
  canvas.height = 256;
  const context = canvas.getContext("2d");
  if (!context) throw new Error("瀏覽器無法建立骰子貼圖用的 Canvas 2D context。");

  context.fillStyle = "#fffdf7";
  context.fillRect(0, 0, canvas.width, canvas.height);
  context.strokeStyle = "#e7e2d8";
  context.lineWidth = 5;
  context.strokeRect(3, 3, canvas.width - 6, canvas.height - 6);

  const layouts = {
    1: [[0, 0]],
    2: [[-1, -1], [1, 1]],
    3: [[-1, -1], [0, 0], [1, 1]],
    4: [[-1, -1], [1, -1], [-1, 1], [1, 1]],
    5: [[-1, -1], [1, -1], [0, 0], [-1, 1], [1, 1]],
    6: [[-1, -1], [1, -1], [-1, 0], [1, 0], [-1, 1], [1, 1]],
  };
  context.fillStyle = "#263d4b";
  layouts[value].forEach(([x, y]) => {
    context.beginPath();
    context.arc(128 + x * 58, 128 + y * 58, 20, 0, Math.PI * 2);
    context.fill();
  });

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;
  texture.anisotropy = renderer.capabilities.getMaxAnisotropy();
  return texture;
}

// 在中央平台上建立六面都是平面 Canvas 點數貼圖的骰子。
function createDice() {
  diceGroup = new THREE.Group();
  diceGroup.position.set(2.12, 0.78, -1.82);
  diceGroup.visible = false;
  const valuesByFace = [3, 4, 1, 6, 2, 5];
  const faceMaterials = valuesByFace.map((value) => new THREE.MeshStandardMaterial({
    map: createDiceFaceTexture(value),
    roughness: 0.36,
    metalness: 0,
  }));
  const cube = new THREE.Mesh(new THREE.BoxGeometry(1.05, 1.05, 1.05), faceMaterials);
  cube.castShadow = true;
  diceGroup.add(cube);
  boardGroup.add(diceGroup);
}

// 讓中央骰子翻滾、彈跳，最後把本次步數對應的點數面朝上停住。
function animateDiceRoll(value) {
  const generation = state.generation;
  const faceNormals = {
    1: new THREE.Vector3(0, 1, 0),
    2: new THREE.Vector3(0, 0, 1),
    3: new THREE.Vector3(1, 0, 0),
    4: new THREE.Vector3(-1, 0, 0),
    5: new THREE.Vector3(0, 0, -1),
    6: new THREE.Vector3(0, -1, 0),
  };
  const startQuaternion = diceGroup.quaternion.clone();
  const targetQuaternion = new THREE.Quaternion().setFromUnitVectors(
    faceNormals[value],
    new THREE.Vector3(0, 1, 0),
  );
  const quarterTurn = Math.floor(Math.random() * 4) * Math.PI / 2;
  targetQuaternion.premultiply(
    new THREE.Quaternion().setFromAxisAngle(new THREE.Vector3(0, 1, 0), quarterTurn),
  );
  const spinAxis = new THREE.Vector3(1, 0.35, 0.8).normalize();
  const startTime = performance.now();
  const duration = 1450;
  const baseHeight = 0.46;
  diceGroup.visible = true;

  return new Promise((resolve) => {
    const frame = (now) => {
      if (generation !== state.generation) {
        resolve();
        return;
      }
      const progress = Math.min((now - startTime) / duration, 1);
      const eased = progress * progress * (3 - 2 * progress);
      diceGroup.quaternion.copy(startQuaternion).slerp(targetQuaternion, eased);
      diceGroup.quaternion.multiply(
        new THREE.Quaternion().setFromAxisAngle(spinAxis, Math.PI * 6 * eased),
      );
      diceGroup.position.y = baseHeight
        + Math.abs(Math.sin(progress * Math.PI * 4)) * 0.34 * (1 - progress)
        + Math.sin(progress * Math.PI) * 0.18;

      if (progress < 1) {
        requestAnimationFrame(frame);
      } else {
        diceGroup.quaternion.copy(targetQuaternion);
        diceGroup.position.y = baseHeight;
        resolve();
      }
    };
    requestAnimationFrame(frame);
  });
}

// 取得輪到的玩家，並讓既有單一玩家動畫函式指向該玩家的雙層模型群組。
function getCurrentPlayer() {
  return state.players[state.currentPlayerIndex] || null;
}

function setActivePlayer(player) {
  playerRoot = player?.root || null;
  modelPivot = player?.modelPivot || null;
}

// 兩位玩家走在同一格的左右兩側，避免模型重疊。
function getPlayerPositionForRoute(index, player) {
  const point = route[index];
  const next = route[(index + 1) % route.length];
  const dx = next.x - point.x;
  const dz = next.z - point.z;
  const length = Math.hypot(dx, dz) || 1;
  if (PROPERTY_TILE_INDICES.includes(index)) {
    const outside = point.clone().normalize().multiplyScalar(0.52);
    const walkingLane = new THREE.Vector3(dx / length, 0, dz / length).multiplyScalar((player?.lane || 0) * 0.42);
    return point.clone().add(outside).add(walkingLane);
  }
  const lane = (player?.lane || 0) * 0.42;
  return point.clone().add(new THREE.Vector3((-dz / length) * lane, 0, (dx / length) * lane));
}

// 每位玩家都是獨立的 playerRoot → modelPivot；外層不旋轉，只移至格位中心。
function createPlayer(player) {
  const root = new THREE.Group();
  root.name = `playerRoot-${player.id}`;
  root.rotation.y = 0;
  player.modelPivot.name = `modelPivot-${player.id}`;
  player.modelPivot.position.set(0, PLAYER_SURFACE_Y, 0);
  const nextRouteIndex = (player.positionIndex + 1) % route.length;
  player.modelPivot.rotation.y = ROUTE_FACE_YAWS[player.positionIndex]
    + getCharacterFacingOffset(player.character);
  root.add(player.modelPivot);
  player.root = root;
  scene.add(root);
  root.position.copy(getPlayerPositionForRoute(player.positionIndex, player));
  console.log("玩家棋子結構確認：", {
    player: player.name,
    character: player.character,
    rootChildCount: root.children.length,
    rootChildren: root.children.map((child) => child.name || child.type),
    position: root.position.toArray(),
    rootRotationY: root.rotation.y,
    nextRouteIndex,
  });
}

// 清除整局玩家根節點，並在無人使用後釋放每種角色原型資源。
function clearPlayers() {
  state.players.forEach((player) => {
    removeRoadblockMarker(player);
    if (player.root) {
      scene.remove(player.root);
      player.root.clear();
    }
  });
  const geometries = new Set();
  const playerMaterials = new Set();
  playerModelPrototypes.forEach((prototype) => {
    prototype.traverse((object) => {
      if (!object.isMesh) return;
      geometries.add(object.geometry);
      const objectMaterials = Array.isArray(object.material) ? object.material : [object.material];
      objectMaterials.forEach((material) => playerMaterials.add(material));
    });
  });
  playerModelPrototypes.forEach((prototype) => prototype.clear());
  geometries.forEach((geometry) => geometry.dispose());
  playerMaterials.forEach((material) => material.dispose());
  playerModelPrototypes = new Map();
  state.players = [];
  playerRoot = null;
  modelPivot = null;
}

// 載入後的幾何與材質在本局作為原型共用；重開時由 clearPlayers 統一釋放。
function getPlayerModelPrototype(character) {
  return playerModelPrototypes.get(character);
}

async function ensurePlayerModelPrototype(character) {
  if (playerModelPrototypes.has(character)) return;
  const prototype = await loadAndFitCharacter(character);
  playerModelPrototypes.set(character, prototype);
}

// 以 +X 作為路線基準，讓角色偏移常數可校正兩種模型各自的正面方向。
function getMovementYaw(fromPosition, toPosition) {
  const deltaX = toPosition.x - fromPosition.x;
  const deltaZ = toPosition.z - fromPosition.z;
  return Math.atan2(-deltaZ, deltaX);
}

// 讀取本機 GLB，並解碼 meshopt 壓縮及量化的頂點資料。
async function loadLocalGlb(path) {
  const response = await fetch(path, { cache: "no-store" });
  if (!response.ok) throw new Error(`無法讀取角色模型（HTTP ${response.status}）：${path}`);
  const buffer = await response.arrayBuffer();
  const view = new DataView(buffer);
  if (view.getUint32(0, true) !== 0x46546c67) throw new Error(`模型不是有效的 GLB 檔案：${path}`);

  const jsonLength = view.getUint32(12, true);
  const gltf = JSON.parse(new TextDecoder().decode(new Uint8Array(buffer, 20, jsonLength)));
  const binStart = 20 + jsonLength + 8;
  const nodeList = gltf.nodes || [];
  const meshList = gltf.meshes || [];
  const accessorList = gltf.accessors || [];
  const viewList = gltf.bufferViews || [];
  const hasMeshoptData = viewList.some((bufferView) => bufferView.extensions?.EXT_meshopt_compression);
  if (hasMeshoptData) {
    await MeshoptDecoder.ready;
    if (!MeshoptDecoder.supported) throw new Error("此瀏覽器不支援角色模型所需的 Meshopt 解碼。");
  }
  const bufferViewData = await Promise.all(viewList.map(async (bufferView) => {
    const compressed = bufferView.extensions?.EXT_meshopt_compression;
    if (compressed) {
      if (compressed.buffer !== 0) throw new Error(`模型使用了不支援的 GLB 緩衝區：${compressed.buffer}`);
      const sourceOffset = binStart + compressed.byteOffset;
      if (sourceOffset < binStart || sourceOffset + compressed.byteLength > buffer.byteLength) {
        throw new Error(`模型壓縮資料超出檔案範圍：${path}`);
      }
      return MeshoptDecoder.decodeGltfBufferAsync(
        compressed.count,
        compressed.byteStride,
        new Uint8Array(buffer, sourceOffset, compressed.byteLength),
        compressed.mode,
        compressed.filter,
      );
    }
    if ((bufferView.buffer || 0) !== 0) {
      throw new Error(`模型使用了不支援的 GLB 緩衝區：${bufferView.buffer}`);
    }
    const sourceOffset = binStart + (bufferView.byteOffset || 0);
    if (sourceOffset + bufferView.byteLength > buffer.byteLength) {
      throw new Error(`模型資料超出檔案範圍：${path}`);
    }
    return new Uint8Array(buffer, sourceOffset, bufferView.byteLength);
  }));
  const model = new THREE.Group();
  const materialList = (gltf.materials || []).map((item) => {
    const factor = item.pbrMetallicRoughness?.baseColorFactor || [0.88, 0.83, 0.68, 1];
    return new THREE.MeshStandardMaterial({
      color: new THREE.Color(factor[0], factor[1], factor[2]),
      metalness: item.pbrMetallicRoughness?.metallicFactor || 0,
      roughness: item.pbrMetallicRoughness?.roughnessFactor ?? 0.8,
      side: item.doubleSided ? THREE.DoubleSide : THREE.FrontSide,
    });
  });

  function accessorAttribute(accessorIndex, expectedType) {
    const accessor = accessorList[accessorIndex];
    if (!accessor || accessor.type !== expectedType || accessor.sparse) {
      throw new Error(`模型包含不支援的 accessor：${accessorIndex}`);
    }
    const bufferView = viewList[accessor.bufferView];
    const data = bufferViewData[accessor.bufferView];
    const componentTypes = {
      5120: Int8Array,
      5121: Uint8Array,
      5122: Int16Array,
      5123: Uint16Array,
      5125: Uint32Array,
      5126: Float32Array,
    };
    const ArrayType = componentTypes[accessor.componentType];
    if (!ArrayType) throw new Error(`模型包含未支援的資料型態：${accessor.componentType}`);

    const componentCount = expectedType === "VEC3" ? 3 : 1;
    const componentBytes = ArrayType.BYTES_PER_ELEMENT;
    const stride = bufferView.byteStride || componentCount * componentBytes;
    const byteOffset = accessor.byteOffset || 0;
    const requiredBytes = accessor.count === 0
      ? 0
      : (accessor.count - 1) * stride + componentCount * componentBytes;
    if (stride < componentCount * componentBytes || stride % componentBytes !== 0
      || byteOffset + requiredBytes > data.byteLength
      || (data.byteOffset + byteOffset) % componentBytes !== 0) {
      throw new Error(`模型 accessor 的資料範圍或對齊無效：${accessorIndex}`);
    }

    const sourceStride = stride / componentBytes;
    const source = new ArrayType(data.buffer, data.byteOffset + byteOffset, Math.floor((data.byteLength - byteOffset) / componentBytes));
    let values = source;
    if (sourceStride !== componentCount) {
      values = new ArrayType(accessor.count * componentCount);
      for (let index = 0; index < accessor.count; index += 1) {
        values.set(
          source.subarray(index * sourceStride, index * sourceStride + componentCount),
          index * componentCount,
        );
      }
    }
    return new THREE.BufferAttribute(values, componentCount, accessor.normalized === true);
  }

  // 把 glTF 節點的 TRS 或矩陣轉成 Three.js 使用的世界矩陣。
  function nodeLocalMatrix(node) {
    if (node.matrix) return new THREE.Matrix4().fromArray(node.matrix);
    const position = new THREE.Vector3(...(node.translation || [0, 0, 0]));
    const quaternion = new THREE.Quaternion(...(node.rotation || [0, 0, 0, 1]));
    const scale = new THREE.Vector3(...(node.scale || [1, 1, 1]));
    return new THREE.Matrix4().compose(position, quaternion, scale);
  }

  // 逐層尋訪場景節點，把每個網格放入場景並保留它原本的相對位置。
  function visitNode(index, parentMatrix, visited) {
    if (visited.has(index)) return;
    visited.add(index);
    const node = nodeList[index];
    if (!node) return;
    const worldMatrix = parentMatrix.clone().multiply(nodeLocalMatrix(node));

    if (node.mesh !== undefined) {
      const mesh = meshList[node.mesh];
      for (const primitive of mesh.primitives || []) {
        if (primitive.mode !== undefined && primitive.mode !== 4) continue;
        const geometry = new THREE.BufferGeometry();
        geometry.setAttribute("position", accessorAttribute(primitive.attributes.POSITION, "VEC3"));
        if (primitive.attributes.NORMAL !== undefined) {
          geometry.setAttribute("normal", accessorAttribute(primitive.attributes.NORMAL, "VEC3"));
        } else {
          geometry.computeVertexNormals();
        }
        if (primitive.indices !== undefined) {
          geometry.setIndex(accessorAttribute(primitive.indices, "SCALAR"));
        }
        geometry.computeBoundingSphere();

        const material = materialList[primitive.material] || new THREE.MeshStandardMaterial({ color: 0xf1df9d, roughness: 0.82 });
        const part = new THREE.Mesh(geometry, material);
        part.matrix.copy(worldMatrix);
        part.matrixAutoUpdate = false;
        part.frustumCulled = true;
        part.castShadow = true;
        part.receiveShadow = true;
        model.add(part);
      }
    }

    for (const child of node.children || []) visitNode(child, worldMatrix, visited);
  }

  const activeScene = gltf.scenes?.[gltf.scene || 0];
  const sceneRootNodes = activeScene?.nodes || nodeList
    .map((_, index) => index)
    .filter((index) => !nodeList.some((node) => (node.children || []).includes(index)));
  // 大耳狗檔含 Sketchfab 與分離角色根，優先取完整網格；新版布丁狗只有 Sketchfab 根時則使用它。
  const sketchfabRoot = sceneRootNodes.find((index) => nodeList[index]?.name === "Sketchfab_model");
  const standaloneCharacterRoot = sceneRootNodes.find((index) => nodeList[index]?.mesh !== undefined);
  const selectedRoots = standaloneCharacterRoot === undefined
    ? (sketchfabRoot === undefined ? sceneRootNodes : [sketchfabRoot])
    : [standaloneCharacterRoot];
  const visited = new Set();
  selectedRoots.forEach((index) => visitNode(index, new THREE.Matrix4(), visited));
  if (model.children.length === 0) throw new Error(`模型沒有可顯示的三角網格：${path}`);
  return model;
}

// 先用兩次 Box3 把原點不在腳底的 GLB 校正，再將它放入可獨立旋轉的 modelPivot。
async function loadAndFitCharacter(kind) {
  const modelPath = MODEL_PATHS[kind];
  if (!modelPath) throw new Error(`不支援的角色代號：${kind}`);

  const rawModel = await loadLocalGlb(modelPath);
  rawModel.updateMatrixWorld(true);
  const box = new THREE.Box3().setFromObject(rawModel);
  const size = new THREE.Vector3();
  const center = new THREE.Vector3();
  box.getSize(size);
  box.getCenter(center);
  if (!Number.isFinite(size.y) || size.y <= 0
    || !center.toArray().every(Number.isFinite)) {
    throw new Error("角色模型包圍盒無效，無法自動置中或縮放。");
  }
  const scale = 1.2 / size.y;
  rawModel.scale.setScalar(scale);
  rawModel.updateMatrixWorld(true);

  const scaledBox = new THREE.Box3().setFromObject(rawModel);
  const scaledCenter = new THREE.Vector3();
  scaledBox.getCenter(scaledCenter);
  rawModel.position.x -= scaledCenter.x;
  rawModel.position.z -= scaledCenter.z;
  rawModel.position.y -= scaledBox.min.y;
  rawModel.updateMatrixWorld(true);

  const modelPivot = new THREE.Group();
  modelPivot.name = "modelPivot";
  modelPivot.add(rawModel);
  return modelPivot;
}

// 建立相機球面座標，並在畫面尺寸改變時重新調整投影和繪圖解析度。
function updateCamera() {
  const sinPhi = Math.sin(cameraOrbit.phi);
  camera.position.set(
    cameraTarget.x + cameraOrbit.radius * sinPhi * Math.sin(cameraOrbit.theta),
    cameraTarget.y + cameraOrbit.radius * Math.cos(cameraOrbit.phi),
    cameraTarget.z + cameraOrbit.radius * sinPhi * Math.cos(cameraOrbit.theta),
  );
  camera.lookAt(cameraTarget);
}

function resetCamera() {
  Object.assign(cameraOrbit, defaultCamera);

  // 平移過鏡頭後，也能回到棋盤原本的中心。
  cameraTarget.set(0, 0.55, 0.9);

  updateCamera();
}

// 將場景背景、霧和兩種光源平滑轉成溫暖的夕陽色調。
// 全場共用日夜變化，階段不會因為玩家換人而倒退。
function updateWorldLighting(now) {
  const from = WORLD_PHASES[previousWorldStage];
  const to = WORLD_PHASES[worldStage];

  const progress = worldStage === previousWorldStage
    ? 1
    : THREE.MathUtils.clamp(
        (now - worldStageStartedAt) / 4000,
        0,
        1
      );

  const eased = progress * progress * (3 - 2 * progress);

  scene.background.copy(from.background).lerp(to.background, eased);
  scene.fog.color.copy(from.fog).lerp(to.fog, eased);

  sunLight.color.copy(from.sun).lerp(to.sun, eased);
  sunLight.position.lerpVectors(
    from.sunPosition,
    to.sunPosition,
    eased
  );
  sunLight.intensity = THREE.MathUtils.lerp(
    from.sunIntensity,
    to.sunIntensity,
    eased
  );

  hemisphereLight.color.copy(from.hemisphere).lerp(
    to.hemisphere,
    eased
  );
  hemisphereLight.groundColor.copy(from.ground).lerp(
    to.ground,
    eased
  );
  hemisphereLight.intensity = THREE.MathUtils.lerp(
    from.hemisphereIntensity,
    to.hemisphereIntensity,
    eased
  );

  // 只有第三圈開始，星星和星星路燈才亮起。
  const nightAmount = worldStage === 2 ? eased : 0;
  // 夜晚時，遊樂設施的 LED 依序變換彩虹色。
rideLedBulbs.forEach(({ material, phase }, index) => {
  const hue = (phase + now * 0.000075) % 1;

  const pulse =
    0.72 + 0.28 * (
      0.5 + 0.5 * Math.sin(now * 0.008 + index)
    );

  material.color.setHSL(hue, 0.85, 0.68);
  material.emissive.setHSL(hue, 0.98, 0.55);

  material.emissiveIntensity =
    THREE.MathUtils.lerp(0.03, 2.1 * pulse, nightAmount);
});
 // 房屋 窗戶在夜晚逐漸轉成暖黃色。
// 依照房產購買狀態，控制棋盤房屋和外圍店面的窗戶。
nightWindowMaterials.forEach(
  ({ material, dayEmissive, dayIntensity, propertyIndex }, index) => {
    const isPropertyWindow = Number.isInteger(propertyIndex);

    const isOwned = isPropertyWindow &&
      Boolean(state.properties.get(propertyIndex)?.ownerId);

    const flicker =
      1 + Math.sin(now * 0.002 + index) * 0.035 * nightAmount;

    if (isPropertyWindow) {
      // 已購買才恢復暖黃色光芒。
      material.emissive
        .copy(dayEmissive)
        .lerp(NIGHT_WINDOW_EMISSIVE, isOwned ? nightAmount : 0);

      const targetIntensity = isOwned
        ? THREE.MathUtils.lerp(dayIntensity, 1.65, nightAmount)
        : 0.012;

      material.emissiveIntensity = THREE.MathUtils.lerp(
        material.emissiveIntensity,
        targetIntensity,
        0.12
      ) * flicker;

      return;
    }

    // 其他建築保留原本的夜間窗戶效果。
    material.emissive
      .copy(dayEmissive)
      .lerp(NIGHT_WINDOW_EMISSIVE, nightAmount);

    material.emissiveIntensity =
      THREE.MathUtils.lerp(dayIntensity, 1.5, nightAmount) * flicker;
  }
);

// 購買房產後，外圍對應建築的燈光和招牌也會亮起。
cityPropertyVisuals.forEach(
  ({ glowLight, accentMaterial }, propertyIndex) => {
    const isOwned = Boolean(
      state.properties.get(propertyIndex)?.ownerId
    );

    const pulse =
      0.96 + Math.sin(now * 0.003 + propertyIndex) * 0.04 * nightAmount;

    const targetGlow = isOwned
      ? THREE.MathUtils.lerp(0.8, 2.4, nightAmount) * pulse
      : 0;

    glowLight.intensity = THREE.MathUtils.lerp(
      glowLight.intensity,
      targetGlow,
      0.12
    );

    accentMaterial.emissive.setHex(
      isOwned ? 0xffd98a : 0x000000
    );

    const targetSignGlow = isOwned
      ? THREE.MathUtils.lerp(0.12, 0.7, nightAmount)
      : 0;

    accentMaterial.emissiveIntensity = THREE.MathUtils.lerp(
      accentMaterial.emissiveIntensity,
      targetSignGlow,
      0.12
    );
  }
);

  starLampCaps.forEach(cap => {
    cap.material.emissiveIntensity =
      THREE.MathUtils.lerp(0.16, 0.95, nightAmount);
  });

  starLampStars.forEach(star => {
    star.material.emissiveIntensity =
      THREE.MathUtils.lerp(0.03, 1.25, nightAmount);
  });

  starLampLights.forEach((light, index) => {
    const flicker =
      0.92 + Math.sin(now * 0.004 + index) * 0.08;

   light.intensity = 2.2 * nightAmount * flicker;
  });

  if (nightStarField) {
    nightStarField.visible = nightAmount > 0.01;
    nightStarField.material.opacity =
      nightAmount * (0.78 + Math.sin(now * 0.002) * 0.08);
  }

  if (progress >= 1) {
    previousWorldStage = worldStage;
  }
}
// 釋放上一局煙火的幾何與材質，避免重玩時粒子重複堆積。
function clearFireworks() {
  fireworks.forEach((firework) => {
    fireworksGroup.remove(firework.points);
    firework.points.geometry.dispose();
    firework.points.material.dispose();
  });
  fireworks = [];
}

const FIREWORK_PALETTE = [0xe9d5a8, 0xe9cbd7, 0xc5dfeb, 0xd3e7d8, 0xdcd5ea, 0xfffaf1];

// 建立一波由平台升空、再以多色粒子向四周散開的 3D 煙火。
function createFireworkWave(x, z, delay, colorOffset, startAt) {
  const count = 144;
  const positions = new Float32Array(count * 3);
  const colors = new Float32Array(count * 3);
  const velocities = new Float32Array(count * 3);
  const targetHeight = 6.5 + Math.random() * 1.2;

  for (let index = 0; index < count; index += 1) {
    const offset = index * 3;
    positions[offset] = x;
    positions[offset + 1] = 0.45;
    positions[offset + 2] = z;
    const particleColor = new THREE.Color(
      FIREWORK_PALETTE[(index + colorOffset) % FIREWORK_PALETTE.length],
    );
    colors[offset] = particleColor.r;
    colors[offset + 1] = particleColor.g;
    colors[offset + 2] = particleColor.b;

    const angle = Math.random() * Math.PI * 2;
    const vertical = Math.random() * 2 - 1;
    const horizontal = Math.sqrt(1 - vertical * vertical);
    const speed = 2.1 + Math.random() * 2.8;
    velocities[offset] = Math.cos(angle) * horizontal * speed;
    velocities[offset + 1] = vertical * speed;
    velocities[offset + 2] = Math.sin(angle) * horizontal * speed;
  }

  const geometry = new THREE.BufferGeometry();
  geometry.setAttribute("position", new THREE.BufferAttribute(positions, 3));
  geometry.setAttribute("color", new THREE.BufferAttribute(colors, 3));
  const material = new THREE.PointsMaterial({
    size: 0.25,
    sizeAttenuation: true,
    vertexColors: true,
    transparent: true,
    opacity: 1,
    blending: THREE.AdditiveBlending,
    depthWrite: false,
    toneMapped: false,
  });
  const points = new THREE.Points(geometry, material);
  points.frustumCulled = false;
  points.visible = false;
  fireworksGroup.add(points);
  fireworks.push({
    points,
    positions,
    velocities,
    x,
    z,
    delay,
    startAt,
    targetHeight,
    launchDuration: 560,
    explosionDuration: 1900,
  });
}

// 更新每波煙火的升空、爆開和淡出粒子座標。
function updateFireworks(now) {
  for (let index = fireworks.length - 1; index >= 0; index -= 1) {
    const firework = fireworks[index];
    const elapsed = now - firework.startAt - firework.delay;
    if (elapsed < 0) continue;

    firework.points.visible = true;
    const positionAttribute = firework.points.geometry.getAttribute("position");
    if (elapsed < firework.launchDuration) {
      const progress = elapsed / firework.launchDuration;
      for (let particle = 0; particle < firework.positions.length / 3; particle += 1) {
        const offset = particle * 3;
        const trail = (particle % 12) / 11;
        firework.positions[offset] = firework.x;
        firework.positions[offset + 1] = 0.45
          + (firework.targetHeight - 0.45) * progress * (0.72 + trail * 0.28);
        firework.positions[offset + 2] = firework.z;
      }
      firework.points.material.opacity = 0.7 + progress * 0.3;
    } else {
      const age = (elapsed - firework.launchDuration) / 1000;
      const fade = THREE.MathUtils.clamp(1 - age * 1000 / firework.explosionDuration, 0, 1);
      for (let particle = 0; particle < firework.positions.length / 3; particle += 1) {
        const offset = particle * 3;
        firework.positions[offset] = firework.x + firework.velocities[offset] * age;
        firework.positions[offset + 1] = firework.targetHeight
          + firework.velocities[offset + 1] * age - 1.15 * age * age;
        firework.positions[offset + 2] = firework.z + firework.velocities[offset + 2] * age;
      }
      firework.points.material.opacity = fade;
      if (fade <= 0) {
        fireworksGroup.remove(firework.points);
        firework.points.geometry.dispose();
        firework.points.material.dispose();
        fireworks.splice(index, 1);
        continue;
      }
    }
    positionAttribute.needsUpdate = true;
    firework.points.geometry.computeBoundingSphere();
  }
}

// 以短間隔連續發射八波煙火，並讓每波都包含不同色彩的粒子。
function launchFireworks() {
  clearFireworks();
  const startAt = performance.now();
  const bursts = [
    { x: -3.1, z: -0.5, delay: 0, colorOffset: 0 },
    { x: 2.8, z: -2.0, delay: 260, colorOffset: 1 },
    { x: 0.1, z: 2.0, delay: 520, colorOffset: 2 },
    { x: 3.0, z: 1.4, delay: 780, colorOffset: 3 },
    { x: -2.5, z: 2.4, delay: 1040, colorOffset: 4 },
    { x: 1.7, z: -3.0, delay: 1300, colorOffset: 5 },
    { x: -1.0, z: 0.8, delay: 1560, colorOffset: 2 },
    { x: 3.2, z: -0.1, delay: 1820, colorOffset: 4 },
    { x: -3.0, z: -2.7, delay: 2080, colorOffset: 1 },
  ];
  bursts.forEach((burst) => createFireworkWave(
    burst.x,
    burst.z,
    burst.delay,
    burst.colorOffset,
    startAt,
  ));
}

// 重玩時恢復白天光色、清掉煙火，並移除結局的暖色介面狀態。
function resetSunsetAndFireworks() {
  sunsetStartedAt = null;

  worldStage = 0;
  previousWorldStage = 0;
  worldStageStartedAt = 0;

  state.lapNoticeUntil = 0;

  const day = WORLD_PHASES[0];

  scene.background.copy(day.background);
  scene.fog.color.copy(day.fog);

  sunLight.color.copy(day.sun);
  sunLight.position.copy(day.sunPosition);
  sunLight.intensity = day.sunIntensity;

  hemisphereLight.color.copy(day.hemisphere);
  hemisphereLight.groundColor.copy(day.ground);
  hemisphereLight.intensity = day.hemisphereIntensity;

  starLampCaps.forEach(cap => {
    cap.material.emissiveIntensity = 0.16;
  });

  starLampStars.forEach(star => {
    star.material.emissiveIntensity = 0.03;
  });

  starLampLights.forEach(light => {
    light.intensity = 0;
  });

  nightWindowMaterials.forEach(
  ({ material, dayEmissive, dayIntensity }) => {
    material.emissive.copy(dayEmissive);
    material.emissiveIntensity = dayIntensity;
  }
);

// 重玩時，讓所有外圍特色房屋恢復熄燈。
cityPropertyVisuals.forEach(({ glowLight, accentMaterial }) => {
  glowLight.intensity = 0;
  accentMaterial.emissive.setHex(0x000000);
  accentMaterial.emissiveIntensity = 0;
});
  if (nightStarField) {
    nightStarField.visible = false;
    nightStarField.material.opacity = 0;
  }

  clearLapEffects();
  clearFireworks();

  ui.game.classList.remove("is-sunset");
}

function resizeRenderer() {
  const width = window.innerWidth;
  const height = window.innerHeight;
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.75));
  renderer.setSize(width, height);
  camera.aspect = width / height;
  const aspect = width / height;
  const aspectProgress = THREE.MathUtils.clamp((aspect - 0.42) / 0.88, 0, 1);
  camera.fov = aspect < 1.3
    ? THREE.MathUtils.lerp(86, 36, aspectProgress * aspectProgress)
    : 36;
  camera.updateProjectionMatrix();
  updateCamera();
}
// 冠軍角色連續跳躍慶祝。
function updateVictoryDance(now) {
  if (!victoryDance) return;

  const { player, startedAt, baseY, baseYaw } = victoryDance;
  const elapsed = now - startedAt;

  if (!player?.root || !player?.modelPivot || elapsed >= 3600) {
    if (player?.root) player.root.position.y = baseY;
    if (player?.modelPivot) player.modelPivot.rotation.y = baseYaw;

    victoryDance = null;
    return;
  }

  const phase = (elapsed % 850) / 850;
  const jump = Math.max(0, Math.sin(phase * Math.PI));

  player.root.position.y = baseY + jump * 0.42;

  player.modelPivot.rotation.y =
    baseYaw + Math.sin(elapsed * 0.007) * 0.2;
}

// 每一影格更新問答星星、夕陽和煙火，再繪製 Three.js 畫面。
function animate() {
  const now = performance.now();
  updateWorldLighting(now);
  updateFireworks(now);
  updateLapEffects(now);
  updateStartTileLight(now);
  updateVictoryDance(now);
  updateEnvironmentDecorations(now);
  updateCurrentTileAura(now);
  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}


 // 左鍵旋轉視角、右鍵自由平移視角。
let dragPointer = null;

const panDirection = new THREE.Vector3();
const panRight = new THREE.Vector3();
const panUp = new THREE.Vector3();
const panOffset = new THREE.Vector3();

ui.canvas.addEventListener("pointerdown", event => {
  // 左鍵 = 旋轉；右鍵 = 平移。
  if (event.button !== 0 && event.button !== 2) return;

  event.preventDefault();

  dragPointer = {
    id: event.pointerId,
    x: event.clientX,
    y: event.clientY,
    mode: event.button === 2 ? "pan" : "rotate"
  };

  ui.canvas.setPointerCapture(event.pointerId);
});

ui.canvas.addEventListener("pointermove", event => {
  if (!dragPointer || dragPointer.id !== event.pointerId) return;

  const dx = event.clientX - dragPointer.x;
  const dy = event.clientY - dragPointer.y;

  dragPointer.x = event.clientX;
  dragPointer.y = event.clientY;

  if (dragPointer.mode === "rotate") {
    // 左鍵：原本的旋轉功能。
    cameraOrbit.theta -= dx * 0.006;

    cameraOrbit.phi = THREE.MathUtils.clamp(
      cameraOrbit.phi + dy * 0.0045,
      0.48,
      1.27
    );

  } else if (dragPointer.mode === "pan") {
    // 右鍵：依照目前鏡頭方向平移整個視野。
    camera.getWorldDirection(panDirection);

    panRight.crossVectors(
      panDirection,
      camera.up
    ).normalize();

    panUp.crossVectors(
      panRight,
      panDirection
    ).normalize();

    const rect = ui.canvas.getBoundingClientRect();

    const worldPerPixel =
      2 * cameraOrbit.radius *
      Math.tan(THREE.MathUtils.degToRad(camera.fov / 2)) /
      rect.height;

    panOffset.copy(panRight)
      .multiplyScalar(-dx * worldPerPixel);

    panOffset.addScaledVector(
      panUp,
      dy * worldPerPixel
    );

    // 相機目標跟著移動，因此整個畫面一起平移。
    cameraTarget.add(panOffset);
  }

  updateCamera();
});

ui.canvas.addEventListener("pointerup", event => {
  if (dragPointer?.id === event.pointerId) {
    dragPointer = null;
  }
});

ui.canvas.addEventListener("pointercancel", () => {
  dragPointer = null;
});

// 禁止瀏覽器右鍵選單，讓右鍵可以持續拖曳。
ui.canvas.addEventListener("contextmenu", event => {
  event.preventDefault();
});

// 禁止右鍵選單，讓右鍵可以持續拖曳旋轉鏡頭。
ui.canvas.addEventListener("contextmenu", event => {
  event.preventDefault();
});
// 傳送卡啟動後，直接點擊 3D 棋盤格子。
ui.canvas.addEventListener("click", event => {
  if (!teleportSelection) return;

  const selection = teleportSelection;

  if (
    state.scene !== "playing" ||
    state.isMoving ||
    state.isRolling ||
    selection.generation !== state.generation
  ) {
    return;
  }

  const rect = ui.canvas.getBoundingClientRect();

  teleportPointer.x =
    ((event.clientX - rect.left) / rect.width) * 2 - 1;

  teleportPointer.y =
    -((event.clientY - rect.top) / rect.height) * 2 + 1;

  teleportRaycaster.setFromCamera(teleportPointer, camera);

  const hits = teleportRaycaster.intersectObjects(
    boardTileGroups,
    true
  );

  if (!hits.length) {
    showToast("請點擊棋盤上的格子。");
    return;
  }

  // 從被點到的模型往上找，取得棋盤格編號。
  let tileGroup = hits[0].object;

  while (
    tileGroup &&
    !Number.isInteger(tileGroup.userData?.boardIndex)
  ) {
    tileGroup = tileGroup.parent;
  }

  if (!tileGroup) return;

  const destinationIndex = tileGroup.userData.boardIndex;

  const player = state.players.find(
    candidate => candidate.id === selection.playerId
  );

  if (!player) {
    teleportSelection = null;
    state.challengeOpen = false;
    ui.diceButton.disabled = false;
    updateHud();
    return;
  }

  teleportSelection = null;

  void performTeleport(
    player,
    destinationIndex,
    selection.itemIndex
  );
});

// 按 Esc 可以取消傳送，不消耗卡片。
window.addEventListener("keydown", event => {
  if (event.key !== "Escape" || !teleportSelection) return;

  teleportSelection = null;
  state.challengeOpen = false;
  ui.diceButton.disabled = false;

  updateHud();
  showToast("已取消傳送，卡片沒有消耗。");
});
ui.canvas.addEventListener("wheel", (event) => {
  event.preventDefault();
  cameraOrbit.radius = THREE.MathUtils.clamp(cameraOrbit.radius + event.deltaY * 0.008, 16, 58);
  updateCamera();
}, { passive: false });

// 支援標準 CSV 引號規則，讓題幹和選項中的逗號不會被拆錯欄位。
function parseCSV(text) {
  const rows = [];
  let row = [];
  let field = "";
  let quoted = false;
  for (let index = 0; index < text.length; index += 1) {
    const char = text[index];
    if (char === '"') {
      if (quoted && text[index + 1] === '"') { field += '"'; index += 1; }
      else quoted = !quoted;
    } else if (char === "," && !quoted) {
      row.push(field); field = "";
    } else if ((char === "\n" || char === "\r") && !quoted) {
      if (char === "\r" && text[index + 1] === "\n") index += 1;
      row.push(field); field = "";
      if (row.some((value) => value.trim() !== "")) rows.push(row);
      row = [];
    } else field += char;
  }
  if (field.length || row.length) { row.push(field); rows.push(row); }
  if (quoted) throw new Error("data/questions.csv 有未配對的雙引號。");
  return rows;
}

// 題庫直接讀取 data/questions.csv，並檢查題目、選項、答案、提示和解析欄位。
async function loadQuestions() {
  const response = await fetch(new URL("./data/questions.csv", import.meta.url));
  if (!response.ok) throw new Error(`題庫讀取失敗（HTTP ${response.status}）。`);
  const csvText = (await response.text()).replace(/^\uFEFF/, "");
  if (csvText.includes("\uFFFD")) throw new Error("data/questions.csv 編碼不是有效的 UTF-8。");
  const rows = parseCSV(csvText);
  if (rows.length < 51) {
  throw new Error("題庫至少需要 50 題，請確認 data/questions.csv。");
}
  const headers = rows[0].map((value) => value.trim());
  const requiredHeaders = ["id", "question", "optionA", "optionB", "optionC", "optionD", "answer", "hint", "category", "type", "explanation"];
  if (headers.length !== requiredHeaders.length
    || new Set(headers).size !== headers.length
    || requiredHeaders.some((header) => !headers.includes(header))) {
    throw new Error("data/questions.csv 有欄位缺漏、重複標題或格式錯誤。");
  }
  if (rows.slice(1).some((values) => values.length !== headers.length)) {
    throw new Error("data/questions.csv 有欄位缺漏或逗號引號錯位。");
  }
  const records = rows.slice(1).map((values) => Object.fromEntries(headers.map((key, index) => [key, values[index] ?? ""])));
  const ids = new Set();
  const validTypes = ["choice", "scenario", "matching"];
  const invalid = records.some((question) => {
    const options = [question.optionA, question.optionB, question.optionC, question.optionD];
    const id = String(question.id).trim();
    const bad = !id || !/^\d+$/.test(id) || ids.has(id) || !question.question?.trim()
      || !validTypes.includes(String(question.type).trim()) || !question.category?.trim()
      || options.some((option) => !option?.trim()) || !["A", "B", "C", "D"].includes(String(question.answer).trim())
      || !question.hint?.trim() || !question.explanation?.trim();
    ids.add(id);
    return bad;
  });
  if (invalid) throw new Error("data/questions.csv 有欄位缺漏、重複題號或格式錯誤。");
  state.questions = records.map((question) => ({
    ...question,
    id: String(question.id),
    options: [question.optionA, question.optionB, question.optionC, question.optionD],
  }));
}

// 顯示短暫的擲骰、機會格或鼓勵文字，新的訊息會取代上一則。
function showToast(message, duration = 1800) {
  window.clearTimeout(state.toastTimer);
  ui.toast.textContent = message;
  ui.toast.classList.add("is-visible");
  state.toastTimer = window.setTimeout(() => ui.toast.classList.remove("is-visible"), duration);
}

// 重要獎勵／命運事件同時顯示提示卡與上方浮動提示，讓變動原因和數量都清楚可見。
function showEventNotice(title, message, duration = 2400) {
  window.clearTimeout(state.eventNoticeTimer);
  ui.eventNoticeTitle.textContent = title;
  ui.eventNoticeText.textContent = message;
  ui.eventNotice.classList.add("is-visible");
  showToast(`${title}：${message}`, duration);
  state.eventNoticeTimer = window.setTimeout(
    () => ui.eventNotice.classList.remove("is-visible"),
    duration,
  );
}

// 將星星變化短暫顯示在棋子上方，不遮住選項或整個棋盤。
function showScoreFloat(message, tone) {
  const player = getCurrentPlayer();
  if (player?.root) {
    player.root.updateMatrixWorld(true);
    camera.updateMatrixWorld(true);
    const anchor = player.root.position.clone();
    anchor.y += 1.55;
    anchor.project(camera);
    const screenX = (anchor.x * 0.5 + 0.5) * window.innerWidth;
    const screenY = (-anchor.y * 0.5 + 0.5) * window.innerHeight;
    ui.scoreFloat.style.left = `${Math.max(32, Math.min(window.innerWidth - 32, screenX))}px`;
    ui.scoreFloat.style.top = `${Math.max(48, Math.min(window.innerHeight - 64, screenY))}px`;
  }
  window.clearTimeout(state.scoreFloatTimer);
  ui.scoreFloat.className = `score-float score-float-${tone}`;
  ui.scoreFloat.textContent = message;
  if (tone === "gain") {
  playGameSound("star");
}
  void ui.scoreFloat.offsetWidth;
  ui.scoreFloat.classList.add("is-visible");
  state.scoreFloatTimer = window.setTimeout(
    () => ui.scoreFloat.classList.remove("is-visible"),
    1250,
  );
}

// 使用 WAV 音檔播放答題結果；瀏覽器封鎖音檔時改用 Web Audio 音調備援。
function playTone(kind) {
  try {
    const AudioContextClass = window.AudioContext || window.webkitAudioContext;
    if (!AudioContextClass) return;
    audioContext ||= new AudioContextClass();
    if (audioContext.state === "suspended") audioContext.resume();
    const oscillator = audioContext.createOscillator();
    const gain = audioContext.createGain();
    const now = audioContext.currentTime;
    oscillator.type = "sine";
    oscillator.frequency.setValueAtTime(kind === "dice" ? 350 : kind === "correct" ? 660 : 210, now);
    if (kind === "correct") oscillator.frequency.exponentialRampToValueAtTime(990, now + 0.16);
    if (kind === "wrong") oscillator.frequency.exponentialRampToValueAtTime(125, now + 0.2);
    gain.gain.setValueAtTime(0.0001, now);
    gain.gain.exponentialRampToValueAtTime(0.11, now + 0.025);
    gain.gain.exponentialRampToValueAtTime(0.0001, now + (kind === "dice" ? 0.15 : 0.28));
    oscillator.connect(gain);
    gain.connect(audioContext.destination);
    oscillator.start(now);
    oscillator.stop(now + (kind === "dice" ? 0.16 : 0.3));
  } catch (error) {
    console.warn("Web Audio 備援音效無法播放：", error);
  }
}

// 答錯時播放柔和的雙音提示，不再播放原本較刺激的 wrong.wav。
function playSoftWrongSound() {
  try {
    const AudioContextClass =
      window.AudioContext || window.webkitAudioContext;

    if (!AudioContextClass) return;

    audioContext ||= new AudioContextClass();

    if (audioContext.state === "suspended") {
      audioContext.resume();
    }

    const notes = [523.25, 493.88];

    notes.forEach((frequency, index) => {
      const oscillator = audioContext.createOscillator();
      const gain = audioContext.createGain();
      const start = audioContext.currentTime + index * 0.12;

      oscillator.type = "sine";
      oscillator.frequency.setValueAtTime(frequency, start);

      gain.gain.setValueAtTime(0.0001, start);
      gain.gain.exponentialRampToValueAtTime(0.065, start + 0.035);
      gain.gain.exponentialRampToValueAtTime(0.0001, start + 0.2);

      oscillator.connect(gain);
      gain.connect(audioContext.destination);

      oscillator.start(start);
      oscillator.stop(start + 0.22);
    });

  } catch (error) {
    console.warn("答錯提示音播放失敗：", error);
  }
}

function playAnswerSound(kind) {
  if (kind === "wrong") {
    playSoftWrongSound();
    return;
  }

  const audio = new Audio(SOUND_PATHS[kind]);
  audio.volume = 0.4;
  audio.play().catch(() => playTone(kind));
}
// 原創輕快背景音樂，不使用外部音樂檔。
function startBackgroundMusic() {
  const AudioContextClass =
    window.AudioContext || window.webkitAudioContext;

  if (!AudioContextClass) return;

  audioContext ||= new AudioContextClass();

  if (audioContext.state === "suspended") {
    audioContext.resume();
  }

  if (bgmTimer) {
    window.clearInterval(bgmTimer);
    bgmTimer = null;
  }

  if (bgmGainNode) {
    bgmGainNode.disconnect();
  }

  bgmGainNode = audioContext.createGain();
  bgmGainNode.gain.value = 0.22;
  bgmGainNode.connect(audioContext.destination);

  const melody = [
    523.25, 659.25, 783.99, 659.25,
    587.33, 698.46, 880.00, 698.46,
    523.25, 659.25, 783.99, 1046.50,
    880.00, 783.99, 659.25, 587.33
  ];

  bgmStep = 0;

  function playMusicNote(frequency, duration, volume) {
    const oscillator = audioContext.createOscillator();
    const gain = audioContext.createGain();
    const now = audioContext.currentTime;

    oscillator.type = "triangle";
    oscillator.frequency.setValueAtTime(frequency, now);

    gain.gain.setValueAtTime(0.0001, now);
    gain.gain.exponentialRampToValueAtTime(volume, now + 0.06);
    gain.gain.exponentialRampToValueAtTime(
      0.0001,
      now + duration
    );

    oscillator.connect(gain);
    gain.connect(bgmGainNode);

    oscillator.start(now);
    oscillator.stop(now + duration + 0.02);
  }

  function nextMusicStep() {
    const note = melody[bgmStep % melody.length];

    playMusicNote(note, 0.42, 0.16);

    if (bgmStep % 4 === 0) {
      playMusicNote(note / 2, 0.7, 0.10);
    }

    bgmStep++;
  }

  nextMusicStep();
  bgmTimer = window.setInterval(nextMusicStep, 480);
}

// 停止背景音樂。
function stopBackgroundMusic() {
  if (bgmTimer) {
    window.clearInterval(bgmTimer);
    bgmTimer = null;
  }

  if (bgmGainNode) {
    bgmGainNode.disconnect();
    bgmGainNode = null;
  }
}

// 不同遊戲動作使用不同音效。
function playGameSound(kind) {
  if (!audioContext) {
    const AudioContextClass =
      window.AudioContext || window.webkitAudioContext;

    if (!AudioContextClass) return;

    audioContext = new AudioContextClass();
  }

  if (audioContext.state === "suspended") {
    audioContext.resume();
  }

  const patterns = {
    star: [880, 1174],
    build: [523, 659, 784],
    upgrade: [659, 784, 988],
    hint: [740, 988],
    teleport: [392, 784, 1174],
    cone: [330, 247],
    steal: [880, 659, 988],
    reverse: [620, 420, 620]
  };

  const notes = patterns[kind];
  if (!notes) return;

  notes.forEach((frequency, index) => {
    const oscillator = audioContext.createOscillator();
    const gain = audioContext.createGain();
    const start = audioContext.currentTime + index * 0.12;

    oscillator.type = "sine";
    oscillator.frequency.setValueAtTime(frequency, start);

    gain.gain.setValueAtTime(0.0001, start);
    gain.gain.exponentialRampToValueAtTime(0.12, start + 0.025);
    gain.gain.exponentialRampToValueAtTime(0.0001, start + 0.18);

    oscillator.connect(gain);
    gain.connect(audioContext.destination);

    oscillator.start(start);
    oscillator.stop(start + 0.2);
  });
}
// 題目全部答完後，自動重新洗牌並開始下一輪。
function drawQuestion() {
  let available = state.questions.filter(
    question =>
      !state.answeredQuestionIds.has(String(question.id))
  );

  // 本輪題目全部答完，自動重置作答紀錄。
  if (!available.length && state.questions.length > 0) {
    state.answeredQuestionIds.clear();

    // 避免新一輪第一題馬上重複上一輪最後一題。
    available = state.questions.filter(
      question =>
        String(question.id) !== String(state.lastQuestionId)
    );

    if (!available.length) {
      available = [...state.questions];
    }

    showToast(
      `✨ 已完成全部 ${state.questions.length} 題，題庫重新洗牌！`,
      2200
    );
  }

  // 題庫真的沒有資料時才停止。
  if (!available.length) {
    showToast(
      "目前沒有可用題目，請檢查 data/questions.csv。",
      2600
    );
    return null;
  }

  // 隨機抽出一道尚未作答的題目。
  const selectedQuestion =
    available[Math.floor(Math.random() * available.length)];

  state.lastQuestionId = String(selectedQuestion.id);

  return selectedQuestion;
}

// 保留題庫原始答案，同時打散每次作答的選項順序，避免固定答案位置形成猜題線索。
function createQuestionAttempt(question) {
  const letters = ["A", "B", "C", "D"];
  const correctOption = question.options[letters.indexOf(question.answer)];
  const options = [...question.options];
  for (let index = options.length - 1; index > 0; index -= 1) {
    const swapIndex = Math.floor(Math.random() * (index + 1));
    [options[index], options[swapIndex]] = [options[swapIndex], options[index]];
  }
  return {
    ...question,
    options,
    answer: letters[options.indexOf(correctOption)],
  };
}

function getQuestionOption(question, letter) {
  return question.options[["A", "B", "C", "D"].indexOf(letter)] || "";
}

// 選擇、情境與唯一配對題都透過相同的單選介面作答，不會隨機變換題型。
function renderQuestion() {
  const player = getCurrentPlayer();
  const bankQuestion = drawQuestion();
  if (!bankQuestion) {
    showToast("題庫已完成，這格直接放行，請繼續前進。", 2200);
    return false;
  }
  const question = createQuestionAttempt(bankQuestion);
  state.currentQuestion = question;
  state.answerOpen = true;
  state.challengeOpen = false;
  const typeLabel = question.type === "matching"
    ? "配對題"
    : question.type === "scenario"
      ? "情境題"
      : "選擇題";
  ui.questionLabel.textContent = `${player.name} 的 ADDIE 挑戰`;
  const propertyAction = state.pendingPropertyAction;

const upgradeProperty = propertyAction?.action === "upgrade"
  ? state.properties.get(propertyAction.index)
  : null;

const upgradeCost = getUpgradeCost(upgradeProperty);

const actionHint = propertyAction?.action === "buy"
  ? ` · 答對可花 ${PROPERTY_COST} 星購買`
  : propertyAction?.action === "upgrade"
    ? ` · 答對可花 ${upgradeCost} 星升級`
    : "";
  ui.questionCount.textContent = `${typeLabel} · ${question.category} · 答對 +${QUESTION_REWARD} 顆星${actionHint}`;
  ui.questionText.textContent = question.question;
  ui.hintMessage.textContent = "";
  ui.answerFeedback.textContent = "";
  ui.optionList.replaceChildren();
  ui.optionList.classList.remove("hidden");
  ui.challengeArea.classList.add("hidden");
  ui.challengeArea.replaceChildren();
  ui.hintButton.classList.remove("hidden");

  ["A", "B", "C", "D"].forEach((letter) => {
    const option = document.createElement("button");
    option.type = "button";
    option.className = "option-button";
    option.dataset.answer = letter;
    option.textContent = `${letter}. ${getQuestionOption(question, letter)}`;
    option.addEventListener("click", () => answerQuestion(letter, option));
    ui.optionList.append(option);
  });

  ui.hintButton.disabled = player.hintCount <= 0;
  ui.questionPanel.classList.remove("hidden");
  ui.diceButton.classList.add("hidden");
  updateHud();
  if (player.isAI) scheduleComputerAnswer();
  return true;
}

// 保留原本提示按鈕，每位玩家有自己的提示次數；道具卡可另外提供額外提示。
function showHint() {
  const player = getCurrentPlayer();
  if (!state.answerOpen || !state.currentQuestion || !player) return;
  if (player.hintCount <= 0) {
    ui.hintMessage.textContent = "提示次數已用完，可以使用道具欄中的提示卡。";
    return;
  }
  player.hintCount -= 1;
  updateHud();
  ui.hintMessage.textContent = `提示小幫手：${state.currentQuestion.hint}`;
  ui.hintMessage.classList.remove("pop");
  void ui.hintMessage.offsetWidth;
  ui.hintMessage.classList.add("pop");
  ui.hintButton.disabled = player.hintCount <= 0;
}

// 題目答對增加兩顆星，答題後顯示正解與題目線索/簡要說明。
function answerQuestion(letter, selectedButton) {
  const player = getCurrentPlayer();
  if (!state.answerOpen || !state.currentQuestion || !player) return;
  state.answerOpen = false;
  const question = state.currentQuestion;
  const isCorrect = letter === question.answer;
  const correctAnswer = getQuestionOption(question, question.answer);
  const correctOption = ui.optionList.querySelector(`[data-answer="${question.answer}"]`);
  ui.optionList.querySelectorAll("button").forEach((button) => { button.disabled = true; });
  correctOption?.classList.add("is-correct");

  if (isCorrect) {
    player.correctCount += 1;
    if (state.pendingPropertyAction) {
      const pending = state.pendingPropertyAction;

const required = pending.action === "buy"
  ? PROPERTY_COST
  : getUpgradeCost(state.properties.get(pending.index));

state.pendingPropertyAction.affordableBeforeAnswer =
  player.stars >= required;
    }
    player.stars += QUESTION_REWARD;
    showScoreFloat(`+${QUESTION_REWARD} ⭐`, "gain");
    selectedButton?.classList.add("is-correct");
    ui.answerFeedback.textContent = `答對！+${QUESTION_REWARD} 顆星。正解：${correctAnswer}。解析：${question.explanation}`;
    ui.answerFeedback.style.color = "#287a4a";
    playAnswerSound("correct");
    showToast(`✨ ${player.name} 答對，獲得 ${QUESTION_REWARD} 顆星！`);
  } else {
    selectedButton?.classList.add("is-wrong");
    ui.answerFeedback.textContent = `答錯了。正解：${correctAnswer}。解析：${question.explanation}`;
    ui.answerFeedback.style.color = "#a34f45";
    playAnswerSound("wrong");
    showToast("💭 看看正解與說明，再帶著線索繼續前進。");
  }

  state.answeredQuestionIds.add(String(question.id));
  updateHud();
  if (isCorrect && state.pendingPropertyAction) {
    state.answerTimer = window.setTimeout(showPropertyDecision, player.isAI ? 700 : 1050);
    return;
  }
  state.answerTimer = window.setTimeout(closeQuestion, player.isAI ? 1100 : 1700);
}

function scheduleComputerAnswer() {
  const player = getCurrentPlayer();
  if (!player?.isAI) return;
  window.clearTimeout(state.cpuTimer);
  state.cpuTimer = window.setTimeout(() => {
    if (!state.answerOpen || !state.currentQuestion || getCurrentPlayer()?.id !== player.id) return;
    const letters = ["A", "B", "C", "D"];
    const chooseCorrect = Math.random() < 0.72;
    const answer = chooseCorrect
      ? state.currentQuestion.answer
      : letters.filter((letter) => letter !== state.currentQuestion.answer)[Math.floor(Math.random() * 3)];
    const button = ui.optionList.querySelector(`[data-answer="${answer}"]`);
    answerQuestion(answer, button);
  }, 1150);
}

// 判斷道具能否在目前狀態使用，並把不可用原因留在卡片上讓玩家辨識。
function canUseInventoryItem(itemType, player) {
  if (!player || state.scene !== "playing") return false;
  if (state.isMoving || state.challengeOpen || state.answerTimer) return false;

  if (itemType === "hint") {
    return Boolean(
      state.answerOpen &&
      state.currentQuestion &&
      player.inventory.includes("hint")
    );
  }

  if (state.answerOpen) return false;

  return ["teleport", "cone", "steal", "reverse"].includes(itemType);
}

// 更新星星、答對數、回合、位置和每張帶有用途說明的道具卡。
function updateHud() {
  const player = getCurrentPlayer();
  if (!player) return;
  ui.score.textContent = String(player.stars);
  ui.correct.textContent = String(player.correctCount);
  ui.turn.textContent = `${state.completedTurns + 1} 回合`;
  ui.position.textContent = `${player.positionIndex + 1} / ${route.length}`;
  ui.currentPlayer.textContent = player.isAI ? "電腦" : player.name;
  const scoreLine = (target, slot) => {
    if (!target) return;
    const ownedCount = [...state.properties.values()].filter((property) => property.ownerId === target.id).length;
    target.element.textContent = `${target.name}　⭐ ${target.stars}　🏠 ${ownedCount}　資產 ${calculateNetWorth(target)}`;
    target.element.classList.toggle("is-active", target.id === player.id);
    target.element.classList.toggle("is-player-two", slot === 1);
  };
  scoreLine({ ...state.players[0], element: ui.player1Summary }, 0);
  scoreLine({ ...state.players[1], element: ui.player2Summary }, 1);
  updateCurrentTileAura(performance.now());

  ui.inventoryTitle.textContent = `🎒 ${player.name} 的道具欄`;
  ui.inventoryList.replaceChildren();
  ITEM_ORDER.forEach((itemType) => {
    const item = ITEM_DEFINITIONS[itemType];
    const count = player.inventory.filter((ownedItem) => ownedItem === itemType).length;
    const isActionCard = itemType !== "protection";
    const card = document.createElement(isActionCard ? "button" : "div");
    card.className = `inventory-card inventory-card-${itemType} ${count > 0 ? "has-items" : "is-empty"}`;
    if (isActionCard) {
      card.type = "button";
      card.dataset.itemType = itemType;
      card.disabled = count === 0 || !canUseInventoryItem(itemType, player);
      card.title = count === 0
        ? "尚未持有此道具。"
        : card.disabled
          ? item.timing
          : `點擊使用：${item.usage}`;
    } else {
      card.title = count > 0 ? item.usage : "尚未持有此道具。";
    }

    const badge = document.createElement("span");
    badge.className = `inventory-badge inventory-badge-${itemType}`;
    badge.textContent = `【${item.badge}】`;
    const icon = document.createElement("span");
    icon.className = "inventory-icon";
    icon.setAttribute("aria-hidden", "true");
    icon.textContent = item.emoji;
    const name = document.createElement("strong");
    name.className = "inventory-name";
    name.textContent = item.label;
    const heading = document.createElement("span");
    heading.className = "inventory-heading";
    heading.append(badge, icon, name);
    const quantity = document.createElement("strong");
    quantity.className = "inventory-count";
    quantity.textContent = `x${count}`;
    card.append(heading, quantity);

    if (count > 0) {
      const usage = document.createElement("small");
      usage.className = "inventory-usage";
      usage.textContent = item.usage;
      card.append(usage);
    }
    card.setAttribute(
      "aria-label",
      `【${item.badge}】${item.label} x${count}${count > 0 ? `。${item.usage}` : "。尚未持有，獲得後會顯示用法。"}`,
    );
    if (isActionCard) card.addEventListener("click", () => useItem(itemType));
    ui.inventoryList.append(card);
  });
  ui.inventoryNote.textContent = "提示卡用於答題；傳送卡可選擇目的地；路障、偷星、反轉卡可在擲骰前使用；保護卡自動生效。";
  ui.hintButton.disabled = !state.answerOpen || player.hintCount <= 0;
}

// 任務站或問答格顯示排序/配對互動，依挑戰來源發放對應星星。
function openTaskChallenge(mode, reward = 3) {
  state.answerOpen = false;
  state.challengeOpen = true;
  state.pendingChallenge = { mode, reward };
  ui.questionLabel.textContent = state.currentQuestion ? "ADDIE 問答" : "ADDIE 任務站";
  ui.questionCount.textContent = state.currentQuestion
    ? "題庫配對題 · 答對 +2 顆星"
    : "完成任務可得 3 顆星";
  ui.questionText.textContent = mode === "order"
    ? "請將 ADDIE 五個階段依正確流程排序。"
    : "請配對 ADDIE 英文階段與繁體中文名稱。";
  ui.optionList.replaceChildren();
  ui.optionList.classList.add("hidden");
  ui.challengeArea.replaceChildren();
  ui.challengeArea.classList.remove("hidden");
  ui.hintButton.classList.add("hidden");
  ui.hintMessage.textContent = "";
  ui.answerFeedback.textContent = "";

  if (mode === "order") {
    ADDIE_STAGES.forEach((stage, index) => {
      const row = document.createElement("label");
      row.className = "challenge-row";
      const text = document.createElement("span");
      text.textContent = stage;
      const select = document.createElement("select");
      select.dataset.orderIndex = String(index);
      select.setAttribute("aria-label", `${stage}的排序位置`);
      select.append(new Option("選擇順序", ""));
      for (let value = 1; value <= ADDIE_STAGES.length; value += 1) {
        select.append(new Option(`第 ${value} 階段`, String(value)));
      }
      row.append(text, select);
      ui.challengeArea.append(row);
    });
  } else {
    const chineseTerms = ["分析", "設計", "發展", "實施", "評鑑"];
    ["Analyze", "Design", "Develop", "Implement", "Evaluate"].forEach((term, index) => {
      const row = document.createElement("label");
      row.className = "challenge-row";
      const text = document.createElement("span");
      text.textContent = term;
      const select = document.createElement("select");
      select.dataset.matchIndex = String(index);
      select.setAttribute("aria-label", `${term}的中文配對`);
      select.append(new Option("選擇中文", ""));
      chineseTerms.forEach((chinese) => select.append(new Option(chinese, chinese)));
      row.append(text, select);
      ui.challengeArea.append(row);
    });
  }

  const submit = document.createElement("button");
  submit.id = "challenge-submit";
  submit.type = "button";
  submit.className = "button button-primary";
  submit.textContent = "確認答案";
  submit.addEventListener("click", submitTaskChallenge);
  ui.challengeArea.append(submit);
  ui.questionPanel.classList.remove("hidden");
  ui.diceButton.classList.add("hidden");
  updateHud();
}

// 驗證排序或配對答案；達到星星門檻時立即進入夕陽煙火結局。
function submitTaskChallenge() {
  const challenge = state.pendingChallenge;
  const player = getCurrentPlayer();
  if (!state.challengeOpen || !challenge || !player) return;
  const isCorrect = challenge.mode === "order"
    ? [...ui.challengeArea.querySelectorAll("[data-order-index]")]
      .every((select, index) => Number(select.value) === index + 1)
    : [...ui.challengeArea.querySelectorAll("[data-match-index]")]
      .every((select, index) => select.value === ["分析", "設計", "發展", "實施", "評鑑"][index]);

  if (!isCorrect) {
    ui.answerFeedback.textContent = challenge.mode === "order"
      ? "再檢查一次流程：Analyze → Design → Develop → Implement → Evaluate。"
      : "配對有誤，請記得 A 分析、D 設計、D 發展、I 實施、E 評鑑。";
    ui.answerFeedback.style.color = "#a34f45";
    playAnswerSound("wrong");
    ui.challengeArea.querySelectorAll("select").forEach((select) => { select.value = ""; });
    return;
  }

  state.challengeOpen = false;
  player.stars += challenge.reward;
  showScoreFloat(`+${challenge.reward} ⭐`, "gain");
  ui.answerFeedback.textContent = `挑戰完成！+${challenge.reward} 顆星，做得很好！`;
  ui.answerFeedback.style.color = "#287a4a";
  playAnswerSound("correct");
  updateHud();
  if (checkStarVictory(player)) return;
  state.answerTimer = window.setTimeout(closeChallenge, 1700);
}

function closeChallenge() {
  state.answerTimer = 0;
  ui.questionPanel.classList.add("hidden");
  ui.challengeArea.classList.add("hidden");
  ui.optionList.classList.remove("hidden");
  ui.hintButton.classList.remove("hidden");
  state.challengeOpen = false;
  state.pendingChallenge = null;
  if (state.currentQuestion) {
    state.answeredQuestionIds.add(String(state.currentQuestion.id));
    state.currentQuestion = null;
  }
  finishCurrentTurn();
}
// 飛碟吸起角色，帶著角色飛往指定棋盤格。
function animateUfoTeleport(player, target, destinationIndex, generation) {
  return new Promise(resolve => {
    const start = player.root.position.clone();
    const originalScale = player.modelPivot.scale.clone();

    const ufo = new THREE.Group();

    const bodyMaterial = new THREE.MeshStandardMaterial({
      color: 0xd8edf5,
      metalness: 0.65,
      roughness: 0.28,
      emissive: 0x6bbbd0,
      emissiveIntensity: 0.45
    });

    const body = new THREE.Mesh(
      new THREE.CylinderGeometry(0.38, 0.85, 0.2, 32),
      bodyMaterial
    );
    ufo.add(body);

    const dome = new THREE.Mesh(
      new THREE.SphereGeometry(
        0.42, 24, 16, 0, Math.PI * 2, 0, Math.PI / 2
      ),
      new THREE.MeshStandardMaterial({
        color: 0x9edce9,
        transparent: true,
        opacity: 0.82,
        roughness: 0.18
      })
    );
    dome.position.y = 0.09;
    ufo.add(dome);

    const rim = new THREE.Mesh(
      new THREE.TorusGeometry(0.76, 0.07, 12, 32),
      new THREE.MeshStandardMaterial({
        color: 0xffe7a5,
        emissive: 0xffce69,
        emissiveIntensity: 0.8
      })
    );
    rim.rotation.x = Math.PI / 2;
    ufo.add(rim);

    // 飛碟下方的藍色吸引光束。
    const beamMaterial = new THREE.MeshBasicMaterial({
      color: 0xa9ecff,
      transparent: true,
      opacity: 0,
      side: THREE.DoubleSide,
      depthWrite: false
    });

    const beam = new THREE.Mesh(
      new THREE.ConeGeometry(0.76, 2.3, 24, 1, true),
      beamMaterial
    );
    beam.rotation.x = Math.PI;
    beam.position.y = -1.2;
    ufo.add(beam);

    const light = new THREE.PointLight(0x8ee7ff, 2.2, 7, 1.6);
    light.position.y = -0.25;
    ufo.add(light);

    scene.add(ufo);

    const startTime = performance.now();
    const duration = 2000;
    const liftHeight = 2.1;

    function ease(t) {
      return t * t * (3 - 2 * t);
    }

    function cleanup() {
      scene.remove(ufo);

      ufo.traverse(object => {
        if (object.geometry) object.geometry.dispose();

        if (object.material) {
          const materials = Array.isArray(object.material)
            ? object.material
            : [object.material];

          materials.forEach(material => material.dispose());
        }
      });

      player.modelPivot.scale.copy(originalScale);
    }

    function frame(now) {
      if (generation !== state.generation) {
        cleanup();
        resolve();
        return;
      }

      const p = Math.min((now - startTime) / duration, 1);

      let travel;
      let lift;

      if (p < 0.22) {
        travel = 0;
        lift = liftHeight * ease(p / 0.22);
      } else if (p < 0.78) {
        travel = ease((p - 0.22) / 0.56);
        lift = liftHeight + Math.sin(travel * Math.PI) * 0.22;
      } else {
        travel = 1;
        lift = liftHeight * (1 - ease((p - 0.78) / 0.22));
      }

      const x = THREE.MathUtils.lerp(start.x, target.x, travel);
      const z = THREE.MathUtils.lerp(start.z, target.z, travel);
      const baseY = THREE.MathUtils.lerp(start.y, target.y, travel);

      player.root.position.set(x, baseY + lift, z);

      player.modelPivot.scale
        .copy(originalScale)
        .multiplyScalar(1 - 0.2 * Math.sin(p * Math.PI));

      ufo.position.set(x, baseY + lift + 2.05, z);
      ufo.rotation.y = now * 0.0018;

      const appear = Math.min(1, p / 0.12, (1 - p) / 0.12);
      ufo.scale.setScalar(Math.max(0.001, appear));

      beamMaterial.opacity = Math.sin(p * Math.PI) * 0.4;

      if (p < 1) {
        requestAnimationFrame(frame);
      } else {
        player.root.position.copy(target);
        player.modelPivot.rotation.y =
          ROUTE_FACE_YAWS[destinationIndex] +
          getCharacterFacingOffset(player.character);

        cleanup();
        resolve();
      }
    }

    requestAnimationFrame(frame);
  });
}


// 傳送完成後，沿用原本棋盤落點效果。
async function performTeleport(player, destinationIndex, itemIndex) {
  if (
    !player ||
    state.scene !== "playing" ||
    state.isMoving ||
    state.isRolling
  ) return;

  if (
    !Number.isInteger(destinationIndex) ||
    destinationIndex < 0 ||
    destinationIndex >= boardTileGroups.length
  ) return;

  if (player.inventory[itemIndex] !== "teleport") return;

  const generation = state.generation;
  const previousIndex = player.positionIndex;
  const previousPosition = player.root.position.clone();

  player.inventory.splice(itemIndex, 1);

  state.challengeOpen = false;
  state.isMoving = true;
  ui.diceButton.disabled = true;

  ui.questionPanel.classList.add("hidden");
  ui.challengeArea.classList.add("hidden");
  ui.optionList.classList.remove("hidden");
  ui.hintButton.classList.remove("hidden");

  setActivePlayer(player);
  player.positionIndex = destinationIndex;
  updateHud();

  try {
    const target = getPlayerPositionForRoute(destinationIndex, player);

    await animateUfoTeleport(
      player,
      target,
      destinationIndex,
      generation
    );
  } catch (error) {
    console.error("飛碟傳送失敗：", error);

    if (generation === state.generation) {
      player.positionIndex = previousIndex;
      player.root.position.copy(previousPosition);
      player.inventory.splice(
        Math.min(itemIndex, player.inventory.length),
        0,
        "teleport"
      );

      state.isMoving = false;
      ui.diceButton.disabled = false;
      updateHud();
      showToast("傳送失敗，道具已退還。");
    }
    return;
  }

  if (generation !== state.generation || state.scene !== "playing") return;

  state.isMoving = false;
  ui.diceButton.disabled = false;

  updateHud();

  showEventNotice(
    "🛸 星際傳送成功！",
    `已抵達第 ${destinationIndex + 1} 格：${TILE_BY_INDEX.get(destinationIndex).label}。`
  );

  await handleCurrentTile(player, true);

  if (
    state.scene === "playing" &&
    !state.answerOpen &&
    !state.challengeOpen
  ) {
    finishCurrentTurn();
  }
}
// 偷星卡：讓星星從對手角色飛向使用者。
function animateStealStars(sourcePlayer, targetPlayer, amount) {
  if (!sourcePlayer?.root || !targetPlayer?.root || amount <= 0) return;

  const generation = state.generation;

  const from = sourcePlayer.root.getWorldPosition(
    new THREE.Vector3()
  );
  from.y += 1.15;

  const to = targetPlayer.root.getWorldPosition(
    new THREE.Vector3()
  );
  to.y += 1.15;

  // 以 Canvas 製作真正的星星貼圖。
  const canvas = document.createElement("canvas");
  canvas.width = 128;
  canvas.height = 128;

  const ctx = canvas.getContext("2d");
  ctx.font = "105px serif";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.fillText("⭐", 64, 68);

  const texture = new THREE.CanvasTexture(canvas);
  texture.colorSpace = THREE.SRGBColorSpace;

  const stars = [];

  for (let i = 0; i < Math.min(amount, 3); i++) {
    const material = new THREE.SpriteMaterial({
      map: texture,
      transparent: true,
      depthWrite: false
    });

    const star = new THREE.Sprite(material);
    star.scale.set(0.68, 0.68, 1);
    scene.add(star);

    stars.push({
      star,
      start: from.clone().add(
        new THREE.Vector3((i - 1) * 0.17, 0, 0)
      ),
      end: to.clone().add(
        new THREE.Vector3((i - 1) * 0.12, 0, 0)
      ),
      delay: i * 110
    });
  }

  const startedAt = performance.now();

  function animate(now) {
    if (generation !== state.generation) {
      cleanup();
      return;
    }

    let unfinished = false;

    stars.forEach(({ star, start, end, delay }) => {
      const raw = (now - startedAt - delay) / 850;

      if (raw < 0) {
        star.visible = false;
        unfinished = true;
        return;
      }

      const p = Math.min(raw, 1);
      const eased = p * p * (3 - 2 * p);

      star.visible = true;
      star.position.lerpVectors(start, end, eased);
      star.position.y += Math.sin(p * Math.PI) * 1.1;
      star.material.rotation = p * Math.PI * 2;

      if (p < 1) unfinished = true;
    });

    if (unfinished) {
      requestAnimationFrame(animate);
    } else {
      cleanup();
    }
  }

  function cleanup() {
    stars.forEach(({ star }) => {
      scene.remove(star);
      star.material.dispose();
    });

    texture.dispose();
  }

  requestAnimationFrame(animate);
}


// 路障卡：在對手目前位置放置一個三角錐。
function createRoadblockMarker(player) {
  removeRoadblockMarker(player);

  if (!player?.root) return;

  const position = player.root.getWorldPosition(
    new THREE.Vector3()
  );

  const marker = new THREE.Group();
  marker.name = `roadblock-${player.id}`;

  marker.position.set(position.x, 0.24, position.z);

  const orangeMaterial = new THREE.MeshStandardMaterial({
    color: 0xff8b35,
    roughness: 0.72
  });

  const whiteMaterial = new THREE.MeshStandardMaterial({
    color: 0xfff8e9,
    roughness: 0.65
  });

  // 黑灰色底座。
  const base = new THREE.Mesh(
    new THREE.CylinderGeometry(0.35, 0.39, 0.12, 20),
    new THREE.MeshStandardMaterial({
      color: 0x56636b,
      roughness: 0.82
    })
  );

  base.position.y = 0.06;
  marker.add(base);

  // 橘色三角錐。
  const cone = new THREE.Mesh(
    new THREE.CylinderGeometry(0.035, 0.28, 0.76, 20),
    orangeMaterial
  );

  cone.position.y = 0.48;
  cone.castShadow = true;
  marker.add(cone);

  // 白色反光條。
  const stripe = new THREE.Mesh(
    new THREE.TorusGeometry(0.19, 0.045, 8, 20),
    whiteMaterial
  );

  stripe.rotation.x = Math.PI / 2;
  stripe.position.y = 0.43;
  marker.add(stripe);

  // 底部警示光環。
  const warningRing = new THREE.Mesh(
    new THREE.TorusGeometry(0.46, 0.025, 8, 24),
    new THREE.MeshBasicMaterial({
      color: 0xffb15d,
      transparent: true,
      opacity: 0.85
    })
  );

  warningRing.rotation.x = Math.PI / 2;
  warningRing.position.y = 0.025;
  marker.add(warningRing);

  scene.add(marker);
  player.roadblockMarker = marker;
}


// 移除已經解除的路障。
function removeRoadblockMarker(player) {
  if (!player?.roadblockMarker) return;

  const marker = player.roadblockMarker;
  scene.remove(marker);

  marker.traverse(object => {
    if (object.geometry) object.geometry.dispose();

    if (object.material) {
      const mats = Array.isArray(object.material)
        ? object.material
        : [object.material];

      mats.forEach(material => material.dispose());
    }
  });

  player.roadblockMarker = null;
}
// 提示卡和消去卡在答題期間手動使用；保護卡只會在負面命運時自動消耗。
function useItem(itemType) {
  const player = getCurrentPlayer();

  if (!player || state.scene !== "playing") return;

  const itemIndex = player.inventory.indexOf(itemType);
  if (itemIndex < 0) return;

  

  if (!canUseInventoryItem(itemType, player)) {
    showToast("目前無法使用這張道具卡。");
    return;
  }
  playGameSound(itemType);

  if (itemType === "hint") {
    player.inventory.splice(itemIndex, 1);
    ui.hintMessage.textContent = `提示卡：${state.currentQuestion.hint}`;
    updateHud();
    return;
  }
  

 // 星際傳送卡：直接點擊棋盤選擇目的地。
if (itemType === "teleport") {
  teleportSelection = {
    playerId: player.id,
    itemIndex,
    generation: state.generation
  };

  state.challengeOpen = true;

  // 收起道具欄，讓玩家直接點擊棋盤。
  ui.inventoryPanel.classList.add("hidden");
  ui.inventoryToggle.setAttribute("aria-expanded", "false");
  ui.inventoryToggle.textContent = "🎒";

  ui.questionPanel.classList.add("hidden");
  ui.challengeArea.classList.add("hidden");

  ui.diceButton.disabled = true;

  showToast(
    "🛸 飛碟已準備！直接點擊棋盤上想前往的格子。",
    5000
  );

  return;
}

  // 路障、偷星、反轉卡。
  const opponent = state.players.find(
    candidate => candidate.id !== player.id
  );

  if (!opponent) return;

  player.inventory.splice(itemIndex, 1);

  const protectionIndex = opponent.inventory.indexOf("protection");

      if (protectionIndex >= 0) {
      opponent.inventory.splice(protectionIndex, 1);
      showEventNotice("保護卡抵銷！", `${opponent.name} 的保護卡抵銷了${ITEM_DEFINITIONS[itemType].label}。`);
      updateHud();
      return;
    }
  if (itemType === "cone") {
  opponent.skipNextTurn = true;

  // 在對手目前所在的位置放置三角錐。
  createRoadblockMarker(opponent);

  showEventNotice(
    "🚧 路障卡生效！",
    `${opponent.name} 的位置出現了路障，下一回合必須停一次。`
  );

} else if (itemType === "steal") {
  const stolen = Math.min(8, opponent.stars);

  // 星星飛出動畫。
  if (stolen > 0) {
    animateStealStars(opponent, player, stolen);
  }

  opponent.stars -= stolen;
  player.stars += stolen;

  showEventNotice(
    "⭐ 偷星卡生效！",
    `從 ${opponent.name} 身上吸取了 ${stolen} 顆星星！`
  );

  showScoreFloat(`+${stolen} ⭐`, "gain");

} else if (itemType === "reverse") {
  opponent.nextDirection = -1;

  showEventNotice(
    "反轉卡生效！",
    `${opponent.name} 下一回合必須逆向移動。`
  );
}
}

function checkStarVictory() {
  // 新版改為 16 個玩家回合後比較資產，不再以星星門檻提前結束。
  return false;
}

const FATE_EVENTS = [
  { type: "stars", value: 1, negative: false, text: "命運眷顧：獲得 1 顆星！" },
  { type: "stars", value: 2, negative: false, text: "好運降臨：獲得 2 顆星！" },
  { type: "move", value: 1, negative: false, text: "順風前進：前進 1 格！" },
  { type: "move", value: 2, negative: false, text: "一路順風：前進 2 格！" },
  { type: "move", value: -1, negative: true, text: "踩到泥濘：倒退 1 格。" },
  { type: "move", value: -2, negative: true, text: "迷路了：倒退 2 格。" },
  { type: "stars", value: -1, negative: true, text: "星星滑走了：失去 1 顆星。" },
];

// 命運卡只執行星星或位移；倒退不觸發落點格，前進只處理最終落點。
async function resolveFate(player, allowChain) {
  const event = FATE_EVENTS[Math.floor(Math.random() * FATE_EVENTS.length)];
  
  if (event.type === "stars") {
    if (event.value < 0 && player.stars < Math.abs(event.value)) {
      player.stars = 0;
      updateHud();
      showEventNotice("破產判定", `${player.name} 無法支付負面事件費用，星星不足以繼續遊戲。`);
      const opponent = state.players.find((candidate) => candidate.id !== player.id);
      if (opponent) finishMatch(opponent);
      return true;
    }
    player.stars = Math.max(0, player.stars + event.value);
    updateHud();
    if (event.value > 0) {
      showEventNotice("獲得星星", `命運卡：+${event.value} 顆星星`);
      showScoreFloat(`+${event.value} ⭐`, "gain");
    } else {
      showEventNotice("扣除星星", `命運卡：-${Math.abs(event.value)} 顆星星（星星最低為 0）`);
      showScoreFloat(`-${Math.abs(event.value)} ⭐`, "loss");
    }
    if (event.value > 0 && checkStarVictory(player)) return true;
  } else if (event.type === "move") {
    showToast(`🎴 ${event.text}`, 1800);
    for (let step = 0; step < Math.abs(event.value); step += 1) {
      await movePlayerOneStep(player, Math.sign(event.value));
    }
    if (event.value < 0) {
      showToast(`已退回第 ${player.positionIndex + 1} 格，請再擲骰。`, 2200);
      return true;
    }
    if (allowChain && state.scene === "playing") return handleCurrentTile(player, false);
  }
  return false;
}

// 踩到地產時依狀態購買、升級或支付過路費。
function handlePropertyTile(player, tileIndex) {
  const property = state.properties.get(tileIndex);
  if (!property?.ownerId) {
    state.pendingPropertyAction = { index: tileIndex, action: "buy" };
    const questionStarted = renderQuestion();
    if (!questionStarted) state.pendingPropertyAction = null;
    return questionStarted;
  }
  if (property.ownerId === player.id) {
    if (property.level >= MAX_PROPERTY_LEVEL) {
      showEventNotice("最高等級", `${TILE_BY_INDEX.get(tileIndex).label} 已升到 Lv.${MAX_PROPERTY_LEVEL}！`);
      return false;
    }
    const upgradeCost = getUpgradeCost(property);

if (player.stars < upgradeCost) {
  showEventNotice(
    "星星不足",
    `升級需要 ${upgradeCost} 顆星，目前有 ${player.stars} 顆。`
  );
  return false;
}
    openUpgradeMenu(tileIndex);
    return true;
  }
  const owner = state.players.find((candidate) => candidate.id === property.ownerId);
  if (!owner) return false;
  const rent = BASE_RENT + Math.max(0, property.level - 1) * RENT_INCREASE_PER_LEVEL;
  if (player.stars < rent) {
    player.stars = 0;
    updateHud();
    showEventNotice("破產判定", `${player.name} 無法支付 ${rent} 顆星房租，星星不足以繼續遊戲。`);
    finishMatch(owner);
    return true;
  }
  player.stars -= rent;
  owner.stars += rent;
  showEventNotice("踩到對手的房子！", `${player.name} 支付 ${rent} 顆星過路費給 ${owner.name}（Lv.${property.level}，原租金 ${rent}）。`);
  showScoreFloat(`-${rent} ⭐`, "loss");
  updateHud();
  return false;
}

function addMenuButton(label, onClick, primary = false, disabled = false) {
  const button = document.createElement("button");
  button.type = "button";
  button.className = `button ${primary ? "button-primary" : "button-soft"}`;
  button.textContent = label;
  button.disabled = disabled;
  button.addEventListener("click", onClick);
  ui.challengeArea.append(button);
  return button;
}
function openItemShop(player) {
  state.challengeOpen = true;

  ui.questionLabel.textContent = "🛍️ 星光道具商店";
  ui.questionCount.textContent = `目前星星：${player.stars}`;
  ui.questionText.textContent = "選擇想購買的道具，每種最多持有 3 張。";

  ui.optionList.classList.add("hidden");
  ui.challengeArea.replaceChildren();
  ui.challengeArea.classList.remove("hidden");
  ui.hintButton.classList.add("hidden");
  ui.diceButton.classList.add("hidden");
  ui.questionPanel.classList.remove("hidden");

  function closeShop() {
    state.challengeOpen = false;
    ui.questionPanel.classList.add("hidden");
    ui.challengeArea.classList.add("hidden");
    ui.optionList.classList.remove("hidden");
    ui.hintButton.classList.remove("hidden");
    ui.diceButton.classList.remove("hidden");
    updateHud();
    finishCurrentTurn();
  }

  function buyItem(itemType) {
  const price = SHOP_ITEM_PRICES[itemType];

  const count = player.inventory.filter(
    item => item === itemType
  ).length;

  // 星星不足：不能購買，但不會判負。
  if (player.stars < price) {
    showToast("⭐ 星星不足，無法購買這項道具！");
    return;
  }

  // 道具持有數量已滿。
  if (count >= 3) {
    showToast("道具已達持有上限！");
    return;
  }

  // 購買成功，扣除星星並取得道具。
  player.stars -= price;
  player.inventory.push(itemType);
  player.itemObtainedThisLap = true;

  playGameSound(itemType);
  updateHud();

  // 購買後星星歸零，立即判定破產。
  if (player.stars === 0) {
    const opponent = state.players.find(
      candidate => candidate.id !== player.id
    );

    showEventNotice(
      "💔 破產判定！",
      `${player.name} 購買道具後星星歸零，遊戲結束！`
    );

    finishMatch(opponent);
    return;
  }

  showEventNotice(
    "購買成功！",
    `獲得 ${ITEM_DEFINITIONS[itemType].label}！`
  );

  closeShop();
}
  ITEM_ORDER.forEach(itemType => {
    const item = ITEM_DEFINITIONS[itemType];
    const price = SHOP_ITEM_PRICES[itemType];
    const count = player.inventory.filter(x => x === itemType).length;

    const full = count >= 3;
    const poor = player.stars < price;

    let status = "";
    if (full) status = "（已達持有上限）";
    else if (poor) status = "（星星不足）";

    addMenuButton(
      `${item.emoji} ${item.label}（${price} ⭐）${status}`,
      () => buyItem(itemType),
      false,
      full || poor
    );
  });

  addMenuButton("離開商店", closeShop);

  if (player.isAI) {
    window.setTimeout(() => {
      const choice = ITEM_ORDER.find(type =>
        player.stars >= SHOP_ITEM_PRICES[type] &&
        player.inventory.filter(x => x === type).length < 3
      );

      if (choice) buyItem(choice);
      else closeShop();
    }, 700);
  }

  updateHud();
}

function openUpgradeMenu(tileIndex) {
  const player = getCurrentPlayer();
  const property = state.properties.get(tileIndex);
  if (!player || !property) return;
  const upgradeCost = getUpgradeCost(property);
  state.challengeOpen = true;
  state.pendingPropertyAction = { index: tileIndex, action: "upgrade" };
  ui.questionLabel.textContent = `${player.name} 的房產`;
  ui.questionCount.textContent =
  `目前 Lv.${property.level} · 升級費 ${upgradeCost} 星`;
  ui.questionText.textContent = `這是你的「${TILE_BY_INDEX.get(tileIndex).label}」！要挑戰 ADDIE 問題升級，還是保留目前等級？`;
  ui.optionList.classList.add("hidden");
  ui.challengeArea.replaceChildren();
  ui.challengeArea.classList.remove("hidden");
  ui.hintButton.classList.add("hidden");
  ui.hintMessage.textContent = "";
  ui.answerFeedback.textContent =
  `答對後還需要支付 ${upgradeCost} 顆星，房屋才會升級。`;
  ui.questionPanel.classList.remove("hidden");
  ui.diceButton.classList.add("hidden");
  addMenuButton("挑戰升級（回答一題）", () => {
    state.challengeOpen = false;
    renderQuestion();
  }, true, false);
  addMenuButton("這次先不升級", () => finishPropertyInteraction(false));
  updateHud();
  if (player.isAI) {
    window.clearTimeout(state.cpuTimer);
    state.cpuTimer = window.setTimeout(() => {
      const challengeButton = ui.challengeArea.querySelector("button");
      if (challengeButton && !challengeButton.disabled && Math.random() < 0.72) challengeButton.click();
      else finishPropertyInteraction(false);
    }, 850);
  }
}

function showPropertyDecision() {
  state.answerTimer = 0;
  const player = getCurrentPlayer();
  const pending = state.pendingPropertyAction;
  if (!player || !pending || state.scene !== "playing") { closeQuestion(); return; }
  const property = state.properties.get(pending.index);
const upgradeCost = getUpgradeCost(property);

const actionText = pending.action === "buy"
  ? `花 ${PROPERTY_COST} 顆星購買`
  : `花 ${upgradeCost} 顆星升級`;

const required = pending.action === "buy"
  ? PROPERTY_COST
  : upgradeCost;
  const affordable = pending.affordableBeforeAnswer === undefined
    ? player.stars >= required
    : pending.affordableBeforeAnswer;
  if (!affordable) {
    const insufficientMessage = pending.action === "buy"
      ? "回答正確！但是星星不足，暫時無法購買房產"
      : "回答正確！但是星星不足，暫時無法升級房產";
    ui.questionLabel.textContent = pending.action === "buy" ? "房產交易" : "房產升級";
    ui.questionCount.textContent = insufficientMessage;
    ui.questionText.textContent = "已額外獲得 3 顆星，下一次再累積足夠星星後可重新嘗試。";
    ui.optionList.classList.add("hidden");
    ui.challengeArea.replaceChildren();
    ui.challengeArea.classList.remove("hidden");
    ui.hintButton.classList.add("hidden");
    ui.answerFeedback.textContent = insufficientMessage;
    addMenuButton("繼續冒險", () => finishPropertyInteraction(false), true);
    state.challengeOpen = true;
    updateHud();
    if (player.isAI) {
      window.clearTimeout(state.cpuTimer);
      state.cpuTimer = window.setTimeout(() => finishPropertyInteraction(false), 900);
    }
    return;
  }
  state.challengeOpen = true;
  ui.questionLabel.textContent = "答對了！要進行交易嗎？";
  ui.questionCount.textContent = pending.action === "buy" ? "新房產" : `房屋升級 Lv.${property?.level || 1} → Lv.${(property?.level || 1) + 1}`;
  ui.questionText.textContent = affordable
    ? `你可以${actionText}「${TILE_BY_INDEX.get(pending.index).label}」。`
    : `星星不夠，無法${actionText}；可以先保留星星。`;
  ui.optionList.classList.add("hidden");
  ui.challengeArea.replaceChildren();
  ui.challengeArea.classList.remove("hidden");
  ui.hintButton.classList.add("hidden");
  ui.answerFeedback.textContent = "選擇是否交易。購買後別人踩到你的房子，就要付過路費！";
  addMenuButton(
  pending.action === "buy"
    ? `購買房子（-${PROPERTY_COST} ⭐）`
    : `升級房子（-${upgradeCost} ⭐）`,
    () => finishPropertyInteraction(true), true, !affordable);
  addMenuButton("先不要", () => finishPropertyInteraction(false));
  updateHud();
  if (player.isAI) {
    window.clearTimeout(state.cpuTimer);
    state.cpuTimer = window.setTimeout(() => {
      const accept = ui.challengeArea.querySelector("button");
      if (
  accept &&
  !accept.disabled &&
  (pending.action === "buy" ||
    player.stars >= upgradeCost + QUESTION_REWARD)
) {
  accept.click();
}
      else finishPropertyInteraction(false);
    }, 800);
  }
}

function finishPropertyInteraction(accept) {
  const player = getCurrentPlayer();
  const pending = state.pendingPropertyAction;
  if (!player || !pending) return;
  const property = state.properties.get(pending.index);
  const cost = pending.action === "buy"
  ? PROPERTY_COST
  : getUpgradeCost(property);
  if (accept && property && player.stars >= cost) {
    player.stars -= cost;
    if (pending.action === "buy") {
      property.ownerId = player.id;
      property.level = 1;
      showEventNotice("購買成功！", `${player.name} 買下「${TILE_BY_INDEX.get(pending.index).label}」！`);
    } else {
      property.level = Math.min(MAX_PROPERTY_LEVEL, property.level + 1);
      showEventNotice("升級成功！", `「${TILE_BY_INDEX.get(pending.index).label}」升到 Lv.${property.level}，過路費提高！`);
    }
    updatePropertyVisual(pending.index);
        playGameSound(
      pending.action === "buy" ? "build" : "upgrade"
    );
    showScoreFloat(`-${cost} ⭐`, "loss");
  } else if (accept) showToast("星星不足，這次先不交易。");
  else showToast("保留星星，繼續冒險！");
  state.pendingPropertyAction = null;
  state.challengeOpen = false;
  closeQuestion();
  updateHud();
}

function finishPropertyInteractionWithoutQuestion() {
  state.pendingPropertyAction = null;
  state.challengeOpen = false;
  ui.questionPanel.classList.add("hidden");
  ui.challengeArea.classList.add("hidden");
  ui.optionList.classList.remove("hidden");
  ui.hintButton.classList.remove("hidden");
  finishCurrentTurn();
}

// 最終落點才觸發事件；問答格、地產格、道具格和命運格各有不同效果。
async function handleCurrentTile(player, allowChain = true) {
  const tile = TILE_BY_INDEX.get(player.positionIndex);
  if (tile.type === "question") return renderQuestion();
  if (tile.type === "shop") return openItemShop(player);
  if (tile.type === "property") return handlePropertyTile(player, tile.index);
  if (tile.type === "chance") {
    const itemTypes = ITEM_ORDER;
    const itemType = itemTypes[Math.floor(Math.random() * itemTypes.length)];
    const count = player.inventory.filter((owned) => owned === itemType).length;
    if (count >= 3) {
      showEventNotice("道具已滿！", `${ITEM_DEFINITIONS[itemType].label}最多只能持有 3 張，本次補給改為獲得 2 顆星。`);
      player.stars += 2;
      updateHud();
      showScoreFloat("+2 ⭐", "gain");
    } else {
      player.inventory.push(itemType);
      player.itemObtainedThisLap = true;
      updateHud();
      showEventNotice("道具補給！", `獲得${ITEM_DEFINITIONS[itemType].label}，已放入道具欄！`);
    }
    return false;
  }
  if (tile.type === "fate") return resolveFate(player, allowChain);
  if (tile.type === "bonus") {
    const bonus = 3;
    player.stars += bonus;
    updateHud();
    showEventNotice("星光獎勵！", `你找到隱藏星光，獲得 ${bonus} 顆星！`);
    showScoreFloat(`+${bonus} ⭐`, "gain");
    return false;
  }
  return false;
}

// 玩家棋子逐格平滑跳動與轉向；每人的 root/pivot 都是獨立的。
function animatePlayerTo(player, target, destinationIndex, duration = 390) {
  const generation = state.generation;
  return new Promise((resolve) => {
    const start = player.root.position.clone();
    const moveYaw = ROUTE_FACE_YAWS[destinationIndex] ?? getMovementYaw(start, target);
    const targetYaw = moveYaw + (player.currentDirection < 0 ? Math.PI : 0) + getCharacterFacingOffset(player.character);
    const startYaw = player.modelPivot.rotation.y;
    const yawDelta = Math.atan2(
      Math.sin(targetYaw - startYaw),
      Math.cos(targetYaw - startYaw),
    );

    const begin = performance.now();
    const moveFrame = (now) => {
      if (generation !== state.generation) {
        resolve();
        return;
      }
      const progress = Math.min((now - begin) / duration, 1);
      const eased = progress * progress * (3 - 2 * progress);
      player.root.position.lerpVectors(start, target, eased);
      player.root.position.y = Math.sin(progress * Math.PI) * 0.16;
      player.modelPivot.rotation.y = startYaw + yawDelta * eased;
      if (progress < 1) {
        walkAnimationId = requestAnimationFrame(moveFrame);
      } else {
        player.root.position.copy(target);
        player.modelPivot.rotation.y = targetYaw;
        resolve();
      }
    };
    walkAnimationId = requestAnimationFrame(moveFrame);
  });
}

// 平滑前進或後退一格，棋子停在格子的正中心。
async function movePlayerOneStep(player, direction = 1) {
  const previousIndex = player.positionIndex;
  player.positionIndex = (player.positionIndex + direction + route.length) % route.length;
  player.currentDirection = direction;
  if (previousIndex !== 0 && player.positionIndex === 0) {
    if (direction > 0 && previousIndex === route.length - 1) completeLap(player);
    else celebrateStartArrival(player, false);
    player.stars += PASS_START_BONUS;
    showScoreFloat(`+${PASS_START_BONUS} ⭐`, "gain");
  }
  await animatePlayerTo(
    player,
    getPlayerPositionForRoute(player.positionIndex, player),
    player.positionIndex,
  );
  updateHud();
}

// 每位玩家完成一次擲骰與落點事件後，換另一位玩家；整場共 16 個玩家回合。
function scheduleComputerTurn() {
  const player = getCurrentPlayer();
  if (!player?.isAI || state.scene !== "playing") return;
  ui.diceButton.disabled = true;
  showToast("🤖 電腦正在思考下一步……", 1600);
  window.clearTimeout(state.cpuTimer);
  state.cpuTimer = window.setTimeout(() => {
    if (state.scene !== "playing" || getCurrentPlayer()?.id !== player.id) return;
    const disruptiveItems = ["cone", "steal", "reverse"].filter((type) => player.inventory.includes(type));
    if (disruptiveItems.length && Math.random() < 0.38) {
      const chosen = disruptiveItems[Math.floor(Math.random() * disruptiveItems.length)];
      useItem(chosen);
    }
    rollDice();
  }, 900);
}

function finishCurrentTurn() {
  if (state.scene !== "playing" || state.answerOpen || state.challengeOpen) return;
  state.completedTurns += 1;
  state.currentPlayerIndex = (state.currentPlayerIndex + 1) % state.players.length;
  state.turnCount = state.completedTurns + 1;
  const nextPlayer = getCurrentPlayer();
  setActivePlayer(nextPlayer);
  updateHud();
  ui.questionPanel.classList.add("hidden");
  ui.challengeArea.classList.add("hidden");
  ui.optionList.classList.remove("hidden");
  ui.hintButton.classList.remove("hidden");
  ui.diceButton.classList.remove("hidden");
  ui.diceButton.disabled = false;
  if (nextPlayer.skipNextTurn) {
    removeRoadblockMarker(nextPlayer);
    nextPlayer.skipNextTurn = false;
    ui.diceButton.disabled = true;
    showEventNotice("路障生效！", `${nextPlayer.name} 這回合必須停一次。`);
    state.cpuTimer = window.setTimeout(finishCurrentTurn, 1200);
    return;
  }
  showToast(`${nextPlayer.name} 的回合！請擲骰。`, 1800);
  if (nextPlayer.isAI) scheduleComputerTurn();
}

// 答題後關閉題目卡，並換下一位玩家。
function closeQuestion() {
  state.answerTimer = 0;
  ui.questionPanel.classList.add("hidden");
  ui.optionList.classList.remove("hidden");
  ui.challengeArea.classList.add("hidden");
  ui.hintButton.classList.remove("hidden");
  state.currentQuestion = null;
  state.pendingPropertyAction = null;
  state.challengeOpen = false;
  finishCurrentTurn();
}

// 擲中央立體骰子，角色依順時針或反轉方向沿 7×7 外圈移動。
async function rollDice() {
  const player = getCurrentPlayer();
  if (state.scene !== "playing" || state.isRolling || state.isMoving || state.answerOpen || state.challengeOpen || !player) return;
  const generation = state.generation;
  setActivePlayer(player);
  state.isRolling = true;
  state.isMoving = true;
  ui.diceButton.disabled = true;
  try {
    const steps = 1 + Math.floor(Math.random() * 6);
    ui.diceButton.dataset.lastRoll = String(steps);
    const direction = player.nextDirection === -1 ? -1 : 1;
    player.nextDirection = 1;
    playTone("dice");
    showToast("🎲 中央骰子正在翻滾……");
    await animateDiceRoll(steps);
    if (generation !== state.generation) return;
    showToast(`🎲 骰子停在 ${steps} 點，${player.name} 開始移動！`);

    for (let step = 0; step < steps; step += 1) {
      await movePlayerOneStep(player, direction);
      if (generation !== state.generation || state.scene !== "playing") break;
      if (step < steps - 1) await new Promise((resolve) => window.setTimeout(resolve, 110));
    }
    console.info("擲骰步數與落點：", { player: player.name, steps, positionIndex: player.positionIndex, direction });
    if (generation !== state.generation) return;
  } catch (error) {
    console.error("擲骰或角色移動失敗：", error);
    showToast("擲骰失敗，已解除回合鎖定，請再試一次。", 2200);
  } finally {
    state.isRolling = false;
    state.isMoving = false;
  }

  if (generation !== state.generation || state.scene !== "playing") return;
  // 棋子抵達最終落點後先結束移動狀態，讓提示／消去卡能在答題面板中正常啟用。
  if (state.scene === "playing") await handleCurrentTile(player, true);
  if (state.scene === "playing" && !state.answerOpen && !state.challengeOpen) finishCurrentTurn();
}

// 資產值＝剩餘星星＋房產成本＋升級投資；以此判定最終勝負。
function calculateNetWorth(player) {
  const owned = [...state.properties.values()].filter((property) => property.ownerId === player.id);
  return player.stars + owned.reduce(
  (sum, property) => sum + getPropertyInvestmentValue(property),
  0
);
}// 頒獎時產生彩帶和星星粒子。
function createVictoryConfetti() {
  const container = ui.endScreen.querySelector(".victory-confetti");

  if (!container) return;

  container.replaceChildren();

  const colors = [
    "#f4d27c",
    "#e9b7c9",
    "#b7dced",
    "#cbbbe7",
    "#c6dfc7",
    "#fff7df"
  ];

  for (let i = 0; i < 48; i++) {
    const piece = document.createElement("i");

    piece.style.left = `${Math.random() * 100}%`;
    piece.style.backgroundColor = colors[i % colors.length];

    piece.style.setProperty(
      "--fall-time",
      `${3 + Math.random() * 2}s`
    );

    piece.style.setProperty(
      "--fall-delay",
      `${Math.random() * -2.5}s`
    );

    piece.style.setProperty(
      "--drift",
      `${Math.round(Math.random() * 180 - 90)}px`
    );

    container.append(piece);
  }
}
// 勝利時播放原創歡快的勝利號角。
function playVictoryCheer() {
  try {
    const AudioContextClass =
      window.AudioContext || window.webkitAudioContext;

    if (!AudioContextClass) return;

    audioContext ||= new AudioContextClass();

    if (audioContext.state === "suspended") {
      audioContext.resume();
    }

    const notes = [523.25, 659.25, 783.99, 1046.5];

    notes.forEach((frequency, index) => {
      const oscillator = audioContext.createOscillator();
      const gain = audioContext.createGain();

      const start = audioContext.currentTime + index * 0.17;
      const duration = index === 3 ? 0.65 : 0.28;

      oscillator.type = "triangle";
      oscillator.frequency.setValueAtTime(frequency, start);

      gain.gain.setValueAtTime(0.0001, start);
      gain.gain.exponentialRampToValueAtTime(0.075, start + 0.04);
      gain.gain.exponentialRampToValueAtTime(
        0.0001,
        start + duration
      );

      oscillator.connect(gain);
      gain.connect(audioContext.destination);

      oscillator.start(start);
      oscillator.stop(start + duration + 0.02);
    });

  } catch (error) {
    console.warn("勝利音效播放失敗：", error);
  }
}
function finishMatch(winnerOverride = null) {
  if (state.scene === "end") return;

  state.scene = "end";
  stopBackgroundMusic();

  state.isRolling = false;
  state.isMoving = false;
  state.answerOpen = false;
  state.challengeOpen = false;

  window.clearTimeout(state.cpuTimer);

  ui.hud.classList.add("hidden");
  ui.inventoryPanel.classList.add("hidden");
  ui.ruleCard.classList.add("hidden");
  ui.diceButton.classList.add("hidden");
  ui.questionPanel.classList.add("hidden");

  const [first, second] = state.players;

  const firstWorth = calculateNetWorth(first);
  const secondWorth = calculateNetWorth(second);

  const winner = winnerOverride ||
    (firstWorth === secondWorth
      ? null
      : firstWorth > secondWorth
        ? first
        : second);
   if (winner) playVictoryCheer();
  // 冠軍標題。
  ui.resultIcon.textContent = winner ? "🏆" : "🤝";

  ui.endTitle.textContent = winner
    ? `${winner.name} 獲得星光冠軍！`
    : "平手！星光共享！";

  ui.endSubtitle.textContent = winner
    ? "恭喜成為星光小鎮的地產大亨！"
    : "兩位玩家都很棒，這次一起分享榮耀！";

  // 獎章只頒發給勝利者。
  ui.awardCard.classList.toggle("hidden", !winner);

  ui.endAwardWinner.textContent =
    winner ? `${winner.name} 冠軍` : "";

  // 產生雙方的成績卡。
  ui.endSummary.innerHTML = state.players.map((player, index) => {
    const worth = index === 0 ? firstWorth : secondWorth;

    const ownedCount = [...state.properties.values()].filter(
      property => property.ownerId === player.id
    ).length;

    const isWinner = winner?.id === player.id;

    return `
      <article class="
        end-stat-card
        ${index === 0 ? "is-player-one" : "is-player-two"}
        ${isWinner ? "is-champion" : ""}
      ">

        <div class="end-stat-name">
          <span>${isWinner ? "🏆 " : ""}${player.name}</span>
          <span class="end-stat-tag">
            ${isWinner ? "星光冠軍" : "參賽者"}
          </span>
        </div>

        <div class="end-stat-stars">
          <strong>${player.stars}</strong>
          <span>⭐ 星星</span>
        </div>

        <div class="end-stat-detail">
          <span>🏠 房產</span>
          <strong>${ownedCount} 間</strong>
        </div>

        <div class="end-stat-detail">
          <span>💰 總資產</span>
          <strong>${worth}</strong>
        </div>

        <div class="end-stat-detail">
          <span>✅ 答對題數</span>
          <strong>${player.correctCount}</strong>
        </div>

      </article>
    `;
  }).join("");

  // 啟動實際 3D 冠軍跳躍。
  victoryDance = winner?.root
    ? {
        player: winner,
        startedAt: performance.now(),
        baseY: winner.root.position.y,
        baseYaw: winner.modelPivot.rotation.y
      }
    : null;

  // 啟動頒獎流程。
  ui.game.classList.add("is-sunset");

  ui.endScreen.classList.remove("hidden");
  ui.endScreen.classList.remove("is-celebrating");

  void ui.endScreen.offsetWidth;

  ui.endScreen.classList.add("is-celebrating");

  createVictoryConfetti();

  // 保留原本的 3D 煙火。
  sunsetStartedAt = performance.now();
  launchFireworks();
}


function showOpeningStory() {
  const houses = (lit = false) =>
    Array.from({ length: 5 }, (_, i) => `
      <div class="intro-house ${lit ? "lit" : ""}" style="--delay:${i * 0.13}s">
        <div class="intro-roof"></div>
        <div class="intro-house-body">
          <i class="intro-window"></i>
          <i class="intro-window"></i>
          <i class="intro-door"></i>
        </div>
      </div>
    `).join("");

  const boardTiles = Array.from({ length: 49 }, (_, i) => {
    const row = Math.floor(i / 7);
    const col = i % 7;
    const isEdge = row === 0 || row === 6 || col === 0 || col === 6;
    return `<i class="${isEdge ? "route-tile" : "center-tile"}"></i>`;
  }).join("");

  const scenes = [
    {
      chapter: "序章 01 / 星光消失",
      title: "沉睡的星光小鎮",
      text: "很久以前，星光小鎮的每一間房子都閃耀著星星的光芒。直到一場神秘的星光風暴席捲小鎮，星星散落各地，所有房屋失去光芒，熱鬧的街道也逐漸沉睡。",
      theme: "lost",
      art: `
        <div class="intro-sky-stars">
          <span>✦</span><span>✧</span><span>✦</span>
          <span>✧</span><span>✦</span>
        </div>
        <div class="intro-town">${houses(false)}</div>
        <div class="intro-storm">✧　☁　✦</div>
      `
    },
    {
      chapter: "序章 02 / 守護者的邀請",
      title: "七乘七的星光任務",
      text: "小鎮守護者留下了一張 7×7 星光地圖，以及五道 ADDIE 考驗。只有懂得分析、設計、發展、實施與評鑑的人，才能找回星星的力量。",
      theme: "map",
      art: `
        <div class="intro-map">
          <div class="intro-map-star">✦</div>
          <div class="intro-map-title">星光修復任務</div>
          <div class="intro-map-board">7 × 7</div>
          <div class="intro-addie">
            <span>A · 分析</span>
            <span>D · 設計</span>
            <span>D · 發展</span>
            <span>I · 實施</span>
            <span>E · 評鑑</span>
          </div>
        </div>
      `
    },
    {
      chapter: "序章 03 / 點亮房屋",
      title: "星光旅人的冒險",
      text: "你受邀成為星光旅人，透過擲骰在棋盤上前進，回答 ADDIE 問題、收集星星、購買特色房產。每當你買下一間房，城鎮中對應的建築就會重新亮起，為小鎮找回一份光芒。",
      theme: "journey",
      art: `
        <div class="intro-journey">
          <div class="intro-board">${boardTiles}</div>
          <div class="intro-moving-star">⭐</div>
          <div class="intro-journey-labels">
            <span>🎲 擲骰</span>
            <span>✦ 答題</span>
            <span>🏠 買房</span>
          </div>
        </div>
      `
    },
    {
      chapter: "序章 04 / 地產王誕生",
      title: "讓整座小鎮重獲光明",
      text: "善用道具、升級房產與租金策略，讓更多房屋恢復光彩。當對手率先耗盡星星、宣告破產，你便能贏得這場星光爭奪戰，成為傳說中的星光小鎮地產王！",
      theme: "bright",
      art: `
        <div class="intro-sky-stars">
          <span>✦</span><span>✧</span><span>✦</span>
          <span>✧</span><span>✦</span>
        </div>
        <div class="intro-town">${houses(true)}</div>
        <div class="intro-fireworks">✧　✦　✧　✦</div>
        <div class="intro-winner">🏆 星光地產王 🏆</div>
      `
    }
  ];

  if (!document.getElementById("opening-story-style")) {
    const style = document.createElement("style");
    style.id = "opening-story-style";
    style.textContent = `
      #opening-story-screen {
        position: absolute;
        inset: 0;
        z-index: 1000;
        display: grid;
        place-items: center;
        padding: 18px;
        background: rgba(18, 28, 49, .88);
        backdrop-filter: blur(9px);
      }

      .opening-story-card {
        width: min(900px, 96vw);
        padding: clamp(18px, 3vw, 32px);
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 25px;
        align-items: center;
        color: #526472;
        background: linear-gradient(145deg, #fffaf4, #f0eaf2);
        border: 1px solid rgba(255,255,255,.8);
        border-radius: 28px;
        box-shadow: 0 24px 70px rgba(0,0,0,.3);
      }

      .opening-story-art {
        min-height: 285px;
        position: relative;
        overflow: hidden;
        display: grid;
        place-items: center;
        border-radius: 22px;
        background: linear-gradient(160deg, #24344f, #52647b);
      }

      .opening-story-text { padding: 8px; }
      .opening-story-chapter {
        color: #b28c9f;
        font-weight: 800;
        letter-spacing: 2px;
        font-size: .84rem;
      }
      .opening-story-title {
        font-size: clamp(1.5rem, 3vw, 2.1rem);
        margin: 12px 0;
        color: #536879;
      }
      .opening-story-copy {
        line-height: 2;
        font-size: 1rem;
        color: #687782;
      }
      .opening-story-bottom {
        grid-column: 1 / -1;
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 12px;
      }
      .opening-story-dots { display:flex; gap:8px; }
      .opening-story-dots i {
        width: 9px; height: 9px;
        border-radius: 50%;
        background: #d8d1d2;
      }
      .opening-story-dots i.active { background: #d99bb5; }
      .opening-story-actions { display:flex; gap:10px; }
      .opening-story-actions button {
        border: 0;
        border-radius: 18px;
        padding: 12px 20px;
        font: inherit;
        font-weight: 800;
        cursor: pointer;
      }
      .opening-story-skip {
        color: #71808b;
        background: #eee9e5;
      }
      .opening-story-next {
        color: #fff;
        background: linear-gradient(110deg, #91bfd6, #dba8c0);
        box-shadow: 0 7px 18px rgba(145,191,214,.28);
      }

      .intro-town {
        display:flex;
        align-items:flex-end;
        gap:9px;
        position:absolute;
        bottom:40px;
      }
      .intro-house { width:48px; position:relative; animation: introHouseUp .8s both; animation-delay:var(--delay); }
      .intro-roof {
        height:29px;
        background:#d9a4bd;
        clip-path:polygon(50% 0, 100% 100%, 0 100%);
      }
      .intro-house-body {
        height:58px;
        position:relative;
        background:#f1e5da;
        border-radius:4px 4px 2px 2px;
      }
      .intro-window {
        position:absolute;
        top:14px;
        width:9px;height:13px;
        background:#53647b;
        border-radius:2px;
      }
      .intro-window:first-child { left:8px; }
      .intro-window:nth-child(2) { right:8px; }
      .intro-door {
        position:absolute;
        bottom:0;left:19px;
        width:11px;height:23px;
        background:#b99a89;
      }
      .lost .intro-window { animation: windowDark 1.2s both; }
      .bright .intro-window {
        background:#ffe59a;
        box-shadow:0 0 16px 5px rgba(255,219,125,.85);
        animation: windowLight .8s both;
        animation-delay:var(--delay);
      }
      .intro-sky-stars span {
        position:absolute;
        color:#fff1b9;
        font-size:24px;
        animation: starFloat 2.5s infinite alternate;
      }
      .intro-sky-stars span:nth-child(1){top:16%;left:17%}
      .intro-sky-stars span:nth-child(2){top:28%;left:73%}
      .intro-sky-stars span:nth-child(3){top:54%;left:84%}
      .intro-sky-stars span:nth-child(4){top:12%;left:49%}
      .intro-sky-stars span:nth-child(5){top:45%;left:29%}

      .intro-storm {
        position:absolute;
        top:35%;left:34%;
        color:#b7c8d9;
        font-size:30px;
        animation: stormMove 3s infinite alternate;
      }
      .intro-map {
        width:76%;
        padding:23px;
        border-radius:18px;
        text-align:center;
        background:#fff3d9;
        box-shadow:0 0 34px rgba(255,219,145,.45);
        animation: mapFloat 2.5s infinite alternate;
      }
      .intro-map-star { font-size:42px;color:#e4b95e; }
      .intro-map-title { font-weight:900;font-size:1.15rem;color:#8c7180; }
      .intro-map-board { font-size:2rem;font-weight:900;color:#86a9bc;margin:8px; }
      .intro-addie { display:flex;flex-wrap:wrap;justify-content:center;gap:5px; }
      .intro-addie span {
        padding:5px 8px;border-radius:9px;
        background:#e7dce8;color:#6b7182;font-size:.72rem;font-weight:800;
      }

      .intro-journey { position:relative; }
      .intro-board {
        width:210px;height:210px;
        display:grid;grid-template-columns:repeat(7,1fr);
        gap:3px;padding:7px;
        background:#e9e0d8;border-radius:12px;
        transform:perspective(420px) rotateX(13deg);
        box-shadow:0 15px 30px rgba(0,0,0,.24);
      }
      .intro-board i { border-radius:3px;background:#f7e7d9; }
      .intro-board .route-tile { background:#a8cddd; }
      .intro-board .route-tile:nth-child(3n) { background:#edc5d5; }
      .intro-board .route-tile:nth-child(5n) { background:#ead69c; }
      .intro-board .center-tile { background:#e5ddd4; }
      .intro-moving-star {
        position:absolute;top:13px;left:4px;
        font-size:28px;
        animation: tokenTravel 4s infinite linear;
      }
      .intro-journey-labels {
        display:flex;justify-content:center;gap:6px;margin-top:14px;
      }
      .intro-journey-labels span {
        background:#fffaf0;padding:6px 9px;border-radius:10px;
        color:#6d7f8a;font-size:.75rem;font-weight:800;
      }
      .bright .intro-house { animation: introHouseUp .8s both; }
      .bright .intro-winner {
        position:absolute;bottom:10px;
        background:#fff3d5;color:#957543;
        padding:8px 17px;border-radius:22px;
        font-weight:900;
        box-shadow:0 0 23px rgba(255,222,135,.8);
      }
      .intro-fireworks {
        position:absolute;top:20px;
        color:#ffe29a;font-size:26px;letter-spacing:12px;
        animation: fireworkPulse .8s infinite alternate;
      }
      @keyframes introHouseUp { from{transform:translateY(30px);opacity:0} to{transform:translateY(0);opacity:1} }
      @keyframes windowDark { from{background:#ffe59a;box-shadow:0 0 14px #ffe59a} to{background:#53647b;box-shadow:none} }
      @keyframes windowLight { from{filter:brightness(.3)} to{filter:brightness(1.5)} }
      @keyframes starFloat { from{transform:translateY(0) rotate(0)} to{transform:translateY(-12px) rotate(25deg)} }
      @keyframes stormMove { from{transform:translateX(-25px)} to{transform:translateX(25px)} }
      @keyframes mapFloat { from{transform:translateY(8px) rotate(-2deg)} to{transform:translateY(-8px) rotate(2deg)} }
      @keyframes tokenTravel {
        0%{top:13px;left:4px}
        25%{top:13px;left:170px}
        50%{top:170px;left:170px}
        75%{top:170px;left:4px}
        100%{top:13px;left:4px}
      }
      @keyframes fireworkPulse { from{transform:scale(.8);opacity:.5} to{transform:scale(1.15);opacity:1} }

      @media(max-width:680px) {
        .opening-story-card { grid-template-columns:1fr; gap:14px; }
        .opening-story-art { min-height:210px; }
        .opening-story-bottom { flex-wrap:wrap; }
        .opening-story-actions { width:100%; }
        .opening-story-actions button { flex:1; }
      }
    `;
    document.head.appendChild(style);
  }

  const overlay = document.createElement("section");
  overlay.id = "opening-story-screen";
  overlay.innerHTML = `
    <div class="opening-story-card">
      <div class="opening-story-art"></div>
      <div class="opening-story-text">
        <div class="opening-story-chapter"></div>
        <h2 class="opening-story-title"></h2>
        <p class="opening-story-copy"></p>
      </div>
      <div class="opening-story-bottom">
        <div class="opening-story-dots"></div>
        <div class="opening-story-actions">
          <button class="opening-story-skip">略過序章</button>
          <button class="opening-story-next">下一幕 →</button>
        </div>
      </div>
    </div>
  `;

  ui.startScreen.classList.add("hidden");
  ui.game.appendChild(overlay);

  let sceneIndex = 0;

  const art = overlay.querySelector(".opening-story-art");
  const chapter = overlay.querySelector(".opening-story-chapter");
  const title = overlay.querySelector(".opening-story-title");
  const copy = overlay.querySelector(".opening-story-copy");
  const dots = overlay.querySelector(".opening-story-dots");
  const nextButton = overlay.querySelector(".opening-story-next");

  function renderScene() {
    const scene = scenes[sceneIndex];

    chapter.textContent = scene.chapter;
    title.textContent = scene.title;
    copy.textContent = scene.text;

    art.className = `opening-story-art ${scene.theme}`;
    art.innerHTML = scene.art;

    dots.innerHTML = scenes.map((_, i) =>
      `<i class="${i === sceneIndex ? "active" : ""}"></i>`
    ).join("");

    nextButton.textContent =
      sceneIndex === scenes.length - 1
        ? "前往角色選擇 →"
        : "下一幕 →";
  }

  function finishStory() {
    overlay.remove();
    ui.startScreen.classList.remove("hidden");

    const storyCopy = ui.startScreen.querySelector(".story-copy");
    if (storyCopy) {
      storyCopy.textContent =
        "星光小鎮的燈火正等待你找回！踏上 7×7 棋盤，完成 ADDIE 挑戰、收集星星、購買與升級特色房產，讓一間間房屋重新亮起！";
    }
  }

  nextButton.addEventListener("click", () => {
    if (sceneIndex < scenes.length - 1) {
      sceneIndex += 1;
      renderScene();
    } else {
      finishStory();
    }
  });

  overlay.querySelector(".opening-story-skip")
    .addEventListener("click", finishStory);

  renderScene();
}

// 可選兩人同機，或單人與電腦對戰；兩種模式都不需要連網。
async function startGame() {
    if (startingGame) return;

  startBackgroundMusic();

  const character1 = ui.player1CharacterSelect.value;
  const character2 = ui.player2CharacterSelect.value;
  const mode = ui.modeSelect.value;
  startingGame = true;
  window.clearTimeout(state.answerTimer);
  window.clearTimeout(state.cpuTimer);
  state.answerTimer = 0;
  window.clearTimeout(state.scoreFloatTimer);
  ui.scoreFloat.classList.remove("is-visible");
  const previousScene = state.scene;
  state.generation += 1;
  const generation = state.generation;
  state.scene = "loading";
  console.log("本局模式：", { mode, character1, character2 });
  clearPlayers();
  ui.startButton.disabled = true;
  ui.playAgainButton.disabled = true;
  ui.restartButton.disabled = true;
  ui.diceButton.disabled = true;
  ui.modeSelect.disabled = true;
  ui.player1CharacterSelect.disabled = true;
  ui.player2CharacterSelect.disabled = true;
  ui.startNote.textContent = "正在載入兩位角色的 GLB 模型……";
  diceGroup.visible = false;
  diceGroup.position.y = 0.46;
  diceGroup.quaternion.identity();

  try {
    await Promise.all([ensurePlayerModelPrototype(character1), ensurePlayerModelPrototype(character2)]);
  } catch (error) {
    console.error("載入玩家角色模型失敗：", error);
    if (generation !== state.generation) return;
    clearPlayers();
    state.scene = previousScene;
    state.isRolling = false;
    state.isMoving = false;
    startingGame = false;
    ui.startButton.disabled = false;
    ui.playAgainButton.disabled = false;
    ui.restartButton.disabled = false;
    ui.modeSelect.disabled = false;
    ui.player1CharacterSelect.disabled = false;
    ui.player2CharacterSelect.disabled = mode === "cpu";
    ui.diceButton.disabled = state.answerOpen;
    const message = `角色模型載入失敗，請確認本機 GLB 檔案與網頁伺服器：${error.message}`;
    if (previousScene === "end") ui.endSummary.textContent += ` ${message}`;
    else {
      state.scene = "start";
      ui.startScreen.classList.remove("hidden");
      ui.hud.classList.add("hidden");
      ui.inventoryPanel.classList.add("hidden");
      ui.diceButton.classList.add("hidden");
      ui.startNote.textContent = message;
    }
    return;
  }

  if (generation !== state.generation) return;
  state.mode = mode;
  state.players = [
    { id: "player1", name: "玩家 1", shortName: "P1", slot: 0, character: character1, lane: -1, isAI: false, positionIndex: 0, stars: INITIAL_STARS, correctCount: 0, lapsCompleted: 0, inventory: [], hintCount: 1, skipNextTurn: false, nextDirection: 1, currentDirection: 1, root: null, modelPivot: getPlayerModelPrototype(character1).clone(true) },
    { id: "player2", name: mode === "cpu" ? "電腦玩家" : "玩家 2", shortName: "P2", slot: 1, character: character2, lane: 1, isAI: mode === "cpu", positionIndex: 0, stars: INITIAL_STARS, correctCount: 0, lapsCompleted: 0, inventory: [], hintCount: 1, skipNextTurn: false, nextDirection: 1, currentDirection: 1, root: null, modelPivot: getPlayerModelPrototype(character2).clone(true) },
  ];
  state.properties = new Map(PROPERTY_TILE_INDICES.map((index) => [index, { ownerId: null, level: 0 }]));
  state.currentPlayerIndex = 0;
  state.completedTurns = 0;
  state.turnCount = 1;
  state.answeredQuestionIds = new Set();
  state.lastQuestionId = null;
  state.pendingChallenge = null;
  state.pendingPropertyAction = null;
  state.players.forEach(createPlayer);
  setActivePlayer(getCurrentPlayer());
  updateAllPropertyVisuals();
  state.isRolling = false;
  state.isMoving = false;
  state.answerOpen = false;
  state.challengeOpen = false;
  state.currentQuestion = null;
  state.scene = "playing";
  resetSunsetAndFireworks();
  updateHud();
  ui.startScreen.classList.add("hidden");
  ui.endScreen.classList.remove("is-celebrating");
  victoryDance = null;
  ui.endScreen.classList.add("hidden");
  ui.eventNotice.classList.remove("is-visible");
  window.clearTimeout(state.eventNoticeTimer);
  ui.questionPanel.classList.add("hidden");
  ui.hud.classList.remove("hidden");
  ui.inventoryToggle.classList.remove("hidden");
  ui.inventoryPanel.classList.add("hidden");
  ui.inventoryToggle.setAttribute("aria-expanded", "false");
  ui.inventoryToggle.setAttribute("aria-label", "開啟道具欄");
  ui.inventoryToggle.title = "開啟道具欄";
  ui.inventoryToggle.textContent = "🎒";
  ui.ruleCard.classList.remove("hidden");
  ui.awardCard.classList.add("hidden");
  ui.diceButton.classList.remove("hidden");
  ui.diceButton.disabled = false;
  ui.startButton.disabled = false;
  ui.playAgainButton.disabled = false;
  ui.restartButton.disabled = false;
  ui.modeSelect.disabled = false;
  ui.player1CharacterSelect.disabled = false;
  ui.player2CharacterSelect.disabled = mode === "cpu";
  startingGame = false;
  console.info("遊戲已開始：骰子按鈕可點擊，Space 也可擲骰。", { scene: state.scene, playerCount: state.players.length });
  showToast(mode === "cpu" ? "冒險開始！你將與電腦爭奪星光房產。" : "冒險開始！玩家 1 先擲骰，輪流進行。", 2400);
}

// 建立棋盤後載入 CSV，只有題庫成功驗證才允許開始，錯誤文字會留在開場畫面。
async function initialize() {
  buildBoard();
  animate();
  window.addEventListener("resize", resizeRenderer);
  resizeRenderer();

  try {
    await loadQuestions();
    ui.startButton.disabled = false;
    ui.startNote.textContent = `題庫已就緒：${state.questions.length} 題。支援雙人同機與單人對戰電腦，完全離線可玩。`;
    showOpeningStory();
  } catch (error) {
    console.error("初始化題庫失敗：", error);
    ui.startButton.disabled = true;
    ui.startNote.textContent = `無法開始：${error.message} 請使用 Live Server 或其他本機網頁伺服器開啟。`;
  }
}

// 將遊戲模式、雙角色選擇、鍵盤、提示、道具、擲骰和重新開始接到操作介面。
ui.startButton.addEventListener("click", () => {
  if (!ui.startButton.disabled) startGame();
});
ui.modeSelect.addEventListener("change", () => {
  const againstComputer = ui.modeSelect.value === "cpu";
  if (againstComputer && ui.player1CharacterSelect.value === ui.player2CharacterSelect.value) {
    ui.player2CharacterSelect.value = ui.player1CharacterSelect.value === "cinnamoroll" ? "pompom" : "cinnamoroll";
  }
  ui.player2CharacterSelect.disabled = againstComputer;
  ui.player2CharacterSelect.closest(".character-pick")?.classList.toggle("is-computer", againstComputer);
});
ui.player1CharacterSelect.addEventListener("change", () => {
  if (ui.modeSelect.value === "cpu" && ui.player1CharacterSelect.value === ui.player2CharacterSelect.value) {
    ui.player2CharacterSelect.value = ui.player1CharacterSelect.value === "cinnamoroll" ? "pompom" : "cinnamoroll";
  }
});
ui.diceButton.addEventListener("click", (event) => {
  event.preventDefault();
  if (ui.diceButton.disabled) return;
  rollDice();
});
ui.inventoryToggle.addEventListener("click", () => {
  const willOpen = ui.inventoryPanel.classList.contains("hidden");
  ui.inventoryPanel.classList.toggle("hidden", !willOpen);
  ui.inventoryToggle.setAttribute("aria-expanded", String(willOpen));
  ui.inventoryToggle.setAttribute("aria-label", willOpen ? "收起道具欄" : "開啟道具欄");
  ui.inventoryToggle.title = willOpen ? "收起道具欄" : "開啟道具欄";
  ui.inventoryToggle.textContent = willOpen ? "×" : "🎒";
});
ui.hintButton.addEventListener("click", showHint);
ui.cameraButton.addEventListener("click", resetCamera);
ui.restartButton.addEventListener("click", startGame);
ui.playAgainButton.addEventListener("click", startGame);
window.addEventListener("keydown", (event) => {
  if (event.code !== "Space" || event.repeat || state.scene !== "playing") return;
  const tagName = document.activeElement?.tagName;
  if (document.activeElement === ui.diceButton) {
    event.preventDefault();
    rollDice();
    return;
  }
  if (tagName === "INPUT" || tagName === "TEXTAREA" || tagName === "SELECT") return;
  event.preventDefault();
  rollDice();
});

// 啟動遊戲；初始化失敗時保留可辨識的錯誤訊息，不用空白畫面掩蓋問題。
initialize().catch((error) => {
  console.error("遊戲初始化失敗：", error);
  ui.startButton.disabled = true;
  ui.startNote.textContent = `遊戲初始化失敗：${error.message}`;
});
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 14 / 15 項（打包時間：2026/12/26 02:59:16）

- [x] 有詢問 AI 的筆記紀錄（2 段）
- [x] 驗收條件全部通過（1 / 1）
- [ ] 筆記有網頁截圖（0 張）
- [x] 反思三題都寫了（3 / 3）
- [x] GitHub 網址　*自行勾選*
- [x] 完整的程式碼壓縮檔　*自行勾選*
- [x] HackMD 網址（遊戲功能介紹、操作過程、問 AI 過程）　*自行勾選*
- [x] md 壓縮檔　*自行勾選*
- [x] 專案報告書.md 每一節都寫完（含劇本和至少 3 個場景）　*自行勾選*
- [x] 題庫至少 10 題　*自行勾選*
- [x] 答對、答錯有不同畫面和音效　*自行勾選*
- [x] 有成功和失敗兩種結局　*自行勾選*
- [x] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [x] 素材來源都寫進報告書　*自行勾選*
- [x] 至少 2 位試玩者的回饋寫進報告書　*自行勾選*
