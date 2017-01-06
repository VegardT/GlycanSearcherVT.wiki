 Welcome to the GlycanSearcherVT wiki!

This will be a simple walkthrough to get you start working with the GlycanSearcherVT. I will try to keep it short and sweet to get you started as soon as possible. There is provided a test dataset in the correct format if you are not in the possession of a dataset containing glycans. 

*   Download GlycanSearcherVT from github (https://github.com/VegardT/GlycanSearcherVT)

*   After downloading from github, unzip the file.

*  The downloaded map (GlycanSearcher 0.0.2 master) will contain a filemap called GlycanSearcherVT-0.0.2. This map contains the JAR file (GlycanSearcherVT-0.0.2) to start the software. This filemap does also contain the test set (Tiny Glycan test set.mgf). 


[[https://github.com/VegardT/GlycanSearcherVT/blob/master/GlycanSearcherVT-0.0.2/Wiki/File%20position.png]]



* Starting the software will open the GlycanSearcherVT GUI.


[[https://github.com/VegardT/GlycanSearcherVT/blob/master/GlycanSearcherVT-0.0.2/Wiki/GUI.png]]

 
*  To load a dataset use the open button to select file (note GlycanSearcherVT will only accept files in MGF format). If you want to store a file with the spectra GlycanSearcherVT have calculated to contain glycans please press select output. Set parameters to desired values and hit find glycans. The analysis may take seconds to several minutes depending on file size and parameter size. Should the analysis take too much time, try to increase threshold and lower the sensitivity in parameters.
[[https://github.com/VegardT/GlycanSearcherVT/blob/master/GlycanSearcherVT-0.0.2/Wiki/Parameters.png]]




*  When finished the dataset properties and spectrum properties panels will update.
The dataset properties will give information about the contents of the dataset. 

[[https://github.com/VegardT/GlycanSearcherVT/blob/master/GlycanSearcherVT-0.0.2/Wiki/Dataset%20properties.png]]


 

*  The spectrum panel contains table of all spectrums and information for each one. The table is interactable and pressing a row will display spectrum and graph.

[[https://github.com/VegardT/GlycanSearcherVT/blob/master/GlycanSearcherVT-0.0.2/Wiki/Spectrum%20properties.png]]

 


*   The graph panel displays the graphs created for the spectrum. The vertices are interactable and can be moved and selected. A selected vertex will be displayed in the spectrum panel.


 [[https://github.com/VegardT/GlycanSearcherVT/blob/master/GlycanSearcherVT-0.0.2/Wiki/Graph%20and%20spectrum.png|]]



*   The clear button will clear the program for you to start over with a new analysis.
