Welcome to the Setting-file wiki!
# 触达文档
## 设计方案
### 如何支持多公众号统一配置
微信公众号开发者模式需要在微信后台配置接收微信请求的接口，我们通过在接口参数中配置前缀相同但参数不同的url，例如
1. 公众号1： 配置url为：http:xxxx.com/weixin/1
2. 公众号2： 配置url为：http:xxxx.com/weixin/2

后台接口通过参数值在后台获取参数相同的公众号appid等必要信息，根据appid进行分发请求