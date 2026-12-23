# Setup Netflow with softflowd
[softflowd](https://code.google.com/archive/p/softflowd/) listens promiscuously via a network interface and is used to tracks network flows.<br>

```
sudo add-apt-repository universe
sudo apt update
sudo apt install softflowd
```
After the package is installed, configure the two parameters in the configuration file.<br>
Get the network card address:
```
ifconfig
```
Edit the configuration file:
```
sudo nano /etc/softflowd/default.conf
```
Update the configuration as follow using the correct interface (i.e. in this case ens3):<br>
interface='ens3' <br>
Add the following to the options<br>
```
options="-v 9 -P udp -n 127.0.0.1:2055 -c /var/run/softflowd.ctl"
```
Last step is to enable and start the service<br>
```
sudo systemctl enable softflowd
sudo systemctl start softflow
sudo systemctl status softflowd
```
The data should now be showing up in DShield SIEM.<br>
