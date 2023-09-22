### getBaseData
获取单个ERC20基本资料
```bash
import {getBaseData} from "dandao"

let baseData = await getBaseData(address:string, chainId:number)

baseData{
    name: string,
    chain_id: number,
    symbol: string,
    decimals: number,
    totalSupply: string,
    owner: string
    contractAddr: string
}

```
### batchGetBaseData
批量获取ERC20基本资料
```bash
import {batchGetBaseData} from "dandao"

let baseDatas = await batchGetBaseData(address:string[], chainId:number)

baseDatas{
    name: string,
    chain_id: number,
    symbol: string,
    decimals: number,
    totalSupply: string,
    owner: string
    contractAddr: string
}[]

```
### addContract
批量获取ERC20合约详细信息
```bash
import {addContract} from "dandao"

let contracts = await addContract(addresses:string[], chainId:number)

contracts{
    chain_id: number,
    name: string,
    symbol: string,
    decimals: string | number,
    total_supply: string | number,
    owner: string,
    address: string,
    is_add_liquidity: number,
    is_remove_liquidity: number,
    is_get_swap_fee: number,
    pools: string,
    liquidity_pools: any,
    reserve0: string | number,
    first_price: string,
    liquidity_total: string | number,
    creator: string,
    update_time: number,
    create_time: number,
    buy_fee?: number,
    sell_fee?: number,
    block_number?: number,
    jsonPools?: any,
    LiquidityPools?: any,
    Token?: Token,
}[]
```
### getAllHolder
获取ERC20 holder
```bash
import {getAllHolder} from "dandao"

insertItem{
    chain_id: number,
    name: string,
    symbol: string,
    decimals: string | number,
    total_supply: string | number,
    owner: string,
    address: string,
    is_add_liquidity: number,
    is_remove_liquidity: number,
    is_get_swap_fee: number,
    pools: string,
    liquidity_pools: any,
    reserve0: string | number,
    first_price: string,
    liquidity_total: string | number,
    creator: string,
    update_time: number,
    create_time: number,
    buy_fee?: number,
    sell_fee?: number,
    block_number?: number,
    jsonPools?: any,
    LiquidityPools?: any,
    Token?: Token,
}

let holders = await getAllHolder(contract:insertItem, chainId:number)

holders{
  address:string,
  balance:string,
  percent:number
}[]
```

