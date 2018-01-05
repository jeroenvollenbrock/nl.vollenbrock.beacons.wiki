## Installation steps
1. Install raspbian (lite) on your pi [Raspberry pi installation guide](https://www.raspberrypi.org/help/quick-start-guide/2/)
2. Optionally enable ssh access by creating an `ssh` file in the /boot partition of the pi.
3. Connect to your pi by either ssh or through the keyboard. The default login is pi:raspberry.
4. Install NodeJS 8.0 or higher, either via nodesource or via the tarball.
5. Install bleacon proxy by running `sudo npm install --unsafe-perm -g bleacon-proxy`
6. Test the setup by running `sudo bleacon-proxy` and running the bleacon pairing wizard.
7. Auto start the proxy by adding `/usr/local/bin/bleacon-proxy &` to /etc/rc.local.
8. Restart the pi to test if everything still works

### 3A: Installing NodeJS via nodesource
The following does not work on armv6l pi's such as the Pi Zero or the first generation models.
```bash
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### 3B: Installing NodeJS via tarball
```
wget https://nodejs.org/dist/v8.9.4/node-v8.9.4-linux-$(uname -m).tar.gz
sudo tar xzvf node-v8.9.4-linux-$(uname -m).tar.gz --strip=1 -C /usr/local/
```

### 7: Auto-starting the proxy
run `nano /etc/rc.local`
enter the following line, right before `exit 0`:
```
/usr/local/bin/bleacon-proxy &
```
Then press ctrl+x, press y and press enter