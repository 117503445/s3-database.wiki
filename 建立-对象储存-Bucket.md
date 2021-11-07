<!--
 * @Author: HaoTian Qi
 * @Date: 2021-10-22 11:04:42
 * @Description: 
 * @LastEditTime: 2021-10-22 11:16:43
 * @LastEditors: HaoTian Qi
-->

# 建立 对象储存 Bucket

只要兼容 S3 API 标准即可。大多数国内云厂商的对象储存都是兼容 S3 的，私有部署也可以选用 min.io。

下文以 阿里云 OSS 为例。

1. <https://oss.console.aliyun.com/overview>

![oss-create-bucket](https://raw.githubusercontent.com/wiki/117503445/s3-database/images/oss-create-bucket.png)

2. 创建 Bucket，进行设置

![oss-create-settings-1](https://raw.githubusercontent.com/wiki/117503445/s3-database/images/oss-create-settings-1.png)

![oss-create-settings-2](https://raw.githubusercontent.com/wiki/117503445/s3-database/images/oss-create-settings-2.png)

3. 获取到所需信息

![oss-host](https://raw.githubusercontent.com/wiki/117503445/s3-database/images/oss-host.png)

4. 设置跨域 把前端的host 加入到允许的列表中

![oss-cors](https://raw.githubusercontent.com/wiki/117503445/s3-database/images/oss-cors.png)

允许 Headers: Cache-Control

暴露 Headers: Cache-Control
