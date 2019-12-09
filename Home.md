# Stages
### Dev Test (Testnet)
[https://test.chainsfer.io](https://test.chainsfer.io)

### staging (Testnet)
[https://testnet.chainsfer.io](https://testnet.chainsfer.io)

### prod (Mainnet)
[https://chainsfer.io](https://chainsfer.io)

# Run locally

## Start ngrokFree
```
wget https://raw.githubusercontent.com/timothywangdev/devEnv/master/ngrokFree.sh
chmod +x ./ngrokFree.sh
```

Start ngrokFree
```sh
./ngrokFree.sh [your name]

# example
#./ngrokFree.sh tim
# this will start tunneling to https://tim.serveo.ventureum.io
```

## Install dependencies
```
npm i
```

## Setup .env
See .env page for details
The default .env file should be sufficient for testing

## Start a local server
```
npm start
```

## Open ngrokFree **https** url to test 
