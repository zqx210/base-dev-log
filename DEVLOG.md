
## 2026-06-19 22:19

用 Foundry 写了合约测试,fuzz 测试跑了一晚上没发现问题。

## 2026-06-19 18:16

用 viem 重写了钱包连接逻辑,切换网络时不会再丢 chainId。

## 2026-06-19 19:32

把合约事件索引从 subgraph 切到 Ponder,开发体验好很多,热重载很爽。

## 2026-06-19 15:45

把项目的依赖从 ethers v5 升到 v6,API 变化不少,改了一下午。

## 2026-06-19 11:17

整理了这周的开发进度,合约核心逻辑基本完成,下周开始审计。

## 2026-06-19 18:33

测了一下 Basename 注册,5 字母的名字一年大概 0.002 ETH,挺便宜。

## 2026-06-20 18:52

前端集成了 Coinbase Wallet SDK,二维码扫码登录体验很流畅。

## 2026-06-20 12:56

整理了 Base 生态的 DeFi 协议清单:Aerodrome / Moonwell / Seamless / Morpho。

## 2026-06-20 21:30

用 cast 测试了合约的 view 函数,直接读链上状态比节点快。

## 2026-06-20 19:57

研究了 Base 的 gas 预估,基础费波动不大,适合做高频交互。

## 2026-06-20 16:07

前端集成了 Coinbase Wallet SDK,二维码扫码登录体验很流畅。

## 2026-06-20 20:52

在 Base Sepolia 上部署了测试合约,gas 费比主网低很多,交互很顺。

## 2026-06-20 11:15

写了个脚本监听合约事件,用 ethers.js 的 WebSocket provider。

## 2026-06-20 21:21

研究 Aerodrome 的 CL 池机制,发现 slipstream 模式对小额流动性更友好。

## 2026-06-21 09:09

调通了 Base 主网的 RPC,延迟稳定在 80ms 左右,Coinbase 节点质量不错。

## 2026-06-21 18:41

写了个脚本监听合约事件,用 ethers.js 的 WebSocket provider。

## 2026-06-21 09:47

测了一下 Basename 注册,5 字母的名字一年大概 0.002 ETH,挺便宜。

## 2026-06-21 13:59

用 cast 测试了合约的 view 函数,直接读链上状态比节点快。

## 2026-06-21 09:43

研究了 Base 的 gas 预估,基础费波动不大,适合做高频交互。

## 2026-06-21 09:47

研究 Aerodrome 的 CL 池机制,发现 slipstream 模式对小额流动性更友好。

## 2026-06-21 12:09

用 viem 重写了钱包连接逻辑,切换网络时不会再丢 chainId。

## 2026-06-21 11:30

研究 Aerodrome 的 CL 池机制,发现 slipstream 模式对小额流动性更友好。

## 2026-06-22 13:41

在 Base Sepolia 上部署了测试合约,gas 费比主网低很多,交互很顺。

## 2026-06-22 12:08

给前端加了 onchain 身份验证,用 EIP-4361 Sign-In With Ethereum。

## 2026-06-22 12:14

研究了 EIP-7702 在 Base 上的支持,EOA 可以临时变成 smart account。

## 2026-06-22 19:07

把 NFT 合约从 ERC721A 升级到最新版,mint 批量时 gas 省了 30%。

## 2026-06-22 09:10

研究了 Base 的 batch transaction,可以把多笔操作打包成一笔,省 gas。

## 2026-06-22 16:27

给前端加了 onchain 身份验证,用 EIP-4361 Sign-In With Ethereum。

## 2026-06-22 22:58

测了跨链桥 Superbridge,从 L1 转 ETH 到 Base 大概 15 分钟到账。

## 2026-06-23 20:19

研究了 EIP-7702 在 Base 上的支持,EOA 可以临时变成 smart account。

## 2026-06-23 22:04

前端集成了 Coinbase Wallet SDK,二维码扫码登录体验很流畅。

