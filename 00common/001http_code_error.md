# Http Code Error

| code | English | 中文 |
| :--- | :--- | :---|
| 200  | Success| 	成功| 
| 300  | Network error | 网络异常| 
| 400  | Asset id format error | 资产ID非法 资产ID格式错误| 
| 401  | Address format error | 地址格式非法 地址格式错误| 
| 402  | platform not found | 未知的系统平台 | 
| 403  | the ip or wallet is banned | 钱包或IP被禁止访问服务| 
| 404  | can't find the xpub | 公钥非法 无法找到公钥| 
| 405  | incorrect wallet index range | 非法的钱包派生路径 钱包派生路径错误| 
| 406  | already join the multi-sign wallet | 已加入多签  已加入多签钱包| 
| 407  | ail to join wallet because signers count has reached upper bound n 多签钱包已创建完成| 
| 408  | filter error | 错误的筛选条件 筛选条件错误| 
| 413  | can't find the xpub |公钥非法 无法找到公钥|
| 500  | Fail to build payment | 创建交易失败，请稍后重试|
| 501  | Transfer amount cannot be empty | 转账金额不能为空|
| 502  | Destination address cannot be empty | 转账地址不能为空|
| 503  | Insufficient balance | 资产余额不足 |
| 504  | Insufficient fee balance | 手续费余额不足 |
| 505  | Illegal transfer amount | 请填写合法的转账金额 请填写正确的转账金额|
| 506  | please wait until required numbers of signers join | 钱包未完成创建 钱包创建未完成|
| 507  | tx proposal pending | (submit交易的时候发现签名未完成)签名未完成|
| 508  | tx proposal reject |（ submit交易提议被拒绝）交易已被拒绝 |
| 509  | pubkey not found among tx_proposal's signerst |（本人没有签名的权限）尚未获取签名权限|
| 510  | already sign the TxProposal |（本人的的签名已经完成）您已签名完成|
| 511  | already reject the TxProposa |（本人已拒绝签名这次的交易提议）您已拒绝此次交易|
| 512  | sign errort |（本人本次的签名错误）您的签名有误 |
| 513  | empty build receivers | 接收者为空 收款人为空 |
| 514  | the asset is prohibited from cross chain | 被资产被进制跨链 该资产暂时无法跨链|
| 600  | Network error | 网络异常 |
| 601  | Fail to submit transaction, please try again later | 网络异常，请稍后重试 |

