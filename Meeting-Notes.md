# 11 Nov 2020
- **4 mins**:  Github Project/Repository structures
  - [Project board](https://github.com/hypha-dao/treasury-service/projects/1) 
  - [treasury-service](https://github.com/hypha-dao/treasury-service)        :  primary service for consolidated history
  - [multichain](https://github.com/hypha-dao/multichain)  :  services for querying various chain dependencies  (just rename hypha-dao/bitcoin?)
  - [accounting-contracts](https://github.com/hypha-dao/accounting-contracts)  :  smart contracts for double-entry accounting

- **10 mins**:  Existing UI Tour
  - How do we sharpen design and specifications for the UI? (Max - show example)

- **10 mins**:  Review queries and results, including common data attributes
  - Ethereum format likely needs to use Gnosis API
    - https://docs.gnosis.io/safe/docs/services_transactions/

- Two decisions are needed to progress with smart contracts:
  - Specification for the consolidated inbound multichain transactions
  - Decision for on-chain table format (existing or graph?)
    - Depends on reporting formats - [hledger examples](https://hledger.org/report-examples.html)
    - Should we use the existing double-entry accounting table format or the document graph format?
      - PROS of graph
        - integration with existing data
        - existing off-chain cache (dgraph)
      - CONS of graph
        - perhaps not as friendly for reporting
        - will need to model the existing tables as documents


### EOS Format
``` json
 {
      "trace": {
        "id": "4b4c5ece8b7272f3ef20904ce9dfcd7fd0550382cd416011b126037aab66f2e2",
        "block": {
          "num": 120930912,
          "id": "073542609c321dbafd2dfe03736f97ee907009a2d8893880e4012fbfb8a35b10",
          "timestamp": "2020-05-16T05:21:25.5Z"
        },
        "matchingActions": [
          {
            "account": "eosio.token",
            "name": "transfer",
            "seq": "123103693413",
            "json": {
              "from": "wallthoteos3",
              "to": "thehyphabank",
              "quantity": "2.6466 EOS",
              "memo": "pollinatenow"
            }
          }
        ]
      }
    },
```

### Bitcoin Format
``` json 
 {
      "id": "5f8b6d72e97d50407d859d61",
      "confirmations": 3246,
      "txid": "575d4fb5724972f694168f641bd2273a679beebcc50947a033887da9700dcdff",
      "blockheight": 653225,
      "fees": 34889,
      "time": 1602973127,
      "size": 510,
      "amount": 14872071,
      "action": "sent",
      "addressTo": "3Ew8tnhCcEWEeVeJjfPwBM9VpcdToHEJ3X",
      "outputs": [
        {
          "address": "3Ew8tnhCcEWEeVeJjfPwBM9VpcdToHEJ3X",
          "amount": 14872071,
          "message": "Antonio (RedID = 83 + 86) = $1,702",
          "encryptedMessage": "{\"iv\":\"vyxy5pMaLcuBqYx1iOdoMw==\",\"v\":1,\"iter\":1,\"ks\":128,\"ts\":64,\"mode\":\"ccm\",\"adata\":\"\",\"cipher\":\"aes\",\"ct\":\"GejxwQ9fMID9y9GF5LlKEqH0yt/9yMRSeR0bjkrLL1WNtS4PHrm5Lk6Q\"}"
        }
      ],
      "dust": false,
      "createdOn": 1602738494,
      "proposalId": "dfd742f1-6dd8-47cb-80f6-48f5bdae4bfc",
      "creatorName": "Alex",
      "message": "Antonio (RedID = 83 + 86) = $1,702",
      "actions": [
        {
          "createdOn": 1602738520,
          "type": "accept",
          "copayerId": "488175babd46087957476037b64fe6b5ac2779ba3fdcd8df99e6821fb439bd59",
          "copayerName": "Alex",
          "comment": ""
        },
        {
          "createdOn": 1602972015,
          "type": "accept",
          "copayerId": "b7a254ca9fe4bbf6fd71d63201c41e2313d9261ad9a3b7f05d96b0b8c12b02cf",
          "copayerName": "hyphany mobile",
          "comment": ""
        },
        {
          "createdOn": 1602973032,
          "type": "accept",
          "copayerId": "944a281f3d4f3763ed2bdf14bf227930fe5d9403ff68b31ce99fe71526cee321",
          "copayerName": "Nikolaus Heger",
          "comment": ""
        }
      ],
      "customData": null,
      "encryptedMessage": "{\"iv\":\"t13VQzf8eLgT1GO2jWlG/A==\",\"v\":1,\"iter\":1,\"ks\":128,\"ts\":64,\"mode\":\"ccm\",\"adata\":\"\",\"cipher\":\"aes\",\"ct\":\"SiotprGjCGcba2V2x5kIghiBH3FqcmTlnGXnyHXDhU4zCTLED+kMT30j\"}",
      "hasUnconfirmedInputs": false
    },
```

### Ethereum Format
``` json 
  {
      "block": {
        "hash": "0x3c3b0f3227a649bce29575d2abe1d255b11cd8b69e0f2f7bb7bd7a52b9efae8e",
        "number": 10038406,
        "header": {
          "timestamp": "1589113646000"
        }
      },
      "node": {
        "hash": "0x0b1cd7412301422c7241c3f93fdc02533f8c9ef9caa75a46caab5e8614c16aee",
        "from": "0xDd4438D2862A5f846c05a983419610270be00C51",
        "to": "0xC20f453a4B4995CA032570f212988F4978B35dDd",
        "value": "2000000000000000000",
        "gasPrice": "16000000000",
        "gasLimit": "34104",
        "gasUsed": "22718",
        "status": "SUCCEEDED"
      }
    }
```

## Examples from hledger style
Single currency examples from hledger style accounting
```
7/29	illumination 1922 USD (memo)
		Assets:Hypha Treasury:BTC:Vault #2			-$1,974.74      ; 27d88ba255<snip>
		Expenses:Seeds Contracts:illumination

6/27	Payment to lisalight231 and loveandlight				
		Assets:Hypha Treasury:BTC:Vault #2			-$6,020.00	; redemption IDs 12, 19, 20  487d7<snip>
		Expenses:Ambassadors:lisalight231 			$2,020.00
		Expenses:Ambassadors:loveandlight			$4,000.00

7/1	astoryteller first redemption
		Expenses:Brand Strategy & Activation:astoryteller	$7,000.00	; 
		Assets:Hypha Treasury:BTC:Vault #2			-$100.00	; 24de8cd4364a02ef<snip>
		Assets:Hypha Treasury:BTC:Vault #2			-$6,900.00 	; 6c77cbb970ebd1<snip>
```

## Double-entry Accounting Contracts
   https://github.com/hypha-dao/accounting-contracts 
``` c++ 
               TABLE transaction_table {
			uint64_t transaction_id;
			uint64_t from;
			uint64_t to;
			uint8_t from_increase;
			asset amount;
			name actor;
			uint64_t timestamp;
			string description;
			vector<string> supporting_urls;

			uint64_t primary_key() const { return transaction_id; }
		};

		// scoped by project_id, table from accounts contract
		TABLE account_table {
			uint64_t account_id;
			uint64_t parent_id;
			uint16_t num_children;
			string account_name;
			string account_subtype;
			asset increase_balance;
			asset decrease_balance;
			symbol account_symbol;

			uint64_t primary_key() const { return account_id; }
			uint64_t by_parent() const { return parent_id; }
		};

```
