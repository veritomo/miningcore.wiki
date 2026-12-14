Miningcore requires coin daemons (and wallet RPC services where applicable) to be synced and reachable via RPC when the pool runs. Replace placeholders in `<>` brackets with your own values and always use strong RPC credentials.

For the complete list of supported coins and templates, see [`src/Miningcore/coins.json`](https://github.com/veritomo/miningcore/blob/master/src/Miningcore/coins.json).

## Table of Contents
* [Bitcoin (BTC)](#bitcoin)
* [Litecoin (LTC)](#litecoin)
* [Dash (DASH)](#dash)
* [Zcash (ZEC)](#zcash)
* [Monero (XMR)](#monero)
* [Ethereum-Family PoW (ETHW / Callisto)](#ethereum-pow)
* [Ergo (ERG)](#ergo)

---

<a id="bitcoin"></a>
### Bitcoin

```console
$ bitcoind -server -datadir=<data-folder-path> -rpcuser=<username> -rpcpassword=<password> -port=8333 -rpcport=8332 -rpcbind=127.0.0.1 -zmqpubhashblock=tcp://127.0.0.1:15101
```

* Omit `-zmqpubhashblock` if you rely solely on `blockRefreshInterval` polling instead of `zmqBlockNotifySocket`.
* Avoid `-rpcbind=0.0.0.0` unless you restrict `-rpcallowip` and firewall the RPC port.

---

<a id="litecoin"></a>
### Litecoin

```console
$ litecoind -server -datadir=<data-folder-path> -rpcuser=<username> -rpcpassword=<password> -port=9333 -rpcport=9332 -rpcbind=127.0.0.1 -zmqpubhashblock=tcp://127.0.0.1:15102
```

---

<a id="dash"></a>
### Dash

```console
$ dashd -server -datadir=<data-folder-path> -rpcuser=<username> -rpcpassword=<password> -port=9999 -rpcport=9998 -rpcbind=127.0.0.1 -zmqpubhashblock=tcp://127.0.0.1:3000
```

See [`examples/dash_pool_no_polling.json`](https://github.com/veritomo/miningcore/blob/master/examples/dash_pool_no_polling.json) for an example configuration using `zmqBlockNotifySocket` without polling.

---

<a id="zcash"></a>
### Zcash

```console
$ zcashd -server -datadir=<data-folder-path> -rpcuser=<username> -rpcpassword=<password> -port=8233 -rpcport=8232 -rpcbind=127.0.0.1
```

* The first configured `zcashd` daemon must control the private keys for both the transparent pool address (`address`) and the shielded `z-address` configured in your pool config.

---

<a id="monero"></a>
### Monero

Miningcore requires both `monerod` and `monero-wallet-rpc` (configured in `daemons[]` with `"category": "wallet"` on the wallet RPC entry; see [`examples/monero_pool.json`](https://github.com/veritomo/miningcore/blob/master/examples/monero_pool.json)):

```console
$ monerod --data-dir <data-folder-path> --non-interactive --rpc-bind-ip 127.0.0.1 --rpc-bind-port 18081 --p2p-bind-ip 0.0.0.0 --p2p-bind-port 18080
```

```console
$ monero-wallet-rpc --daemon-address 127.0.0.1:18081 --wallet-file <wallet-file-path> --password <wallet-password> --rpc-bind-ip 127.0.0.1 --rpc-bind-port 18082 --disable-rpc-login --log-level 1
```

> **Security note:** Because `monero-wallet-rpc` uses HTTP Digest authentication (unsupported by Miningcore), `--disable-rpc-login` is required—bind it strictly to `127.0.0.1` or place it behind an authenticated reverse proxy.

---

<a id="ethereum-pow"></a>
### Ethereum-Family PoW (ETHW / Callisto)

> Ethereum mainnet moved to Proof-of-Stake in 2022, and legacy Parity/OpenEthereum clients are deprecated. PoW Ethereum-family coins defined in `coins.json` (such as `ethereum-pow`, `callisto`, `etherone`, and `pinkchain`) use a PoW Geth-compatible client:

```console
$ geth --cache 1024 --http --http.addr 127.0.0.1 --http.port 8545 --http.api eth,net,web3,personal --ws --ws.addr 127.0.0.1 --ws.port 8546 --ws.api eth,net,web3 --miner.etherbase <your-wallet-address>
```

---

<a id="ergo"></a>
### Ergo

Run the Ergo reference node with its REST API enabled and unlocked wallet, then pass the cleartext node API key as `apiKey` in the `daemons[]` entry in `config.json`.
