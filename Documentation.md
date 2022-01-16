# Getting Started ([WaybackMachine](https://web.archive.org/web/20201008212443/https://nodequery.com/help/getting-started))

In order to use our services you are required to [sign up](https://nodequery.com/signup) for an account first. As soon as you've activated and logged into your account, go to `New Server`, enter a descriptive name or the FQDN and proceed.

## Automatic agent installation

As soon as you've successfully added your server you will be presented with an installation command for your server. Each created server comes with an access key and secret which are required to install and run the agent on your server.

In case the script cannot be retrieved from our [GitHub Repository](https://github.com/nodequery/nq-agent) due to an SSL error, please add following parameter to the `wget` command.

```bash
wget --no-check-certificate
```

## Waiting for initial data

As soon as you've successfully installed the agent script on your server it shouldn't take longer than 3 minutes for the first data set to be sent to our system.

# Manual Installation ([WaybackMachine](https://web.archive.org/web/20201025111026/https://nodequery.com/help/manual-installation))

If the automatic installation should fail you can try to follow our manual installation guide. Please remember to save your `access token` before you proceed.

## Create agent directory

```bash
mkdir -p /etc/nodequery
```

## Download the agent script

```bash
wget -nv -o /dev/stdout -O /etc/nodequery/nq-agent.sh --no-check-certificate https://raw.github.com/nodequery/nq-agent/master/nq-agent.sh
```

## Add your access token

Create following file and paste your server access token into.

```bash
nano /etc/nodequery/nq-auth.log
```

## Create the required user

```bash
useradd nodequery -r -d /etc/nodequery -s /bin/false
```

## Assign permissions to the agent directory

```bash
chown -R nodequery:nodequery /etc/nodequery && chmod -R 700 /etc/nodequery
```

## Fix ping permissions

This step is only required for `cPanel` users and should be optional for all other systems.

```bash
chmod +s `type -p ping`
```

## Add the cron entry for the user nodequery

The monitoring agent is executed every 3 minutes via a simple cron entry. Edit the cron table for the user nodequery with the following command.

```bash
crontab -u nodequery -e
```

## Paste the following into your cron file and save it.

```bash
*/3 * * * * bash /etc/nodequery/nq-agent.sh > /etc/nodequery/nq-cron.log
```

Make sure your cron process is running and reload the tables if required. Your server should send data within 3 minutes after finishing the installation.

# Remove Agent ([WaybackMachine](https://web.archive.org/web/20201025113108/https://nodequery.com/help/remove-agent))

As soon as you delete a server from our interface, following command will be shown to remove the monitoring agent and any related data as well as user accounts from your system. Simply execute it as `root` on the server you don't want to monitor anymore.

```bash
rm -R /etc/nodequery && (crontab -u nodequery -l | grep -v "/etc/nodequery/nq-agent.sh") | crontab -u nodequery - && userdel nodequery
```

## Verifying Removal

To verify that everything was removed successfully, simply check if the directory `/etc/nodequery` and its owner account `nodequery` do not exist on your system anymore. If you are using an older version of the monitoring script, you might have to remove the cron entry with the user `root` instead of removing the account `nodequery`.

# Agent Details ([WaybackMachine](https://web.archive.org/web/20201025114624/https://nodequery.com/help/agent-details))

The NodeQuery agent collects selected linux server data and sends them to our monitoring system for further processing. All data being collected are listed below.

The agent is completely open source and can be viewed at our [GitHub Repository](https://github.com/nodequery/nq-agent).

## Requirements

Most major distributions should already include following requirements. Feel free to contact us for support should you have problems installing the agent on your server.

   - coreutils
   - crontab
   - wget
   - ip

## Tested Distributions (x64)

   - CentOS 7
   - CentOS 6 (6.0, 6.5)
   - CentOS 5 (5.1, 5.8)
   - Ubuntu 14.04 LTS
   - Ubuntu 12.04 LTS
   - Ubuntu 10.04 LTS
   - Debian 7 (7.0, 7.5)
   - Debian 6
   - Arch Linux (2013.05, 2014.04)
   - Gentoo (2013.11)
   - Slackware (14.1)
   - Fedora 20

## Monitored Data

   - Agent version
   - System uptime
   - Session count
   - Process count
   - Process array
   - File handle count
   - File handle limit
   - OS kernel
   - OS name
   - OS architecture
   - CPU identifier
   - CPU cores
   - CPU frequency
   - RAM total
   - RAM usage
   - SWAP total
   - SWAP usage
   - Disk array
   - Disk total
   - Disk usage
   - Connection count
   - NIC identifier
   - IPv4 address
   - IPv6 address
   - RX since boot
   - TX since boot
   - RX currently
   - TX currently
   - System load
   - CPU load
   - IO load
   - Ping Europe
   - Ping USA
   - Ping Asia

## Legal

Copyrights (c) 2014 https://nodequery.com (NodeQuery)

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NON-INFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

# Developer API ([WaybackMachine](https://web.archive.org/web/20210509135835/https://nodequery.com/help/developer-api))

# Frequently Asked Questions ([WaybackMachine](https://web.archive.org/web/20210121122326/https://nodequery.com/help/faqs))



