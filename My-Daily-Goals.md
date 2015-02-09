# 2015-02-09 (一)
### Goal
- [CrystalExpress] 用 pod 把第三方 lib 獨立出來
 - 熟悉 pod 用法
 - 整理一個新的 project
 - 使用 xcode 6
- [DCD] 有進展

# 2015-02-03 (二)
### Goal
- [Recommender] 透過 spark 來看衰退率
 - 再增加一台 worker 機器
 - 增加 memory
 - 熟悉 scala 語法
- [iCook] 串 backend, 準備明天與 iCook 的串接工作
- [DCD] 有進展

# 2015-02-02 (一)
### Goal
- [CrystalExpress] iOS 與 Android每天的新增用戶數很接近，為何DAU差異這麼大？(ru ru j9 j9 )
 - 只有 raw log, 要想辦法 parsing
- [iCook] 完成 demo app 整理, lib version
- [Recommender] 透過 spark 去 s3 拉 log parsing
- [DCD] 登入判斷

### Result
- [CrystalExpress] 先用 php parsing 過, 有初步的結果
- [iCook] wait for backend
- [Recommender]
 - 在 local 端跑起 spark, 可以拉 s3 資料並做 json parsing
 - 架了一組 spark cluster, 可以在遠端執行 spark 程式
- [DCD] pending

# 2015-01-30 (五)
### Goal
- [iCook] 完成 demo app 整理, lib version
 - 再 review 一次
- [Recommender] 完成 spark training
 - 看 Scala
 - run example, 讀 code
- [DCD] 完成登入判斷與實做

### Result
- [iCook] not yet
- [Recommender] 已看完 scala training
 - 看了一些基本 scala 語法
- [DCD] 登入 class 進度 + 20%

# 2015-01-29 (四)
### Goal
- [iCook] 完成 SDK 修改與 demo App 整合
- [iCook] 完成 integration guide, 與 YT review?
- [Recommender] 看完 spark training video 
- [DCD] 完成登入判斷與實做

### Result
- [iCook] 完成 SDK 修改與 demo App 整合 source code version
- [iCook] 完成 integration guide draft
- [AppleDaily] 包新版給 Apollo, 原來少了 arch armv7s
- [Recommender] 看完 spark training 3/4
- [DCD] pending..... 發懶中

# 2015-01-28 (三)
### Goal
- 完成 icook demo app
 - 撰寫第一版 integration guide
 - 等後台開發
- [Recommender] 看完 spark training video
 - 構思我們要怎麼做
- [DCD] 有點進展 orz...

### Result
- [iCook] 下午討論要修改的細節, 已修改部分
 - 弄新的 demo app project & workspace
 - 撰寫 integration guide
 - 完成 demo app code, SDK 待改
- [DCD] 開始撰寫 SDK
 - 登入先用 file 來判斷

# 2015-01-27 (二)
### Goal
- 研讀 aws hadoop 文件
- 找 YT 看後台還有沒有什麼可做的
- [CrystalExpress] 找出 animation 只有兩張不會播的原因
- [DCD] 程式架構
 - vc transition

### Result
- 研究了 spark, 感覺更好更適合目前的技術
 - 看 spark summit 2014 training 的影片 [75%]
 - 很想要有點什麼 demo
- [CrystalExpress]
 - animation 沒有 bug, 純粹是看錯 ad
 - 晚上開會說要先做 icook
- [DCD] still pending...........

# 2015-01-26 (一)
### Goal
- 完成 item summary export 的功能
- [DCD] 程式架構
 - vc transition

### Results
- 已完成 item summary export 功能
 - review by YT
 - already push code
- [CrystalExpress] 修正 ios facebook 粉絲團問題
 - 1.0.10 SDK, 已寄信給豐懇
- [DCD] 太累 pending 中

# 2015-01-22 (四)
### Goal
- 看 simple workflow doc
 - 匯出報表功能
- [DCD] refactor 程式架構
 - 設計程式架構
 - 設計 vc transition 流程

### Result
- simple work flow 雛形
- [DCD] pending.....

# 2015-01-21 (三)
### Goal
- 看完 IBM 的 mahout 文件
- 思考 recommender system 的做法, 如何 evaluate
 - 畫一個 prototype 架構
- [DCD] 畫出第一頁 ViewController
- [DCD] fackbook 拉出朋友的資訊, 姓名, 大頭照

### Result
- 先做一個 offline 的 recommender 架構
- [DCD] 畫出 local 端的 line chart, 但還沒有 show 出體重資訊
 - 縱軸?
- [DCD] 先思考程式架構, facebook 如何拉出朋友?

# 2015-01-20 (二)
### Goal
- 大致上看完 recommender system, 做個簡單的筆記
- 跟 YT 討論可能的應用, 思考系統架構做法
- [DCD] 做出第一個 demo page
 - load local file to draw line chart
 - 點頭像進入另一個 view controller 

### Result
- recommender system 大致上看過, 但沒做筆記
- YT 說可以 study [[Apache Mahout]]
- [DCD] 串 facebook API
 - 可以拉到登入的 user 姓名, 大頭照

# 2015-01-19 (一)
### Goal
- 測試 ios app remove 沒有問題
- deploy storm 上 cluster
- demo app
 - 想一個主題, 可以幫助目前的 project

### Result
- 測試 ios app remove 的邏輯沒有發現 bug, 但是目前還無法理解 remove 的 tracking 為什麼會送
- deploy storm 上 cluster 成功
 - 必須使用 ubuntu 機器, jdk 用 1.7 版
 - 接 kinesis 算完把資料塞到 redis 上成功
- demo app
 - 看 recommender 的書, 想想可以做的應用跟架構 ongoing

# 2015-01-16 (五)
### Goal
- 了解 Storm 的 message 傳送機制
 - 看 java code
 - 整理成文件
 - 可以完整講解
- 簡單的 demo app
 - local mode

### Result
- 整理文件 75%
 - 簡單的 demo app --> 可以顯示即時的各種 type count
 - 發現有 remove type .... 囧
- deploy 又失敗 Q__Q