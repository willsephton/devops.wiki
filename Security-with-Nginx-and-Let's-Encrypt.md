[Home](https://github.com/willsephton/devops/wiki)

Authors:
* Iona Pitt

# What is Nginx?

Nginx (pronounced 'engine x') is an open source application that can be used for:
 - Serving HTTP pages
 - As a proxy server
 - As a reverse proxy server
 - Filtering emails

# What is Let's Encrypt?

Let's Encrypt is a Certificate Authority which uses ACME protocol to create a HTTPS server and obtain security certificates automatically using Certbot.

We have attempted to use these technologies to obtain a free security certificate for a secure connection to the web application.

# User Guide
Unfortunately, we were not able to configure Nginx and Certbot within the allotted time. This was due to major issues with Docker Compose and the virtual machine.

## Our Intention
Our intention was to configure Nginx as a reverse proxy, in a similar fashion to [Craig Gallen](https://github.com/gallenc/letsencrypt-docker-compose/tree/com619-1) and [Eugene Khyst](https://github.com/eugene-khyst/letsencrypt-docker-compose). This would have been done by configuring a `cli.sh` script to obtain the security certificate from Let's Encrypt, then using Docker Compose to host Nginx, Certbot and Cron in Docker containers on the virtual machine.

Below is the correct output setup of the `cli.sh` script demonstrated by Eugene Khyst:

![CLI script screenshot](https://github.com/willsephton/devops/assets/119513502/cee651f7-ee11-4f07-aaf7-03692c0982fe)

The output of the script would have been `config.json` and `nginx.conf` files holding the configuration of the security certificates, alongside other Nginx and server templates. The security certificates would have been A+ SSL rating automatically.

Following this, one the security certificate had been obtained, our next step was to build the Nginx, Certbot and Cron Docker containers using `./cli.sh -f docker-compose-deploy.yml up`. This would look at our `docker-compose-deploy.yml` file where our container configuration would be. The Cron stack relies on the Certbot container being healthy, which in turn relies on Nginx, which relies on our web application container. Once the containers were running successfully, similar to the below images, we would have been able to see Nginx's output to ports 80 and 443.

![Running containers](https://github.com/willsephton/devops/assets/119513502/c72108f4-3ead-441e-ba3a-02a4fc7ceb6b)

![Welcome to Nginx](https://github.com/willsephton/devops/assets/119513502/8aa18ef5-4e42-4ca2-a151-5e86039f2d7e)

Next, our plan was to be able to renew the security certificates after they expired, also using the `./cli.sh config` command and instead selecting the `Manually renew all Let's Encrypt certificates (force renewal)` option. 

Lastly, we wanted to configure Nginx statistics and remote monitoring (`nginx_status`). This would have been a quick task, however without the rest of Nginx working, it would have yielded no results.

## The Docker Compose Issue

We had two major issues that we were not able to fix. These issues did not initially impact each other, but would have had an effect later. On top of this, we had one major issue that we were able to fix, but it took many weeks.

### Issue 1 (FIXED): Docker Compose Linux versioning
While we managed to eventually fix this issue, it took many weeks and was mostly out of our control. We were not able to use our `docker-compose-deploy.yml` file as it contained newer Docker Compose syntax, requiring v2, and it was not available on our VM. We initially tried changing and removing the syntax, but the file would not work as intended.

Every attempt made to upgrade Docker Compose from v1.25.0 to v2.20.0 was met with failure. The VM regarded v1.25.0 as the most recent patch, and we were not sure why. One month later, a compatibility patch was released that allowed us to upgrade. We did this by removing the whole Docker Engine and reinstalling everything. We had already tried this approach in the past, but it finally worked due to the newly released patch.

### Issue 2: The web application's container was unhealthy
It is not clear why, but our `healthcheck` for our web application's Docker container was failing and exiting due to being unhealthy. This was only on the branch where Nginx configuration and setup was taking place, and did not affect the Master branch. The difficulty with this particular issue is that there are multiple different reasons, all unrelated, which can cause it. We spent a large amount of time researching all the causes of the issue and testing different solutions - such as investigating the possible use of clashing ports or including a `start_period` configuration for the web application before applying the `healthcheck` - but unfortunately due to time constraints we were unable to continue. All other containers however built successfully.

![Issue 2](https://github.com/willsephton/devops/assets/119513502/fd254a21-3983-441b-860c-c27f76607a79)

### Issue 3: The config file could not find our front end
Despite changing the content of the `cli.sh` script to look for our web application, it continued to default to Eugene Khyst's JavaScript app. This threw an obvious error because we were not using a JavaScript front end, but it was very difficult to see why it was calling Eugene's application despite the directory stating the location of our Java app. In the end, we were not able to fix this due to time constraints, especially after the amount of time fixing Issue 1 had taken.

![Issue 3 Code 1](https://github.com/willsephton/devops/assets/119513502/eb692491-9451-44e6-aee5-33e774fdecf9)

![Issue 3 Code 2](https://github.com/willsephton/devops/assets/119513502/576dd72a-0518-4069-ad06-bda1f599a23c)

The above screenshots show the command run by running the script, and the `webapp` container due to be built as a result. There is no mention in either of those files of Eugene Khyst's front end, meaning it was called from somewhere else.

We have used this as an opportunity to learn, especially different methods of troubleshooting.

# Updates to Page

1. Iona Pitt created the page - 29/11/2023
2. Iona Pitt added definitions for Nginx and Let's Encrypt - 03/12/2023
3. Iona Pitt added the page content, including details of the Docker Compose and VM issue and our original vision of what we wanted to use Nginx for - 15/12/2023