# Goal 
To provide a recommender system to improve mobile AD CTR.
- 2 scenario
 - 新的廣告要推薦給哪些 user
 - 新的 user 來要給他哪些廣告

## Source
- UserID
- ADID
- Click
- Impression
- Install (for some ad is software install link)

## Possible solutions
Need to survey and decide which solution is easy to implement and suitable for our problem.
- Apache Mahout
- Spark + MLlib
- Storm + Machine Learning

## Plan tasks
1. 先在 local 端做假資料, 測試演算法可以跑
1. 串接資料
1. deploy 到 aws 機器上
1. automation

### Survey
- [real-time-machine-learning](http://www.slideshare.net/VinothKumarKannan/real-time-machine-learning)