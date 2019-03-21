# Installation
## OpenMP Installation
### MAC OSX

The clang of MacOS doesn't have built in support for OpenMP. You may have to reinstall the gcc using
`brew reinstall gcc`<br>
Then you have to link to the installed path by modifying your $PATH variable. Or you can forcefully create the symbolic links if asked while reinstalling gcc. To do so, run 
`brew link --overwrite gcc` <br>

reference: [Installing OpenMP on Mac OS X 10.11](https://stackoverflow.com/questions/35134681/installing-openmp-on-mac-os-x-10-11)

### Others
The gcc compilers in **Linux** come with built in support for OpenMP. So, you do not need to do anything there. <br>
For **Windows** you may need to install a suitable version of gcc to use OpenMP. You can look at the following reference.
[Getting started with openMP. install on windows](https://stackoverflow.com/questions/11079586/getting-started-with-openmp-install-on-windows)<br>
To use OpenMP in Visual Studio look here [OpenMP in Visual C++](https://docs.microsoft.com/en-us/previous-versions/visualstudio/visual-studio-2010/tt15eb9t(v=vs.100))

## Changing the makefile
Now to use OpenMP you have to specify the proper gcc compiler (e.g., gcc, or gcc-7, or gcc-8), which supports OpenMP. 
In the makefile inside the **lcs** folder, please change the **CC** value (name of the compiler) to the specific name of the compiler (e.g., gcc, or gcc-7, or gcc-8).<br>

# Datasets

# How to Run?
### Prepare the Input
### Executiong
### Understanding the output
