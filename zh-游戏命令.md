# FakePlayerHelper 插件游戏命令
**根命令为`/fp`,可以直接在游戏中输入`/help fp`获取帮助信息**  
**标注有"*"的参数为可选参数**
```
fp: 管理假人
Usage:
- /fp connect
- /fp list
- /fp add <假人名称: string>
- /fp remove <假人名称: string>
- /fp remove_all
- /fp tp <假人名称: string> <目标实体: target>
- /fp tp <假人名称: string> <目的地: x y z> [维度(overworld|nether|end): dimension]
```
## `/fp add`
- 功能: 添加一个假人
- 参数: `字符串` 假人名称
## `/fp remove`
- 功能: 添加一个假人
- 参数: `字符串` 假人名称
## `/fp remove_all`
- 功能: 添加所有假人
- 参数: 无
## `/fp list`
- 功能: 列出所有假人及其信息
- 参数: 无
## `/fp connect`
- 功能: 在未连接[`FakePlayer`](https://github.com/ddf8196/FakePlayer)的WebSocket服务端的情况下使用此命令可以连接WebSocket服务端
- 参数: 无
## `/fp tp`
- 功能: 传送一个假人
### `重载命令I`
- 参数: 
  - `字符串` 目标假人
  - `目标选择器` 传送的目的地实体
### `重载命令II`
- 参数:
  - `字符串` 目标假人 
  - `命令坐标` 目的地坐标(x y z)
  - *`枚举` 目的地维度(只可填`overworld`|`nether`|`end`,默认为**命令执行者所处的维度**)