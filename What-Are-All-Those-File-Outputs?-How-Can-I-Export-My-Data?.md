Many people have asked, "How do I export ... from my data in UniDec?" The answer is often that UniDec is already exporting that data. To help you make sense of all these files, I've put together this wiki explaining what UniDec exports and what it means.

# Where does everything go?

When you open a file with UniDec, it creates a **unidecfiles** folder to store all the inputs and outputs. If you open a file, like a Thermo Raw, mzML, or text file, it will create the folder as \<filename\>_unidecfiles in the same directory as the file you opened. If you open a directory, like a Waters Raw or Agilent .d file, it will create a \<filename\>_rawdata.txt file *inside* the directory and create the _unidecfiles directory next to it. 
**Note, when you see _something.ext below, assume adds the filename stem to the top to mean \<filename\>_something.ext.**


# MetaUniDec is Different

MetaUniDec was invented in part to avoid the hassle of all these text files. As such, it collects all of this data within an HDF5 file. The HDF5 file is easy to access with different programming languages, and you can use the HDFView software [https://www.hdfgroup.org/downloads/hdfview/](https://www.hdfgroup.org/downloads/hdfview/)

# Some technical history
UniDec was originally written only as C code, and there was a Mathematica script that I used to call the executable and plot the results. Mathematica defaults to exporting text files as *.dat*. I quickly switched to Python as the primary API and GUI interface, but I kept the convention of naming any exports from the Python code as .dat. Conversely, the outputs from the C code are *.txt*. It's a minor technical artifact, but I'm listing it in case anyone finds it useful or interesting. 