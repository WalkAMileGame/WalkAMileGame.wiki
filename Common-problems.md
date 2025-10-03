# Common problems
When you run into issues, consult this page for potential quick fixes.

### The basics
- Make sure you have the latest version of main, achieved by running `git pull`
- Run `git branch` to check which branch you are currently in.
- For linux, `sudo apt-get install && sudo apt-get update` Will resolve some dependency issues.

### Env
- You must have `.env` file in your root directory! If you don't have it, create one, and place the secret MongoDB uri inside.

### Openshift
- If you try to connect to an oc deployment or pod, and your terminal tells you that the port is already in use, run `lsof -i :<port number>` to find out the process id of the service using your port, and kill it via: `kill <process id>`

### Additional notes
- Your local environment may make different assumptions than your `Dockerfile`. A command that naively works in the terminal might not work in Docker, because docker cannot make the same assumptions as your environment
