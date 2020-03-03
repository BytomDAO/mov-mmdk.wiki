# Send Order Error

| code | English | 中文 |
| :--- | :--- | :---|
| 700  | illegal mov order price | 	请输入正确的价格| 
| 701  | price offset exceeds limit | 价格高于或低于当前价格的60%| 
| 702  | mov order id not found |  订单不存在| 
| 703  | unable to cancel mov order: either it's not mature, or it has been canceled/dealed/rolled-back. | 订单状态错误
| 704  | parse symbol error | 交易对不存在 | 
| 705  | can't swap 1 unit of want asset | 交易数量小于资产最小单位| 
| 706  | cannot place order by a multi-sig wallet | 非单签钱包 多签钱包暂不支持| 
| 707  | not found address | 地址不存在 | 
| 708  | not found asset  | 资产不存在| 
| 709  | contain undefined mov status | 未知的订单状态| 
| 710  | side not buy and sell | 交易方向错误 | 
| 711  | illegal request params | 请求参数错误 | 
| 716  | this trade symbol already off from mov platform | 该交易对已经从mov平台上下架| 