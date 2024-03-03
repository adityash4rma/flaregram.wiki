# Setup

_Follow the steps to setup Flaregram on your environment:_

## Setup:
1. Clone the repo locally and changing into directory with:
```bash 
git clone https://github.com/adityash4rma/flaregram.git
cd flaregram
```

2. Renaming `wrangler_sample.toml` to `wrangler.toml`:
Use any file explorer or cmd/bash/powershell to rename, here am using powershell - 
```shell
Rename-Item .\wrangler_sample.toml .\wrangler.toml
```  

### Adding Environment Variables:
1. `BOT_TOKEN`
> It is the Bot Token of your Telegram Bot, can be obtained from @botfather (on telegram), [How to Get BOT_TOKEN](https://medium.com/geekculture/generate-telegram-token-for-bot-api-d26faf9bf064)

2. `WEBHOOK_URL`
> The 


## Installations:

1. Install all the packages in `package.json` in the flaregram directory by:
```bash
npm install
```
   
That's it! Move on to the next step!