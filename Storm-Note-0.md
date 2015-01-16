Storm Learning
==============
Environment Setup
-----------------
#### Install `lein 2`
1. Download the script: `wget https://raw.github.com/technomancy/leiningen/stable/bin/lein`
1. Move the script to $PATH, e.g.: `mv lein /usr/local/bin/`
1. Make the script executable, e.g.: `chmod +x /usr/local/bin/lein`
1. Execute `lein` (leiningen will install automatically)

#### Download Storm-deploy
1. Clone storm-deploy: `git clone https://github.com/nathanmarz/storm-deploy.git`
1. `cd storm-deploy`
1. Download all dependencies: `lein deps`

#### Configure `~/.pallet/config.clj`

```bash
(defpallet
  :services
  {
   :default {
             :blobstore-provider "aws-s3"
             :provider "aws-ec2"
             :environment {:user {:username "storm"
                                  :private-key-path "PRIVATE_KEY_PATH"
                                  :public-key-path "PUBLIC_KEY_PATH"}
                           :aws-user-id "AWS_ACCOUNT_ID"}
             :identity "AWS_ACCESS_KEY"
             :credential "AWS_ACCESS_KEY_SECRET"
             :jclouds.regions "AWS_REGION"
             }
    })
```

1. PRIVATE_KEY_PATH: Path to private rsa key, e.g. ~/.ssh/id_rsa.
1. PUBLIC_KEY_PATH: Path to public rsa key, e.g. ~/.ssh/id_rsa.pub.
1. AWS_ACCOUNT_ID: Can be found on the AWS site, under Security Credentials and Account Identifiers. The id is in the format XXXX-XXXX-XXXX.
1. AWS_ACCESS_KEY: Can be found on the AWS site, under Security Credentials and Access Keys.
1. AWS_ACCESS_KEY_SECRET: Can only be read once upon creating the Access Keys. It you have not saved the information, you must create a new set of Access Keys. This can be done on the AWS site, under Security Credentials and Access Keys. Then click Create New Access Key.
1. AWS_REGION: Should be the same region as the new instances will be started in. For this project, choose us-east-1.

#### Configure `storm-deploy/conf/clusters.yaml`
- 注意 region 要和 `~/.pallet/config.clj` 裡設定的一樣, 並使用那個 region 可以用的 image
- 可以用 spot-price 去拉機器

#### Launch a cluster
```
lein deploy-storm --start --name CLUSTER_NAME [--branch BRANCH_ID] [--commit COMMIT_ID]
```
1. `CLUSTER_NAME` 幫你的 cluster 取個名字, **一定要小寫!! (我有錯過 orz)**
1. `--branch BRANCH_ID` 指定 storm 用的 branch, 預設是 `master`, 注意要跟 topology 用的一樣
1. `--commit COMMIT_ID` 指定 commit 的 id

沒問題的話就可以下指令 lanuch cluster, 這邊我有遇到幾個問題

1. hardware 沒有照我指定的 --> 我有 fork project 回來改 code  
[code commit on github](https://github.com/roylo/storm-deploy/commit/f4d832aa27962914bc0925ffda49790c2a9a6ef0)
1. storm-0.9.x 已經換了 build 的方法, 拉不到 maven 的 tar file --> 要改 mirror site 的版本  
[code commit on github](https://github.com/roylo/storm-deploy/commit/210d90767be09dc7ec759c925a546f77131d5732)

#### Test cluster
- 裝完如果沒有遇到問題, 應該就可以在 `NIMBUS_PUBLIC_IP:8080` 這裡看到 storm UI.

#### Useful command
1. checkout cluster ips  
`lein deploy-storm --ips --name stormtest`
Reference Links
---------------
1. [Understanding Storm](https://blog.safaribooksonline.com/2013/12/09/understanding-storm/)
1. [Storm deploy to aws ec2](https://blog.safaribooksonline.com/2013/12/27/storm-deploy-amazon-ec2/)
1. [Storm deploy](https://github.com/nathanmarz/storm-deploy)
1. [Storm starter](https://github.com/apache/storm/tree/master/examples/storm-starter)

Related Github Project
----------------------
1. [Kinesis-storm-spout](https://github.com/awslabs/kinesis-storm-spout)
1. [storm starter](https://github.com/apache/storm/tree/master/examples/storm-starter)
1. [aws-blog-kinesis-storm-clickstream-app](https://github.com/awslabs/aws-big-data-blog/tree/master/aws-blog-kinesis-storm-clickstream-app)
1. [node-storm](https://github.com/RallySoftware/node-storm)
