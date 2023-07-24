**NOTE**: Before we start, determine first whether you're using an Intel or Silicon chip MacBook.

**For those who has Intel chip, proceed to Step #1:**

**For those who has Silicon chip, proceed to [Configuring M1 Mac to Work with Ruby on Rails](https://github.com/eichebiem/weather-application/wiki/Configuring-M1-Mac-to-Work-with-Ruby-on-Rails) :**

# 1. Download Homebrew

    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2. Download RVM and install Ruby

    \curl -sSL https://get.rvm.io | bash -s stable

 Note: To start using RVM you need to run `source /Users/<user_folder_name>/.rvm/scripts/rvm ` in all your open shell windows, in rare cases you need to reopen all shell windows.

 Install Ruby 2.7.0 (Pazu uses Ruby 2.7.0)

    rvm install 2.7.0

 Set Ruby 2.7.0 as the default version

    rvm --default use 2.7.0

 Install Rails 6.0.3.3

    gem install rails -v '~> 6.0.3.3'

# 3. Download and install MySQL

    brew install mysql

 Install brew services

    brew tap homebrew/services

 Load and start the MySQL service

    brew services start mysql

 **Expected output: `Successfully started mysql (label: homebrew.mxcl.mysql)`**

 Execute the following command to check if MySQL is successfully installed

    mysql -u root

 Now your MySQL is ready.




     * Rule 1:  2210 - 22 (SSH)
     * Rule 2:  3000 - 3000 (Rails Development)
     * Rule 3:  5432 - 5432 (PostgreSQL)

 Note: add additional rules here if you want your project to run on a specific port

     * Rule 4:  3011 - 3011 (Ares)
     * Rule 5:  3010 - 3010 (Gideon)

# 2. Update the system with the latest version of references/packages

     sudo apt update

REMEMBER:

'sudo' means switch user do; same as 'run as admin' on windows)


     sudo apt list --upgradable

REMEMBER:


'--' are often used when parameters are spelled out
'-' are usually for shortcut parameters)


     sudo apt upgrade


# 3. Install SSH server


     sudo apt install openssh-server


# 4. Login through MobaXterm/putty


     ssh -p 2210 username@localhost


# 5. SSH Identity

     ssh-keygen

Generating public/private rsa key pair.

Enter file in which to save the key (/home/yourusername/.ssh/id_rsa): (Press Enter)

Created directory '/home/yourusername/.ssh'.

Enter passphrase (empty for no passphrase): (Press Enter)


REMEMBER:


*  This command produces:

     ~/.ssh/id_rsa (NEVER SHARE THIS FILE TO ANYONE)
     ~/.ssh/id_rsa.pub

*  If you need to look through a file, the quickest way to get all the contents on your screen is 'cat'.

     cat ~/.ssh/id_rsa.pub


### TO-DO:


1. Copy the contents of the id_rsa.pub file.
2. Login to your git.cybersoftbpo.com account.
3. Go to User Settings >> SSH Keys.
4. Paste the contents of the id_rsa.pub file.
5. Click 'Add Key'.



# 6. Install PostgreSQL


     sudo apt install postgresql


# 7. Install Git


     sudo apt install git-core


# 8. Install Ruby

REMEMBER:


NEVER RUN sudo apt install ruby.


### Install the command line program called ruby-install

     sudo apt-get install build-essential libpq-dev libcurl4-openssl-dev openssl libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev libgdbm-dev ncurses-dev automake libtool bison subversion pkg-config libffi-dev nodejs

     wget -O ruby-install-0.6.1.tar.gz https://github.com/postmodern/ruby-install/archive/v0.6.1.tar.gz

     tar -xzvf ruby-install-0.6.1.tar.gz

     cd ruby-install-0.6.1/

     sudo make install

 

     ruby-install ruby 2.4.1

     ruby-install ruby 2.5.0

     

### Install chruby


     wget -O chruby-0.3.9.tar.gz https://github.com/postmodern/chruby/archive/v0.3.9.tar.gz

     tar -xzvf chruby-0.3.9.tar.gz

     cd chruby-0.3.9/

     sudo make install


(copy and paste the 4 lines below)


     echo 'if [ -n "$BASH_VERSION" ] || [ -n "$ZSH_VERSION" ]; then

     source /usr/local/share/chruby/chruby.sh

     source /usr/local/share/chruby/auto.sh

     fi' | sudo tee /etc/profile.d/chruby.sh


# 9. Create a code directory under home

     mkdir ~/code

REMEMBER:

'~' refers to home.



# 10. Create a PostgreSQL Super User

NOTE: If could not connect to database postgres .https://stackoverflow.com/questions/42653690/psql-could-not-connect-to-server-no-such-file-or-directory-5432-error

     sudo service postgresql start

     sudo su -l postgres

NOTE: The current user becomes postgres@ubuntu


     createuser -s yourusername

REMEMBER:


Use the same username you are using in Ubuntu for Postgres to be trusted.


     psql

     postgres=#
(copy & paste the 6 lines below)

     UPDATE pg_database SET datistemplate = FALSE WHERE datname = 'template1';

     DROP DATABASE template1;

     CREATE DATABASE template1 WITH TEMPLATE = template0 ENCODING = 'UNICODE';

     UPDATE pg_database SET datistemplate = TRUE WHERE datname = 'template1';

     \c template1

     VACUUM FREEZE;

     \q

     exit

NOTE: The current user is back to yourusername@ubuntu. Since this username is already trusted by PostgreSQL, the following command will work:


     psql postgres


# 11. Install tmux and zsh

REMEMBER:


tmux is a terminal multiplexer. It lets you switch easily between several programs in one terminal, detach them (they keep running in the background) and reattach them to a different terminal. And do a lot more.
The Z shell (zsh) is a Unix shell that can be used as an interactive login shell and as a powerful command interpreter for shell scripting.



     sudo apt install tmux

     sudo apt install zsh


### Change Shell


     chsh -s /bin/zsh

NOTE: When asked: "--- Type one of the keys in parentheses --- ", type 'q'.

     cd code

     pwd


# 12. Install dotfiles


     git clone git://github.com/innohub/dotfiles.git

     cd dotfiles

     ls -lah

     ./install.sh


# 13. Install Gems

(copy and paste the 4 lines below)

     echo 'if [ -n "$BASH_VERSION" ] || [ -n "$ZSH_VERSION" ]; then

     source /usr/local/share/chruby/chruby.sh

     source /usr/local/share/chruby/auto.sh

     fi' > ~/.zshenv

     exit

(re-login)

     chruby

(this code instals ruby-dev to recognize ruby commands)

     sudo apt-get install ruby-dev

(go to the project directory, assuming you already git cloned a git project) Note: Include `sudo` command for these gems if the code below doesn't work

     gem update --system
     gem install bundler
     gem install rails
     gem install tmuxinator
     bundle install


# 15 Install Imagemagick libraries (optional, install only if it is required on your project)

     sudo apt-get install imagemagick libmagickcore-dev libmagickwand-dev

# 16 Install Tesseract OCR (optional, install only if it is required on your project)

     sudo apt install tesseract-ocr

