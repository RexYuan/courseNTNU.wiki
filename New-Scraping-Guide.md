# New Scraping Guide
根據在教務資訊系統中開課查詢的資料，一個系所在某學期開設的資料可藉由對某 URL 做出 GET Request 便能取得以 JSON 形式回傳的資料。一個範例是在 104 學年第 1 學期的資工系，我們可以從以下 URL 得到該學期所通識課程的部分相關資料：

```URL
http://courseap.itc.ntnu.edu.tw/acadmOpenCourse/CofopdlCtrl?_dc=1439021294652&acadmYear=104&acadmTerm=1&chn=&engTeach=N&moocs=N&remoteCourse=N&deptCode=SU47&classCode=&generalCore=&teacher=&language=chinese&action=showGrid&start=0&limit=99999&page=1
```

一小段回傳資料的範例如下：

```JSON
{"acadm_term":"1","acadm_year":"104","authorize_p":"20","authorize_r":"0.40","authorize_using":"-51","cancel":"","chn_name":"線性代數","class_name":"","classes":"","comment":"","counter":"0","counter_exceptAuth":"51","course_avg":"","course_code":"CSU0016","course_group":"","course_kind":"半","credit":"3.0","deleteQ":"","dept_chiabbr":"資工系","dept_code":"SU47","dept_group":"","dept_group_name":"","eng_name":"Linear Algebra","eng_teach":"","exp_hours":"","fillcounter":"","for_query":"","form_s":"2","form_s_name":"二","full_flag":"","gender_restrict":"","hours":"","iCounter":"","limit":"3","limit_count_h":"50","moocs_teach":"","not_choose":"","option_code":"必","percentage":"","restrict":"","rt":"N","school_avg":"","selfTeach":"","selfTeachName":"","send_time":"","serial_no":"3033","status":"","tcode":"","teacher":"陳柏琳","time_inf":"一 2 公館 Ｓ501,五 3-4 公館 Ｓ501,","tname":"","week_section1":"","week_section2":"","week_section3":"","week_section4":""}
```

## URL
注意到整理過後的範例 URL：

```URL
http://courseap.itc.ntnu.edu.tw/acadmOpenCourse/CofopdlCtrl?
  _dc=1439021294652&
  acadmYear=104&
  acadmTerm=1&
  chn=&
  engTeach=N&
  moocs=N&
  remoteCourse=N&
  deptCode=SU47&
  classCode=&
  generalCore=&
  teacher=&
  language=chinese&
  action=showGrid&
  start=0&
  limit=99999&
  page=1
```

解讀：

