### 1. I'm on Linux and see a _ENOSPC_ error when running the client with Gulp
There's a known issue with Gulp watch that is discussed in [this Stack Overflow post](http://stackoverflow.com/questions/16748737/grunt-watch-error-waiting-fatal-error-watch-enospc)

If you run the following command it should resolve this issue:

`echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p`

### 2. I'm on Mac and see _pg_config executable not found_ when pip installing requirements.txt
Unfortunately, on Mac, the latest [psycopg](http://initd.org/psycopg/) release requires postgresql to be intalled locally to build, as described in [this Stack Overflow post](http://stackoverflow.com/questions/33866695/install-psycopg2-on-mac-osx-10-9-5-pg-config-pip)

Easiest way to resolve to to install postgres with [Homebrew](https://brew.sh/)

`brew install postgresql`
