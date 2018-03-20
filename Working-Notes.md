Here, I will keep some working notes on what I do as I develop the netcdf viewer. I already want to thank the guys [here](https://github.com/jupyterlab/jupyterlab/issues/4184) for the support!

# What was done so far:

Monday, March 19, 2018
- Create a repository based upon the [mimerenderer-cookiecutter-ts](https://github.com/jupyterlab/mimerender-cookiecutter-ts)
This created a repository with what appears to be the basics. Unfortunately, I have not programmed in javascript or typescript before, so this will be a bit of a "dive into the deep end with a weight strapped to your feet" sort of experience, but I did the same thing when I was starting with python, and that turned out to be OK eventually as well. 

- used `npm` to install the `netcdfjs`:
```shell
$ npm install netcdfjs
```

- rebuild the Jupyter lab:
```shell
$ npm run build
$ jupyer lab build
```

This is as far as I've gotten so far. Next, I want to see if I can get the example of `netcdfjs` to work. Just build a simple website and have it print some data about a netcdf file.

***
Tuesday, March 20, 2018  
I fixed the `JSON` vs `NetCDF` in the `index.js`, now I need to rebuild to see if anything else changes. Nothing really does, since all that the rename did was rename a couple of classes. I think I might need to ask for a hint as to where to start...
