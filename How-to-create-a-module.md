Modules are self-contained pieces of code that add functionality to munkireport without changing the core.

## Anatomy of a module

A module is a directory that contains one ore more directories and files. Some of these have a special purpose. Let's take a look at a simple module, the installhistory module (app/modules/installhistory) to see what is going on:

* installhistory
    * scripts
        * install.sh

As you can see, the install history module is a directory containing another directory called `scripts`.
Inside the scripts directory you find a file called `install.sh`