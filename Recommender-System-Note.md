# How to evaluate a recommender system ?
## Evaluation in information retrieval (IR)
評估 IR 的正確性, 推薦商品的準確度和完整度

### Common metrics
- **Precision**:  
a measure of exactness, determines the fraction of relevant items retrieved out of all items retrieved
```
                     tp          |good recommended|   
 Precision  =    ---------  =   -------------------   
                 tp  +  fp       |all recommended|   
```
- **Recall**:  
a measure of completeness, determines the fraction of relevant items retrieved out of all relevant items
```
                     tp          |good movie recommended|
 Recall     =   -----------  =  --------------------------
                 tp  +  fn          |all good movies|
```

- The **F1** Metric attempts to combine Precision and Recall into a single value for comparison purposes.
  - May be used to gain a more balanced view of performance
```
           Precision * Recall
 F1 = 2 * --------------------
           Precision + Recall
```
- The F1 Metric gives equal weight to precision and recall
  - Other Fβ metrics weight recall with a factor of β.
- **Rank Score** extends the recall metric to take the positions of correct items in a ranked list into account
  - Particularly important in recommender systems as lower ranked items may be overlooked by users
  - 把推薦的順序考量在裡面, 在 E-commerce 中是非常重要的影響
![Rank Score](https://github.com/roylo/Note/blob/master/RecommenderSystemNote/RankScore.png)

- **Liftindex**  
[[https://github.com/roylo/Note/blob/master/RecommenderSystemNote/LiftIndex.png | height = 200px ]]
- **Normalized Discounted Cumulative Gain**
[[https://github.com/roylo/Note/blob/master/RecommenderSystemNote/nDCG.png | height = 400px ]]

#### Example  
[[https://github.com/roylo/Note/blob/master/RecommenderSystemNote/IR_metric_example1.png | height = 400px]]
[[https://github.com/roylo/Note/blob/master/RecommenderSystemNote/IR_metric_example2.png | height = 400px]]

- Average precision
  - Average Precision (AP) is a ranked precision metric that places emphasis on highly ranked correct predictions (hits)  
[[https://github.com/roylo/Note/blob/master/RecommenderSystemNote/AveragePrecision.png | height = 250px]]

## Evaluation in Recommender System (RS)
### Metric measure error rate
- **Mean Absolute Error** (MAE) computes the deviation between predicted ratings and actual ratings  
[[https://github.com/roylo/Note/blob/master/RecommenderSystemNote/MAE.png | height = 50px]]
- **Root Mean Square Error** (RMSE) is similar to MAE, but places more emphasis on larger deviation  
[[https://github.com/roylo/Note/blob/master/RecommenderSystemNote/RMSE.png | height = 50px]]