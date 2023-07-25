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

 **NOTE**: When encountered 'Service mysql is already started, use `brew services restart mysql ` to restart.'

 **Expected output**: `Successfully started mysql (label: homebrew.mxcl.mysql)`

 Execute the following command to check if MySQL is successfully installed

    mysql -u root

 Now your MySQL is ready.

# 4. Install Git

  **NOTE**: Type the following, replacing <your email address> with the email address that is linked to your Github account

    ssh-keygen -t rsa -C "<your email address>"

 Next, you will be prompted to enter a directory to save the key. I simply press Enter to accept the default location, which is a .ssh folder in the home directory. In other words, you will be able to locate the key in `~/.ssh/id_rsa`

 REMEMBER:

 '~' refers to home.

 You will then be prompted to choose a passphrase. I prefer not to have a passphrase; so just press Enter and Enter again to confirm the empty passphrase.

 Navigate into the .ssh subdirectory

    cd ~/.ssh

 and then

    ls

 **NOTES**: You should find `id_rsa` and `id_rsa.pub` in the list of contents, where `id_rsa` is the private version of your key and `id_rsa.pub` is the public version of your key.

 Finally, you will need to add the SSH key to the ssh-agent, which is meant to help with the authentication process. To do that, first you need to start the ssh-agent

    eval "$(ssh-agent -s)"

 Next, check if your .ssh directory contains a file named `config`. If it doesn't, run `touch config` then modify it `sudo vim config` so that its content is the following

    Host *
    AddKeysToAgent yes
    UseKeychain yes
    IdentityFile ~/.ssh/id_rsa

 **NOTE**: indent `AddKeysToAgent`, `UseKeychain` and `IdentityFile`

 Finally, add the key to the agent by running

    ssh-add -K ~/.ssh/id_rsa

 Add the Key to Your Github Account

    pbcopy < ~/.ssh/id_rsa.pub

 Then, go to your Github account, and click your profile pic in the top right corner of your Github account and select “Settings” from the drop-down menu, under Personal settings, select `SSH and GPG keys` then add a new SSH key to your account

# 5. Clone Pazu

    git clonde git@github.com:adish-co/pazu.git

 change directory to Pazu

    cd pazu

 Add master key

    echo "e56c573bfa4125d9889faad13bf55851" >> config/master.key

 Copy Staging ENV credentials to your local

    cp config/credentials.yml.enc.staging config/credentials.yml.enc

# 6. Install NodeJS 14

    brew install node@14

 (copy and paste the lines below)

    echo 'export PATH="/usr/local/opt/node@14/bin:$PATH"' >> ~/.zshrc

    export LDFLAGS="-L/usr/local/opt/node@14/lib"

    export CPPFLAGS="-I/usr/local/opt/node@14/include"

 check if Node and NPM was successfully installed

    node -v

 expected output: `(14.21.3)`

 check if NPM was successfully installed

    npm -v

 expected output: `(6.14.18)`

 Install Yarn

    brew install yarn

 check if Yarn was successfully installed

    yarn -v

 compile yarn assets, write this command inside pazu folder

    yarn install --check-files

# 7. Start Rails application

 Install the dependencies specified in your Gemfile (go to the project directory, assuming you already git cloned a git project)

    bundle install

 Create database, Create tables and Seed data

    rails db:create db:migrate db:seed

 Start Rails Server

    rails s

 Start Jobs Server

    rails jobs:work
