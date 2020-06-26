# at start up the logs should look like this

1. startup: `make up`
2. logs : `make logs`

```
Attaching to populationstrend_sbt_1, jekyll
jekyll    | Configuration file: /srv/jekyll/_config.yml
jekyll    |             Source: /srv/jekyll
jekyll    |        Destination: /srv/jekyll/_site
jekyll    |  Incremental build: enabled
jekyll    |       Generating... 
jekyll    |                     done in 0.389 seconds.
jekyll    |  Auto-regeneration: enabled for '/srv/jekyll'
sbt_1     | /docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
sbt_1     | /docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
sbt_1     | /docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
sbt_1     | 10-listen-on-ipv6-by-default.sh: Getting the checksum of /etc/nginx/conf.d/default.conf
sbt_1     | 10-listen-on-ipv6-by-default.sh: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
sbt_1     | /docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
sbt_1     | /docker-entrypoint.sh: Configuration complete; ready for start up
```


# The src/Gemfile and the src/Gemfile.lock

## The Gemfile should look like this
```
source 'https://rubygems.org'
gem 'kramdown'
gem 'jekyll'
gem 'rouge'
```

## the ffi-1.9.10 Error 
if you get the ffi-1.9.10 then remove the file 'src/Gemfile.lock' and restart the service.

1. check the logs
2. error -> `jekyll    | Bundler::GemNotFound: Could not find ffi-1.9.10 in any of the sources` 
3. remove src/Gemfile.lock
3. make down
4. make up

# src-files stored at archive.org (not been pushed yet)

1. fetch : wget https://archive.org/download/src-2020.06.25/src-2020.06.25.zip 
2. unzip src-2020.06.25.zip
3. restart service  : make down and make up
