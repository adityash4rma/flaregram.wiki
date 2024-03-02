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
    
   OR commmand prompt/cmd -
   ```shell
   ren "wrangler_sample.toml" "wrangler.toml"
   ```

## Installations:

   1. Install all the packages in `package.json` in the flaregram directory by:
   ```bash
   npm install
   ```
   
That's it! Move on to the next step!