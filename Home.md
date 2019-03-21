Welcome to the lcs_parallel wiki!
# Installation
### MAC OSX

The clang of MacOS doesn't have built in support for OpenMP. You can reinstall the gcc using
`brew reinstall gcc`<br>
You have to link to the installed path by modifying your $PATH variable. Or you can forcefully create the sym links if asked while reinstalling gcc. To do so, run 
`brew link --overwrite gcc` <br>
Now to use OpenMP you have to use the proper gcc compiler (e.g., gcc-7 or gcc-8), that was reinstalled. In the makefile in the **lcs** folder, please change the **CC** value (name of the compiler) from gcc to gcc-7 or gcc-8 (the one you have re-installed).<br>
reference: https://stackoverflow.com/questions/35134681/installing-openmp-on-mac-os-x-10-11<br>

### Linux

### Windows

# Datasets

# How to Run?
### Prepare the Input
### Executiong
### Understanding the output