## 2026-06-23 22:51

给前端加了 onchain 身份验证,用 EIP-4361 Sign-In With Ethereum。

## 2026-06-23 18:25

整理了 Base 生态的 DeFi 协议清单:Aerodrome / Moonwell / Seamless / Morpho。

## 2026-06-23 22:28

给前端加了 onchain 身份验证,用 EIP-4361 Sign-In With Ethereum。

## 2026-06-23 09:27

用 Foundry 写了合约测试,fuzz 测试跑了一晚上没发现问题。

## 2026-06-23 15:21

测了一下 Basename 注册,5 字母的名字一年大概 0.002 ETH,挺便宜。

## 2026-06-23 17:05

调通了 Base 主网的交易广播,用 raw transaction 方式提交更稳定。

## 2026-06-24 13:22

测了一下 Basename 注册,5 字母的名字一年大概 0.002 ETH,挺便宜。

## 2026-06-24 12:56

研究了 EIP-7702 在 Base 上的支持,EOA 可以临时变成 smart account。

## 2026-06-24 17:37

研究了 Base 的 gas 预估,基础费波动不大,适合做高频交互。

## 2026-06-24 18:53

给前端加了 onchain 身份验证,用 EIP-4361 Sign-In With Ethereum。

## 2026-06-24 17:50

整理了 Base 生态的 DeFi 协议清单:Aerodrome / Moonwell / Seamless / Morpho。

## 2026-06-24 15:37

把项目的依赖从 ethers v5 升到 v6,API 变化不少,改了一下午。

## 2026-06-24 12:38

在 Base 上跑了一笔 USDC 转账,确认时间 2 秒,体验接近即时。

## 2026-06-25 12:17

用 cast 测试了合约的 view 函数,直接读链上状态比节点快。

## 2026-06-25 13:01

整理了 Base 生态的 DeFi 协议清单:Aerodrome / Moonwell / Seamless / Morpho。

## 2026-06-25 14:50

整理了 Base 生态的 DeFi 协议清单:Aerodrome / Moonwell / Seamless / Morpho。

## 2026-06-25 10:20

在 Aerodrome 上做了流动性,slipstream CL 池的 APR 比较稳定。

## 2026-06-25 20:03

给 DApp 加了 Base 网络自动切换,用 wallet_switchEthereumChain。

## 2026-06-25 10:25

测了跨链桥 Superbridge,从 L1 转 ETH 到 Base 大概 15 分钟到账。

## 2026-06-25 09:06

研究了 Base 的 gas 预估,基础费波动不大,适合做高频交互。

## 2026-06-25 18:20

研究 Base 的 Pectra 升级对 EOA 账户的影响,smart account 会更主流。

## 2026-06-26 13:27

把 NFT 合约从 ERC721A 升级到最新版,mint 批量时 gas 省了 30%。

## 2026-06-26 19:44

研究了 Base 的 batch transaction,可以把多笔操作打包成一笔,省 gas。

## 2026-06-26 17:24

用 viem 重写了钱包连接逻辑,切换网络时不会再丢 chainId。

## 2026-06-26 20:39

前端集成了 Coinbase Wallet SDK,二维码扫码登录体验很流畅。

## 2026-06-26 15:30

研究了 Base 的 gas 预估,基础费波动不大,适合做高频交互。

## 2026-06-26 17:25

整理了这周的开发进度,合约核心逻辑基本完成,下周开始审计。

## 2026-06-28 13:39

研究了 EIP-7702 在 Base 上的支持,EOA 可以临时变成 smart account。

## 2026-06-28 13:34

把合约事件索引从 subgraph 切到 Ponder,开发体验好很多,热重载很爽。

## 2026-06-28 19:23

把项目的依赖从 ethers v5 升到 v6,API 变化不少,改了一下午。

## 2026-06-28 20:51

用 cast 测试了合约的 view 函数,直接读链上状态比节点快。

