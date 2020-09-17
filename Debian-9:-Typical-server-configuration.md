SemiStatic is tested on Debian 9 Linux. Install Debian 9, minimal installation. The main drawback of this configuration is that Debian 9 installs Nginx version 1.10 which is relatively old and does not support the latest features such as TLSv1.3. 

### Localisation
We assume that this will be an "English" application, this does not mean that the Rails and SemiStatic engine cannot be tailored to other languages or locales, but some tools and libraries may not install directly unless the system is in "English".
Some Debian 9 releases may not have the locales set correctly so we must must check and configure the locales with this command:

    # dpkg-reconfigure locales

Choose en_US.UTF-8 as the standard language. It is very important that this is done as the installation of some later software may fail without warning unless the correct locale is set.

To make sure the the new locale is being used export it with:

    # export LC_ALL=en_US.UTF-8

The same command should be set in the .profile. So change directory to your home with cd and add change .profile by running the following:

    # cd
    # echo 'export LC_ALL=en_US.UTF-8' >> .profile

We also have to be sure that this is the default locale for packages that we install later, especially Postgres 9.4, so do this:

    # echo 'LANGUAGE="en_US.UTF-8"' >> /etc/default/locale
    # echo 'LANG="en_US.UTF-8"' >> /etc/default/locale
    # echo 'LC_ALL="en_US.UTF-8"' >> /etc/default/locale

### Create a user account for the application

The application will not run as a privileged user so we need to create a normal user. We will call our user 'bl'. So issue the following commands:

    # adduser bl

While not required for the application itself, it is useful to have the 'sudo' package available for the next configuration steps and also in case of system integration at some future point. Make sure the sudo package is installed with:

    # apt-get install sudo

Now we can use visudo to give sudo privileges:

    # visudo

We will now need to add a line to give sudo priviledges to the user we choose above, in this case 'bl'. So edit the file so that it contains the following:

    # User privilege specification
    root    ALL=(ALL:ALL) ALL
    bl    ALL=(ALL) ALL

At this point we can exit the super-user mode and continue as our standard user 'bl'. So log out of the system and sign-in as 'bl'.

    # exit

Once we have logged back in as 'bl' we may find that the locale is still not correctly set for this account. So just as for the super user account we need to export the locale:

    # export LC_ALL=en_US.UTF-8

And then we need to edit the .profile for 'bl' so that the locale is always correctly exported. Edit the .profile and add this line:

    export LC_ALL=en_US.UTF-8

To be sure that this is working correctly you should log out yet once more and log back in again. After logging back in you can do the to check that the locale is correctly set:

    # echo $LC_ALL
    en_US.UTF-8

### Install Ruby

Generally the debian Ruby versions will be well behind the latest, so we will compile our ruby from a later source. To compile from source we first need the C compiler, the `make` tool and some essential libraries:

    # sudo apt-get install build-essential libpcre3 libpcre3-dev libssl-dev libyaml-0-2 libyaml-dev zlib1g-dev libgdbm-dev libncurses5-dev
    # sudo apt-get -y install gcc
    # sudo apt-get install make

For later bug fixing we may need to use the ruby 'byebug' gem support. This requires that 'readline' is installed before installing the ruby, so do this:

    # sudo apt-get install libreadline-dev

We are going to install Ruby 2.7.1, but you can use a similar procedure to the one described below to download a later version, the ruby source packages are listed at https://www.ruby-lang.org/en/downloads/

    # wget https://cache.ruby-lang.org/pub/ruby/2.7/ruby-2.7.1.tar.gz

Now unpack the souce with:

    # tar -zxvf ruby-2.7.1.tar.gz

Now change directory to the ruby source and build the ruby:

    # cd ruby-2.7.1
    # ./configure
    # make
    # sudo make install

Ruby will now have been installed, you can check the location of the installation like this:

    # type ruby
    ruby is /usr/local/bin/ruby

### Other tools

The Gemfile will use Git for source code management, so make sure git is installed:

    # sudo apt-get install git

We also do some image processing so we need to install imagemagick:

    # sudo apt-get install imagemagick

To unzip the application we may need to install the zip command and libaries:

    # sudo apt-get install zip

We need the Bundler to manage ruby gems and other task, so make sure that is ready:

    # sudo gem install bundler

### PostgreSQL Database

Now install the PostgreSQL 9.6 database. This is a relatively old version of Postgres, but it is stable, sufficient and has been tested with the Ruby libraries (gems) that we use in SemiStatic and Rails 5. In addition PostrgeSQL 9.6 is that latest version available in the Debian 9 repository and installing it avoids any conflict and compilation issues. Should the Debian 9 Postgres version change, you will then have to change the following commands to replace '9.6' with whatever is the latest repository version:

    # sudo apt-get install postgresql-9.6

At time of writing this will install Postgres 9.6. You also need the Postgres dev environment. You may need to taylor your command to install this, but for Postgres 9.6 it will be:

    # sudo apt-get install postgresql-server-dev-9.6

We need to give the 'bl' user (or what ever system user name you choose above) access to the Postgres Server, so change user to 'postgres':

    # sudo su - postgres

Now add the 'bl' user to the Postgres Server with:

    # createuser bl

The general Postgres Server installation is now complete. So exit the postgres user:

    # exit

### Install nGinx and Passenger

Install the nGinx web server:

    # sudo apt-get install nginx

Currently the best way to install is to use the software manager provided by Phsion here: 
https://www.phusionpassenger.com/docs/tutorials/deploy_to_production/installations/oss/ownserver/ruby/nginx/

You can now add Rails and your application in the usually manner.