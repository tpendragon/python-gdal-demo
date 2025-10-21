# Python GDAL w/ Devbox

How to run:

1. Install devbox: `curl -fsSL https://get.jetify.com/devbox | bash`
1. `devbox shell`
    * This will install gdal, python 3.13, and Poetry locally.
1. `poetry install`

If that doesn't error, then the problem is probably not the packages, it's something to do with your machine set up.

To further confirm you can do `devbox shell --pure` and `poetry install`:to try an environment that has none of your other machine dependencies.
