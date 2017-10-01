This page is intended to provide some tips if you need help installing [Node.js](https://nodejs.org/), [Composer](https://getcomposer.org/), [Gulp](https://gulpjs.com/), and [Bower](https://bower.io/).

## Windows

I am not a Windows user, but this is how I would probably do it:

1. Install [Chocolatey](https://chocolatey.org/):
	* Right-click and **run PowerShell as Administrator**: Start > Run > All Programs > Accessories > Windows PowerShell > Windows PowerShell
	* Set the PowerShell ExecutionPolicy to RemoteSigned with this command: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`
	* `iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))`
1. Close PowerShell and reopen it as Administrator.
1. Install [packages](https://chocolatey.org/packages/):
	* `choco install openssh git nodejs.install`
	* `choco install composer gulp-cli bower`

Please feel free to [send corrections](https://github.com/dmhendricks/wordpress-base-plugin/issues).

## Mac OS X

1. Install Xcode: `xcode-select --install`
1. Install [Homebrew](https://brew.sh/), then `brew update`
1. Install Node.js: `brew install node`
1. Install Composer:
	* `curl -sS https://getcomposer.org/installer | php`
	* `mv composer.phar /usr/local/bin/composer`
1. Install Grunt & Bower:
	* `sudo npm install -g gulp-cli`
	* `sudo npm install -g bower`