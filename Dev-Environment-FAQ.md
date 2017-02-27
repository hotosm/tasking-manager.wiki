### I'm on Linux and see a **ENOSPC** error when running the client with Gulp
There's a known issue with Gulp watch that is discussed in [this Stack Overflow post](http://stackoverflow.com/questions/16748737/grunt-watch-error-waiting-fatal-error-watch-enospc)

If you run the following command it should resolve this issue:

`echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p`
