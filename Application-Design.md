This page details the design related aspects for the given given project.


### Feature Requirements ###

* Accept a List of Ethereum Wallet Addresses, and generate CSV files for Historical Transactions based on the following categories:
  - Normal (External) Transactions
  - Internal Transactions
  - ERC20 Token transfers
  - ERC721 Token transfers
  - ERC1155 Token Transfers

* Support Fetching of Large amounts of Transaction Data from external API, as certain wallet addresses may have many transactions.  

* Support Retrials in case of API Failures.

* Support parallel fetching of transactions to reduce script runtime, as the external source provides different APIs per transaction type.

* Ensure Fault Tolerance and Isolation of Failures: Fetch/Write Failures of one transaction type should not bring down the whole script.


### Design Considerations for Future Enhancements ###

- Add more clients to Fetch the Blockchain data from other sources like blockchain.com; additionally, we should also be able to fallback to another data source in case of failures (fault tolerance).

- The Fetch Data and the Export to File functionality should be decoupled; These functions could later be deployed as separate services.


### Package Structure ###

```
└── org
    └── cointracker
        └── transaction
            ├── client
            │   ├── EthClientFactory.java
            │   ├── EthClient.java
            │   ├── etherscan
            │   │   ├── api
            │   │   │   ├── Converter.java
            │   │   │   ├── EtherscanAPIResponse.java
            │   │   │   └── TxnResponse.java
            │   │   ├── APIException.java
            │   │   ├── ERC1155TransactionsClient.java
            │   │   ├── ERC20TransactionsClient.java
            │   │   ├── ERC721TransactionsClient.java
            │   │   ├── EtherscanClient.java
            │   │   ├── InternalTransactionsClient.java
            │   │   └── NormalTransactionsClient.java
            │   └── TransactionsRequest.java
            ├── fetch
            │   └── TransactionsFetcher.java
            ├── Main.java
            ├── model
            │   ├── EthERC1155Transaction.java
            │   ├── EthERC20Transaction.java
            │   ├── EthERC721Transaction.java
            │   ├── EthInternalTransaction.java
            │   ├── EthNormalTransaction.java
            │   ├── EthTokenTransaction.java
            │   ├── EthTransaction.java
            │   └── TransactionType.java
            ├── task
            │   ├── AllTransactionsWriterTask.java
            │   └── Runner.java
            └── writer
                ├── AbstractCsvFileWriter.java
                ├── CsvFileWriterFactory.java
                ├── CsvFileWriter.java
                ├── EthInternalTransactionCsvWriter.java
                ├── EthNormalTransactionCsvWriter.java
                ├── EthTokenTransactionCsvWriter.java
                └── WriteException.java
```


### Test Cases ###

* Functional Tests
  - Test the Client package
  - Test Retrials in case of API Failures

* Non Functional Tests
  - Test time taken to fetch write transactions for Large Addresses
  