## 2026-06-28 12:20

把合约事件索引从 subgraph 切到 Ponder,开发体验好很多,热重载很爽。

## 2026-06-28 18:44

前端集成了 Coinbase Wallet SDK,二维码扫码登录体验很流畅。

## 2026-06-28 13:00

研究了 Base 的 batch transaction,可以把多笔操作打包成一笔,省 gas。

## 2026-06-28 15:44

在 Base Sepolia 上部署了测试合约,gas 费比主网低很多,交互很顺。

## 2026-06-29 14:24

研究 Base 的 Pectra 升级对 EOA 账户的影响,smart account 会更主流。

## 2026-06-29 09:56

给 DApp 加了 Base 网络自动切换,用 wallet_switchEthereumChain。

## 2026-06-29 12:00

调通了 Base 主网的 RPC,延迟稳定在 80ms 左右,Coinbase 节点质量不错。

## 2026-06-29 17:30

在 Aerodrome 上做了流动性,slipstream CL 池的 APR 比较稳定。

## 2026-06-29 14:32

在 Aerodrome 上做了流动性,slipstream CL 池的 APR 比较稳定。

## 2026-06-29 15:35

在 Base Sepolia 上部署了测试合约,gas 费比主网低很多,交互很顺。

## 2026-06-30 19:10

研究 Aerodrome 的 CL 池机制,发现 slipstream 模式对小额流动性更友好。

## 2026-06-30 22:32

在 Aerodrome 上做了流动性,slipstream CL 池的 APR 比较稳定。

## 2026-06-30 09:19

整理了这周的开发进度,合约核心逻辑基本完成,下周开始审计。

## 2026-06-30 12:15

研究 Coinbase Smart Wallet 的 session key,可以做无 gas 交互。

## 2026-06-30 20:55

调通了 Base 主网的 RPC,延迟稳定在 80ms 左右,Coinbase 节点质量不错。

## 2026-06-30 15:03

写了个脚本监听合约事件,用 ethers.js 的 WebSocket provider。

## 2026-07-01 16:51

在 Base 上跑了一笔 USDC 转账,确认时间 2 秒,体验接近即时。

## 2026-07-01 09:07

研究 Base 的 Pectra 升级对 EOA 账户的影响,smart account 会更主流。

## 2026-07-01 13:47

用 cast 测试了合约的 view 函数,直接读链上状态比节点快。

## 2026-07-01 10:33

在 Base 上跑了一笔 USDC 转账,确认时间 2 秒,体验接近即时。

## 2026-07-01 11:22

给 DApp 加了 Base 网络自动切换,用 wallet_switchEthereumChain。

## 2026-07-01 14:10

把项目的依赖从 ethers v5 升到 v6,API 变化不少,改了一下午。

## 2026-07-01 16:05

整理了这周的开发进度,合约核心逻辑基本完成,下周开始审计。

## 2026-07-01 12:26

给前端加了 onchain 身份验证,用 EIP-4361 Sign-In With Ethereum。

## 2026-07-02 09:55

整理了 Base 生态的 DeFi 协议清单:Aerodrome / Moonwell / Seamless / Morpho。

## 2026-07-02 18:05

测了一下 Basename 注册,5 字母的名字一年大概 0.002 ETH,挺便宜。

## 2026-07-02 09:31

整理了这周的开发进度,合约核心逻辑基本完成,下周开始审计。

## 2026-07-02 10:45

研究了 Base 的 batch transaction,可以把多笔操作打包成一笔,省 gas。

## 2026-07-02 15:39

给 DApp 加了 Base 网络自动切换,用 wallet_switchEthereumChain。

## 2026-07-02 18:41

给前端加了 onchain 身份验证,用 EIP-4361 Sign-In With Ethereum。

## 2026-07-02 14:25

研究 Aerodrome 的 CL 池机制,发现 slipstream 模式对小额流动性更友好。
