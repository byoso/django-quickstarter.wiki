# Deployment on a DigitalOcean droplet (same with aws or any other)

Be sure you have registered an ssh public key in your account

### Droplet
- create a new droplet
- choose docker on ubuntu as a docker image for starting
- choose whatever plan is needed
- create the droplet

### Create a non-root user

- connect with SSH:
`ssh root@IP_OF_THE_DROPLET`
- then:
```
adduser <username>
# then fill the answered fields
usermod -aG docker <username>
usermod -aG sudo <username>
cp -r /root/.ssh /home/<username>/.ssh
cd /home/<username>
chown -R <username>:<username> .
exit
```
Now you should be able to connect with: `ssh <username>@IP_OF_THE_DROPLET`,
do it.

### Allow the server to connect to your github

You will need new ssh keys to connect to github from this server
```
cd /home/<username>
ssh-keygen -t ed25519 -C <email_used_for_your_github_account@example.com>
cat .ssh/id_ed25519.pub

# some output...
```
Copy this output and add it in your github account as a new ssh key.
 Now the server is allowed to access github to clone (SSH) your repos.

```
cd /home/<username>
git clone git@github.com:<your/project>.git
cd <project>

nano .env
# modify the settings, change the passwords, etc... Save and exit nano

sudo apt install docker-compose   # only if not already installed

# then run the server
docker-compose up -d

# then get the ssl certificate
docker-compose run --rm certbot /opt/certify-init.sh
docker-compose down

# then run the server again for good
docker-compose up -d

# once it is up, you can check in your browser at the
# site's adress, it works ! (not IP, it wont be https)
```

Done ! Your site is online ! Congratz !


## SSL Certificate renewal

### Manually

Connect to the server with ssh, then within the root directory of the project:
```
docker-compose run --rm certbot sh -c "certbot renew"
```
### Automaticly with a crontab

Connect to the server with ssh.

Edit "renew_certificate_cron.sh" to change the directories names to your own structure.

Make sure that "renew_certificate_cron.sh" is executable
```
chmod +x renew_certificate_cron.sh
```

Open a crontab
```
crontab -e
```
then use the follwoing code, with of course the real directories names
```
0 0 * * 6 bash /home/user/project_/renew_certificate_cron.sh
```
That's it :)