1. `_dc`：未知，通常為一 13 碼的數字，**可留空**
2. `acadmYear`：學年，以 2015 年秋季（上學期）來說，就是 `1`
3. `acadmTerm`：學期，秋季課程（上學期）為 `1`，春季課程（下學期）為 `2`
4. `chn`：未知，**可留空**
5. `engTeach`：未知，猜測為是否為全英語授課，**可留空**
6. `moocs`：未知，猜測是給未來師大的 MOOC 課程用，**可留空**
7. `remoteCourse`：未知，猜測是給未來師大的遠距課程用，**可留空**
8. `deptCode`：系所代碼，表示系所
9. `classCode`：未知，**可留空**
10. `generalCore`：未知，猜測與核心／非核心通識有關，**可留空**
11. `teacher`：未知，猜測與教師有關，**可留空**
12. `language`：語言，中文為 `chinese`
13. `action`：未知，為正常運作應輸入 ｀showGrid`
14. `start`：課程起始值，為正常運作應輸入 `0`
15. `limit`：要求課程數量，為正常運作應輸入 `99999`
16. `page`：頁數，為正常運作應輸入 `1`

目前部份的 GET Request 變數意義還未知，但注意到只需要操控 `acadmYear`、`acadmTerm` 和 `deptCode` 就能夠切換學年、學期和系所，因此得到大部份的資料。

### `deptCode`
可以從這個 URL 得到在本學期所有可能的系所代碼，同時注意到他的 GET Request 變數都包含在剛剛提到的列表內：

```URL
http://courseap.itc.ntnu.edu.tw/acadmOpenCourse/CofnameCtrl?type=chn&year=104&term=1&_dc=1439022729278&page=1&start=0&limit=25
```

以下是依照這學期的資料，所有可能的系所代碼（`deptCode`）整理過後的[列表](./deptCode_list.md)：

1. GU - 通識
2. CU - 共同科
3. MT - 軍訓室
4. EU - 師資職前教育專業課程
5. PE 普通體育
6. VS 服務學習
7. 9UAA 校際學士班（臺大）
8. 9MAA 校際碩士班（臺大）
9. 9DAA 校際博士班(臺大)
10. 9UAB 校際學士班（臺科大）
11. 9MAB 校際碩士班(臺科大)
12. 9DAB 校際博士班(臺科大)
13. E 教育學院
14. EU00 教育系
15. EM00 教育碩
16. ED00 教育博
17. SA00 教育輔
18. EU01 心輔系
19. EM01 心輔碩
20. ED01 心輔博
21. SA01 心輔輔
22. EU02 社教系
23. EM02 社教碩
24. ED02 社教博
25. SA02 社教輔
26. EM03 課教碩
27. ED03 課教博
28. EU05 衛教系
29. EM05 衛教碩
30. ED05 衛教博
31. SA05 衛教輔
32. EU06 人發系
33. EM06 人發碩
34. ED06 人發博
35. SA06 人發輔
36. EU07 公領系
37. EM07 公領碩
38. ED07 公領博
39. SA07 公領輔
40. EM08 資訊碩
41. ED08 資訊博
42. SA08 資訊輔
43. EU09 特教系
44. EM09 特教碩
45. ED09 特教博
46. SA09 特教輔
47. EM15 圖資碩
48. ED15 圖資博
49. EM16 教政碩
50. EM17 復諮碩
51. L 文學院
52. LU20 國文系
53. LM20 國文碩
54. LD20 國文博
55. SA20 國文輔
56. LU21 英語系
57. LM21 英語碩
58. LD21 英語博
59. SA21 英語輔
60. LU22 歷史系
61. LM22 歷史碩
62. LD22 歷史博
63. SA22 歷史輔
64. LU23 地理系
65. LM23 地理碩
66. LD23 地理博
67. SA23 地理輔
68. LM25 翻譯碩
69. LD25 翻譯博
70. LU26 臺文系
71. LM26 臺文碩
72. LD26 臺文博
73. LM27 臺史碩
74. S 理學院
75. SU40 數學系
76. SM40 數學碩
77. SD40 數學博
78. SA40 數學輔
79. SU41 物理系
80. SM41 物理碩
81. SD41 物理博
82. SA41 物理輔
83. SU42 化學系
84. SM42 化學碩
85. SD42 化學博
86. SA42 化學輔
87. SU43 生科系
88. SM43 生科碩
89. SD43 生科博
90. SA43 生科輔
91. SU44 地科系
92. SM44 地科碩
93. SD44 地科博
94. SA44 地科輔
95. SM45 科教碩
96. SD45 科教博
97. SM46 環教碩
98. SD46 環教博
99. SU47 資工系
100. SM47 資工碩
101. SD47 資工博
102. SM48 光電碩
103. SD48 光電博
104. SM49 海環碩
105. SD50 生物多樣學位學程
106. T 藝術學院
107. TU60 美術系
108. TM60 美術碩
109. TD60 美術博
110. TM67 藝史碩
111. TU68 設計系
112. TM68 設計碩
113. TD68 設計博
114. H 科技學院
115. HU70 工教系
116. HM70 工教碩
117. HD70 工教博
118. HU71 科技系
119. HM71 科技碩
120. HD71 科技博
121. SA71 科技輔
122. HU72 圖傳系
123. HM72 圖傳碩
124. HU73 機電系
125. HM73 機電碩
126. HD73 機電博
127. HU75 電機系
128. HM75 電機碩
129. A 運休學院
130. AU30 體育系
131. AM30 體育碩
132. AD30 體育博
133. AM31 休旅碩
134. AD31 休旅博
135. AU32 競技系
136. AM32 競技碩
137. I 國社學院
138. IM82 歐文碩
139. IU83 東亞系
140. IM83 東亞碩
141. IU84 華語系
142. IM84 華語碩
143. ID84 華語博
144. IU85 應華系
145. IM85 應華碩
146. IM86 人資碩
147. IM87 政治碩
148. ID87 政治博
149. IM88 大傳碩
150. IM89 社工碩
151. M 音樂學院
152. MU90 音樂系
153. MM90 音樂碩
154. MD90 音樂博
155. MM91 民音碩
156. MU92 表演學位學程
157. MM92 表演碩
158. MM93 流音碩
159. O 管理學院
160. OM55 管理碩
161. OM56 全營碩
162. OU57 企管系
163. ZU80 創新管理學程
164. ZU81 生資技術學程
165. ZU82 光電學程
166. ZU83 基礎管理學程
167. ZU84 財金學程
168. ZU85 數位內容學程
169. ZU86 華語教學學程
170. ZU87 文化創意學程
171. ZU88 影音藝術學程
172. ZU89 環境監測學程
173. ZU90 生態藝術學程
174. ZU91 音樂典藏學程
175. ZU92 榮譽英語學程
176. ZU94 文學創作學程
177. ZU95 亞太研究學程
178. ZU96 德語學程
179. ZU97 日語學程
180. ZU98 高齡健康促進學程
181. ZU99 光電藝術學程
182. ZU9A 區域學程
183. ZU9B 空間學程
184. ZU9C 學校心理學學程
185. ZU9D 應史學程
186. ZU9E 社會政治大傳學程
187. ZU9F 技職教育學程
188. ZU9G 復諮學程
189. ZU93 歐洲文化學程
190. ZU9H 高科技金融學程
191. ZU9I 文創藝術學程
192. ZU9J 設計實務學程
193. ZU9K 數位評量調查學程
194. ZU9L 生態藝術科普學程
195. ZU9M 服務管理學程
196. ZU9N 生技保健學程
197. ZU9O 室內設計學程
198. ZU9P 韓語學程
199. ZU9Q 社團領導學程
200. 9M66 校內日跨職

// 考慮department table是否涵括所有deptCode?
// 分析回傳資料值資料
// 考慮course table是否涵括所有資料以及和deparment table的關係