# Installation
## OpenMP Installation
### Mac OS X

The clang of Mac OS doesn't have built in support for OpenMP. You may have to reinstall the gcc using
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
At first, clone or download this repository. Then go to the **Tool** directory and run **make** from Terminal/Command Prompt. This will create an executable named **find_lcs**.
## Prepare the Input
At first get the sequence files (e.g., FASTA) to compare from a convenient source (e.g., [NCBI](https://www.ncbi.nlm.nih.gov/), [Simulated Data from UCR](http://www.faculty.ucr.edu/~mmaduro/random.htm) etc.). Make sure the fileS consist of only nucliotide bases (A, T, C, or G). Therefore, you may need to remove the description lines (lines started with a `>`), and any other characters (newline character, whitespaces etc.) from the file.<br>
After collecting the sequence files and removing unnecessary characters from it, create the input text file in the folowing manner.
1. Put the sequence lenghts (as integer value) of the two sequences in two lines. 
2. Then put the sequence length of unique characters (4) in the third line.
3. After that, put the sequence strings in three consecutive lines.
Following is an example of small input file where the first sequence consists of 16 base pairs, and the second sequence consists of 15 base pairs.<br>
<pre>16 <br>
15<br>
4<br>
ATATTTCCAAGGACCC<br>
ATTTCCCCCAAGGCA<br>
ATCG
</pre>
## Execution
 Now to get the longest common subsequence (LCS) of two sequences, find the path to your desired data file. Then, run the following command <br>`./find_lcs input.txt > output.txt`. <br>
This will use the input.txt file as your input and write the output in output.txt file.
## Understanding the output
