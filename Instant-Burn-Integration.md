
# Instant Burn Integration

SDK for interacting with on-chain Instant Burn solution. 

## Installing

Using npm:

```bash
$ npm install oken-waas
```

Using yarn:

```bash
$ yarn add oken-waas
```

## TL;DR: full script example

```js
const  fs = require('fs')
const  path = require('path')
const  WaaS = require('oken-waas')
 
const  privateKey = fs.readFileSync(path.join(__dirname, 'private.key'), 'utf-8')
const  okenClientId = fs.readFileSync(path.join(__dirname, 'okenClientId.key'), 'utf-8')

// creating a WaaS instance with a oken-client-id and the corresponding private key
const { contracts, transactions, errors } = WaaS.connect({
  network:  networks.CELO.ALFAJORES,
  endpoint:  endpoints.STAGING,
  okenClientId,
  privateKey
})

// creates a carbon chain instance
const cc = contracts.carbonChain({
  address: '0xF4Db08607786253BCE3cc55Ad504E34335655337'
})

// creates an MCO2 token instance
const mco2 = contracts.controlledToken({
 address: '0xe1aef5200e6a38ea69ad544c479bd1a176c8a510'
})

// simple transaction checker example
const  startChecker = async  transactionId  => {
  const  checkInterval = 3000  // 3s, but ideally you would use a webhook to be notified when the transaction is mined
  const  checker = setInterval(async () => {
    console.log(`Checking '${transactionId}'...`)
    const  tx = await  transactions.get(transactionId)
    console.log(tx)
    
    if (tx.status === 'MINED') {
      console.log('Transaction successfully mined!')
      clearInterval(checker)
    }

    if (tx.status === 'REVERTED') {
      console.log('Transaction was reverted, something went wrong!')
      clearInterval(checker)
    }
  }, checkInterval)
}

// account setup
const setup = async () => {
  try {
    console.log('Scheduling approval...')
    const { transactionId } = await  mco2.approve({
      _spender:  '0xF4Db08607786253BCE3cc55Ad504E34335655337',
      _value:  '1000000000000000000000000000000'
    })

    console.log(`Transaction '${transactionId}' scheduled`)
    console.log(`Awaiting to check...`)

    await  startChecker(transactionId)
  } catch (error) {
    console.log(error)
    if (error  instanceof  errors.UNAUTHORIZED) {
      console.error('A known error type', error)
    } else {
      console.error(error.message, error.info)
    }
  }
}

// offseting transactions
const offset = async () => {
  try {
    console.log('Scheduling offset...')
    
    const { transactionId } = await  cc.offsetCarbon({
      _transactionInfo:  'my_transaction_id',
      _carbonTon:  '1000000000000000',
      _onBehalfOf:  'my customer'
    })

    console.log(`Transaction '${transactionId}' scheduled`)

    console.log(`Awaiting to check...`)
    await  startChecker(transactionId)
  } catch (error) {
    console.log(error)
    if (error  instanceof  errors.UNAUTHORIZED) {
      console.error('A known error type', error)
    } else {
      console.error(error.message, error.info)
    }
  }
}
 
setup()
offset() // to call offset, you'll first need to wait for setup command to be mined
```

## Context


Moss's Instant Burn solution was developed to allow micro offset transactions to be registered on chain with (much) lower fees, making them economically viable. This is done by batching offset transactions on Celo before sending them to Ethereum, therefore several offsets can be made with just one transaction.

Single offsets are hashed and added to a hashchain, which in turn is added to each batch before it is closed and sent to ethereum, providing mathematical proof that a given offset was indeed included in a given batch.

To offset carbon you'll need cMCO2 tokens, which Moss will provide you in consignation. cMCO2 tokens are MCO2 that were bridged from ethereum to Celo so 1 cMCO2 = 1 MCO2 = 1 carbon ton.

When you send an offset transaction to the blockchain, the smart contract will collect cMCO2 from your wallet at the amount of carbon ton you're offsetting. For example, if you're offsetting 1Kg of carbon, the smart contract will transfer 0.001 cMCO2 from your wallet. So in order to allow the Carbon Chain smart contract to transfer cMCO2 from your wallet, first you'll need to set allowance up.

All the examples in this documentation are pointing to a smart contract deployed on the `alfajores` testnet, which means all cMCO2 spend has no value and is provided for you to test the integration free of charge.

Once you finish the integration, you can set the `Celo` mainnet address in the request and start saving the Amazon rainforest!

Smart contract addresses:

**CarbonChain**:

```
Alfajores (testnet): 0xF4Db08607786253BCE3cc55Ad504E34335655337    
Celo (mainnet): 0x6c25425886c00d765cccf7f2A4fB785f42e40855     

```

**cMCO2**:

```
Alfajores (testnet): 0xe1aef5200e6a38ea69ad544c479bd1a176c8a510   
Celo (mainnet): 0x32a9fe697a32135bfd313a6ac28792dae4d9979d    
```

