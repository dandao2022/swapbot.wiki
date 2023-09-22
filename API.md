### getBaseData
获取单个ERC20基本资料
```bash
import {getBaseData} from "dandao"

let baseData = await getBaseData(address:string, chainId:number)

baseData{
    name: string,
    chain_id?: number,
    symbol: string,
    decimals: number,
    totalSupply: string,
    owner: string
    contractAddr: string
}

```

