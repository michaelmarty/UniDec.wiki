There are a variety of ways to import data:
1) The first and easiest way is to have your data already saved in the .mzml file format. You can simply click and drag these files directly into UniDec.
2) Another way is to first save your data as a .txt file, which can then be opened directly in UniDec. Depending on the software you are using, this may require and additional step. For example, if you are using:

     **Bruker’s Data Analysis software** - You must first export your spectrum as “simple x-y ASCII”. This file can then 
                                           be dragged and dropped into UniDec.

     **Thermo’s Qual Browser** -  You can right click your spectrum, copy to the clipboard, and paste this data into a text program such as notepad. This file can then be dragged and dropped into UniDec. The benefit of creating text files of your data is that once the data has been processed in UniDec, it creates a “UniDec Files” folder which contains configuration settings, the raw data, and text files for a range of other program outputs including the deconvolved mass spectrum and peaks.

     **Waters' MassLynx** -  You can easily copy-paste data from MassLynx into text files or directly into UniDec. From the chromatogram tab in MassLynx, select the region over which you would like to otain a spectrum, then “Copy Spectrum List”, and save this as a text file which you can drag and drop into UniDec. Reminder: You do not have to save as a text file and can instead simply copy-paste with “Ctrl-G”, but the text file allows you to go back and re-analyze the data.
3) You can also use Thermo’s Qual Browser to quickly analyze data in UniDec by right clicking your spectrum and choosing “Copy to Clipboard”. Then in UniDec, simply use “Ctrl-G” to paste the data into it.
4) If you wish to load Thermo data natively, you will need to install the MSFileReader program from Thermo, which you can download after creating an account. Note: You may need to run GUIUniDec in Administrator Mode for the first time after downloading MSFileReader, but this should only need to be done once. Now you can open Thermo files directly in UniDec.
5) If you wish to load Waters files natively, you will need to download the correct libraries from the Waters website by logging in at: Interface.Waters.com. Once there, click the MassLynx icon, go to the Developers Area, and then SDKS. Find version 4.5 and save it. Open the file and then the x64 folder. Copy the two “.dll” files in this folder and paste into the UniDec directory. You can now open Waters files directly in UniDec.