The Instant Offset is a set of smart contracts that are live on Celo and Ethereum blockchains. In order to interact with them in a RESTful manner, we provide **oken-waas**, a wallet-as-a-service API that handles the full transaction lifecycle - validation, signing, sending and pooling for inclusion in new blocks.

**oken-waas** is actually a contract-agnostic API built do enable interaction with any smart contract in an EVM-compatible blockchain. This documentation, however, targets the Instant Burn solution only.

## Example

### Initialize oken-waas SDK:

```js
const WaaS = require('oken-waas')

const privateKey = 'YOUR_PRIVATE_KEY'
const okenClientId = 'YOUR_CLIENT_ID'

const { contracts, transactions } = WaaS.connect({
  network: WaaS.networks.CELO.ALFAJORES,
  endpoint: WaaS.endpoints.STAGING,
  okenClientId,
  privateKey
})
```

# Scheduling architecture

Apart from wallet creation, which is synchronous, all requests that change state in the smart contract (POST, PUT, PATCH) work in a scheduling architecture, returning a `HTTP 202 - Accepted` and a transaction id for monitoring the request status.

Transactions are enqueued and sent sequentially in order to keep `nonce` progression consistent.

You can check transaction status either by polling it or by setting up a webhook (recommended) to receive requests from the API when the transaction get to a final state (`MINED`, `ERROR`, `REVERTED`).

Check the Transactions section for more details.

# Transactions webhook

The request confirmation sent by the API to the configured webhook will have a `x-oken-signature` header signed with a secret we'll provide you so you can check the request authenticity:

```
const check = async (signature, body) => {
  if (!signature || !body) throw new Error('Invalid webhook params')
  
  const webhookSecret = process.env.WEBHOOK_SECRET
  
  const hmac = crypto.createHmac('sha256', webhookSecret) // Create a HMAC SHA256 hash using the secret  
  hmac.update(JSON.stringify(body), 'utf8') // Update the token hash with the request body using utf8 const 
  digest = hmac.digest('hex')

  if (digest !== signature) throw new Error('Invalid webhook signature')
```

### IMPORTANT: A NOTE ABOUT AMOUNTS

Tokens usually follow the same "decimal" schema as ether: `1 ether` is `1 * 10^18` wei, which means 1 cMCO2 is actually `1000000000000000000` for the blockchain.

So if you're about to offset 1kg of carbon, or 0.001 cMCO2, you need to convert that amount to `0.001 * (1 * 10^18)`, or `1 * 10^15` or: `1000000000000000`.

