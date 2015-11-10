You can run a quick demo on your local machine to see what munkireport is all about. They only thing you need is a Mac OSX machine with munki installed, a terminal (Terminal.app) and a web browser.
It uses the built-in web server of php, which is not very secure or robust but will suffice for the purpose of a quick demonstration or for development purposes.

## Get munkireport

Visit https://github.com/munkireport/munkireport-php/releases/latest and scroll to the bottom of the page.
Click on the 'Source code (zip)' Download to get the latest version. Unpack the zip file (if the browser didn't do that for you).

## Start the development server

Open Terminal.app (it's in the /Applications/Utilities folder). In the terminal window, we need to step inside the downloaded munkireport folder. Type

```sh
cd Downloads/munkireport-php-2.6.0/
```

Adjust the version number to the correct one. Now we can start the web server. Type

```sh
php -d short_open_tag=on -S localhost:8888
```
This will start the php development server on port 8888

## Visit the website

Now you can visit <http://localhost:8888>

You can follow the instructions on configuring munkireport starting with [create-the-first-user](https://github.com/munkireport/munkireport-php/wiki/Server-setup#create-the-first-user)

## Stop the server

If you want to stop the server, type Ctrl-C to quit