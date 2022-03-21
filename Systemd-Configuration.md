# How to run this as a systemd daemon

The description  assumes you installed cc-backend to `/opt/monitoring/cc-backend`. If you have a nother root path make sure to replace all paths that begin with `/opt/monitoring/cc-backend` in the `clustercockpit.service` file!

The `config.json` can have the optional fields *user* and *group*. If provided, the application will call [setuid](https://man7.org/linux/man-pages/man2/setuid.2.html) and [setgid](https://man7.org/linux/man-pages/man2/setgid.2.html) after having read the config file and having bound to a TCP port (so that it can take a privileged port), but before it starts accepting any connections. This is good for security, but means that the directories `frontend/public`, `var/` and `templates/` must be readable by that user and `var/` writable as well (All paths relative to the repos root). The `.env` and `config.json` files might contain secrets and should not be readable by that user. If those files are changed, the server has to be restarted.

```sh
# 1.: Clone this repository to /opt/monitoring
cd /opt/monitoring
git clone git@github.com:ClusterCockpit/cc-backend.git

# 2.: Install all dependencies and build everything
cd cc-backend
go get && go build && (cd ./frontend && yarn install && yarn build)

# 3.: Modify [this](/files/config.json) `./config.json` file to your liking and put it in the repo root
vim ./config.json # do your thing...

# 4.: Copy this systemd service unit file (Adopt paths and options if required)
sudo cp clustercockpit.service /etc/systemd/system/clustercockpit.service

# 5.: Enable and start the server
sudo systemctl enable clustercockpit.service # optional (if done, (re-)starts automatically)
sudo systemctl start clustercockpit.service

# Check whats going on:
sudo journalctl -u clustercockpit.service
```
