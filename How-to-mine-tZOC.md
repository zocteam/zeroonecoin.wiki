# How to mine tZOC on 01coin testnet
1. download [cpuminer-neocrypt](https://github.com/ghostlander/cpuminer-neoscrypt/releases)
2. edit a bat file with your test wallet tZocAddress, ex:
```
minerd -t 1 -a neoscrypt -o stratum+tcp://testpool.01coin.io:4233/ --userpass=nEpJAoLtHDp4XnBFdee2swwc3FVC1rkBzR:tZOC
pause
```
3. run the cpuminer-neocrypt/bat file
4. goto pool statistics/[wallet](http://testpool.01coin.io/?address=) to track/monitor your tZOC mining progress