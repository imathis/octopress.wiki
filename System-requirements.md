Before you can begin writing posts for your brand new Octopress blog, you'll need to ensure that your system has the appropriate packages installed.

For all systems, ensure that you have a recent version of Ruby installed (ideally this should be 1.9.3 or above, as this is what is mandated in the `.rvmrc` and `.rbenv-version` files.) You may want to consider using a tool like [rbenv](https://github.com/sstephenson/rbenv) or [rvm](https://rvm.io) to manage your installed rubies---this will be more convenient and will likely result in quicker updates than waiting for your distribution's maintainers to push new versions to their repositories.

## Ubuntu

```bash
sudo apt-get install ruby-dev 
```

## Fedora/CentOS

```bash
sudo yum install ruby-devel
```

## OS X

OS X ships with an outdated version of Ruby (as of [Mountain Lion it is 1.8.7](http://stackoverflow.com/questions/11866372/default-ruby-version-on-osx-mountain-lion-still-1-8-x-or-1-9-x)) so you will need to install a newer version.

A tool like rbenv or rvm will almost certainly make your life easier in this regard. It will determine and manage the necessary Ruby versions automatically.