You can test how this works live on this ether converter website: [https://eth-converter.com/](https://eth-converter.com/)

# Creating contract instances

You'll need two contract instances in order to setup your account and offset transactions: an MCO2 instance and a CarbonChain instance:

```
const mco2 = contracts.controlledToken({
  address:  '0xe1aef5200e6a38ea69ad544c479bd1a176c8a510' // address of mco2 in the network (alfajores/forno)
})
```
```
const cc = contracts.carbonChain({
  address:  '0xF4Db08607786253BCE3cc55Ad504E34335655337'// address of carbon chain in the network (alfajores/forno)
})
```

# Methods

### Setup:
For Instant Burn smart contacts to be able to spend MCO2 from your account, you need to approve transactions form your wallet on MCO2 but issuing an **approve** command. You'll need to grant this allowance just once.

### Approve:

```js
const receipt = await mco2.approve({
  _spender: '0xF4Db08607786253BCE3cc55Ad504E34335655337', // address of carbon chain in the network (alfajores/forno)
  _value: '115792089237316195423570985008687907853269984665640564039457584007913129639935' // approves the MAX_UINT amount to carbon chain smart contract
})
```

RESPONSE:
```
HTTP 202 - Accepted
Body: { "transactionId: "1ZRFFXSoves9G4q9KcP9" }
```

Please notice all amounts are in ``wei``.


### Offset:

To offset, you'll call the offsetCarbon method passing the amount of MCO2 in `wei`:

```js
const { transactionId } = await cc.offsetCarbon({
  _transactionInfo: 'some_transction_id_or_info', // arbitrary string info
  _carbonTon: '1000000000000000', // amount of MCO2 to be offset
  _onBehalfOf: 'chuck_norris_id' // reference to the user the offset is being made for
})
```

RESPONSE:
```
HTTP 202 - Accepted
Body: { "transactionId: "1ZRFFXSoves9G4q9KcP9" }
```

Please notice all amounts are in ``wei``.

# Transactions

To query scheduled transactions, you'll use the **transaction** object returned by the WaaS instance.

Transactions status are:

`CREATED`: Transaction was registered and it's waiting to be enqueued.  
`ENQUEUING`: Transaction is being enqueued.  
`ENQUEUED`: Transaction was enqueued and it's waiting to be sent to blockchain.  
`SENDING`: Transaction is being sent to blockchain.  
`SENT`: Transaction was sent to blockchain and it's waiting to be included in a block.  
`AWAITING_RETRY`: There was a transient problem while sending the transaction, will be retried in a short while. No action is needed.  
`MINED`: Transaction was successfully included in a block.  
`ERROR`: There was an error while sending the transaction. Please check the `errorReason` field.  
`REVERTED`: There was and error while executing the transaction and it was reverted. Please check the revert reason on a block explorer.

Some fields are conditionally added to the response payload, given the transaction state.

When the transaction reaches the `SENT` state, two fields are added: `hash` e `links`. While `hash` is the transaction hash, `links` will have the full url to check the transaction on the network explorer.

If there was an error in the transaction, the `errorReason` field is added.

Please note the API set the transaction status to `MINED` as soon as the transaction is found in a block. It is up to your integration to decide how many blocks are needed to consider a transaction as final.

### Approve transactions response example

```js
{
  status: 'MINED',
  created: '2021-09-15T13:37:46.736Z',
  network: 'alfajores',
  id: '3bhFEWivAXxkHX8JoR8d',
  hash: '0xcff7f7af0d03a98a27bc579ea58a08e4817c66e0c211fd096ef603b612898efa',
  lastCheck: '2021-09-15T13:37:52Z',
  confirmations: 1,
  links: {
    blockscout: 'https://alfajores-blockscout.celo-testnet.org/tx/0xcff7f7af0d03a98a27bc579ea58a08e4817c66e0c211fd096ef603b612898efa'
  }
}
```

### Offset transactions response example

When querying for an offset transaction by its id, you'll also get the result from the offset made. You'll find the offset details in the `events` array, which includes the transaction and batch indexes. You can use these values to query offsets and batches at any time (check the Carbon Chain State section for more details):

```js
{
  status: 'MINED',
  created: '2021-09-15T13:40:07.682Z',
  network: 'alfajores',
  id: '1ZRFFXSoves9G4q9KcP9',
  hash: '0x2f3d400f6135530f09db9d985b8799334abe90b36f70aa6b350d0d9d0b85c7fa',
  lastCheck: '2021-09-15T13:40:16Z',
  confirmations: 22,
  events: [
    {
      name:  'CarbonOffset',
      values: {
        carbonTon:  '1000000000000000',
        transactionInfo:  'my_transaction_id',
        onBehalfOf:  'my customer',
        sender:  '0x01862cc317b3392db9f1e6bf517f4349ddb5fdaa',
        offsetHash:  '0xeb09527c3ec46c81396522bed62d6004abba7d94a4781b61e95952e9f10d18d2',
        transactionIndex:  '10059',
        batchIndex:  '13'
     }
    }
  ],
  links: {
    blockscout: 'https://alfajores-blockscout.celo-testnet.org/tx/0x2f3d400f6135530f09db9d985b8799334abe90b36f70aa6b350d0d9d0b85c7fa'
  }
}
```

# Carbon Chain State

### Get Offset Transaction:

```js
const batch = await cc.transactions({
  unnamed1: 351 // offset index
})
```

Output:

```json
{
  '0': '1',
  '1': 'txinfo',
  '2': 'me',
  '3': '0xE42DD19efaCaF0339A5634Dcdf563754E7d98743',
  '4': '0xd7f543d650a14acbaf1ecd853cb52df022f92d0b74da14680b93b411aae66d66',
  '5': '0',
  carbonTon: '1',
  transactionInfo: 'txinfo',
  onBehalfOf: 'me',
  sender: '0xE42DD19efaCaF0339A5634Dcdf563754E7d98743',
  offsetHash: '0xd7f543d650a14acbaf1ecd853cb52df022f92d0b74da14680b93b411aae66d66',
  batchNumber: '13'
}

```

### Get Batch:

```js
const batch = await cc.batches({
  unnamed1: 0 // batch index
})
```

Output:

```json
{
  '0': '1',
  '1': '0x11f43e33f083ee450fb67a791c3b8da72048bf7a205eee6fff432ce8a399f162',
  '2': '1619464238',
  '3': '4822412',
  totalCarbonOffset: '1',
  hashChain: '0x11f43e33f083ee450fb67a791c3b8da72048bf7a205eee6fff432ce8a399f162',
  timestamp: '1619464238',
  blockNumber: '4822412'
}
```

Batches are only available after they're closed, which can happen by reaching the maximum amount of transaction in each batch (currently at 8000 txs) or a maximum amount of time between each batch (currently at 24h). These values are still being tweaked and can be changed to achieve better optimization.

Finally, to check whether a transaction was included in a batch, you can call the check method passing the transaction index. This method will recalculate the hashchain of the batch using the previous batch hashchain and all transactions in the batch, including the one you're checking. If you get a `true` boolean (and of course you will), this means we've got a mathematical proof that the transaction is in the batch.



## License

[MIT](LICENSE)
