### Failed to set the CHAIN system variable 

Error: 
```
failed to get chainId, falling back on net_version...
Error: Missing required chain parameter: networkId
    at Common.setChain (/home/eynno/git_projects/zero-protocol/node_modules/@ethereumjs/common/src/index.ts:403:17)
    at new Common (/home/eynno/git_projects/zero-protocol/node_modules/@ethereumjs/common/src/index.ts:355:30)
    at Function.forCustomChain (/home/eynno/git_projects/zero-protocol/node_modules/@ethereumjs/common/src/index.ts:305:12)
    at makeCommon (/home/eynno/git_projects/zero-protocol/node_modules/hardhat/src/internal/hardhat-network/provider/utils/makeCommon.ts:25:17)
    at Function.create (/home/eynno/git_projects/zero-protocol/node_modules/hardhat/src/internal/hardhat-network/provider/node.ts:205:26)
    at async HardhatNetworkProvider._init (/home/eynno/git_projects/zero-protocol/node_modules/hardhat/src/internal/hardhat-network/provider/provider.ts:250:28)
    at async HardhatNetworkProvider._send (/home/eynno/git_projects/zero-protocol/node_modules/hardhat/src/internal/hardhat-network/provider/provider.ts:191:5)
    at async HardhatNetworkProvider.request (/home/eynno/git_projects/zero-protocol/node_modules/hardhat/src/internal/hardhat-network/provider/provider.ts:117:18)
    at async DeploymentsManager.getChainId (/home/eynno/git_projects/zero-protocol/node_modules/hardhat-deploy/src/DeploymentsManager.ts:443:23)
    at async DeploymentsManager.loadDeployments (/home/eynno/git_projects/zero-protocol/node_modules/hardhat-deploy/src/DeploymentsManager.ts:619:17)
```

Solution: 
Run `export CHAIN=ARBITRUM` or `export CHAIN=MATIC` or `export CHAIN=ETHEREUM`

### Failed to run script with typescript 

Error: 
```
/zero-protocol/hardhat.config.ts:25
                const getImplementation = async (proxyAddress: string) => {
                                                 ^^^^^^^^^^^^

SyntaxError: missing ) after argument list
    at Object.compileFunction (node:vm:352:18)
    at wrapSafe (node:internal/modules/cjs/loader:1032:15)
    at Module._compile (node:internal/modules/cjs/loader:1067:27)
    at Object.Module._extensions..js (node:internal/modules/cjs/loader:1155:10)
    at Module.load (node:internal/modules/cjs/loader:981:32)
    at Function.Module._load (node:internal/modules/cjs/loader:822:12)
    at Module.require (node:internal/modules/cjs/loader:1005:19)
    at require (node:internal/modules/cjs/helpers:102:18)
    at importCsjOrEsModule (/home/eynno/git_projects/zero-protocol/node_modules/hardhat/internal/core/config/config-loading.js:23:22)
    at loadConfigAndTasks (/home/eynno/git_projects/zero-protocol/node_modules/hardhat/internal/core/config/config-loading.js:56:22)
```

Solution: 
1. Install `ts-node` globally on your machine 
2. Run the script you were trying to run using `ts-node` instead of `node`