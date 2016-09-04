1. Check and retrieve your local ip4:
  - Windows : run `cmd` insert command `ipconfig`
  - Linux : run `terminal` insert command `ifconfig`

2. You need to follow the installation instructions [here](https://github.com/rastapasta/pokemon-go-xposed#how-to-use-it). Afterwards, set the endpoint to your ip4 (step 1) with port 3000.

3. Your mobile has to be in the same network as the server instance is running.

4. Edit `cfg.js`'s `LOCAL_IP` to `LANIP` from `step 1`

5. Done