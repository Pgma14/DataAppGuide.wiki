
## Overview

This application is intended to allow data to be easily collected, graphed, and analyzed from online databases such as the Federal Reserve website. This guide provides a top-level overview of the technology underlying the app, as well as a road map for the app's development. The actual app files are private for security reasons and can be accessed by first creating a GitHub account. 

## Table of Contents

* [Key Terms](#key_terms)  
* [App Structure](#app_structure)
* [How to Access the App](#how) 
* [Current Progress](#now)
* [Planned Features](#next) 


### Key Terms
<a name="key_terms"/>

#### Github (www.github.com)
  Github is a widely used software and website which allows programmers to store their files and track changes in their code. The files for this app are stored on Github in a private repository called "DataTrackingApp". This means that only those with permission can see the app files, for security reasons.

#### Atom (www.atom.io)
  Atom is a text editor used to write code. 

#### Front-end (i.e. client)
 This refers to the styling one sees on a website, such as toolbars, buttons, colors, etc. It is programmed using HTML, CSS, and JavaScript. 

#### Back-end (i.e. server)
 The back-end refers to the server responsible for collecting and analyzing the data which is then visualized on the front-end in the form of graphs. It is programmed using Python due to the language's strengths as a tool for data analysis.

#### Database
  This is where data which has been uploaded to the website is stored. This ensures that any files or data which have been uploaded to the website are not lost when you refresh the page or leave the website. If you upload an Excel file, for example, it will be saved in the database and you can reference it later. This is different from the back-end server because the only job of the database is to store data. The server contains all of the code needed to analyze the data and run the app. 

#### API
  This is code written by the developers of a database which allows other app developers to easily download and reference their data. Although it still can be possible to obtain data from a website which does not have an API, using APIs allows for apps to be developed more quickly. 

### App Structure 
<a name="app_structure"/>

#### Front-end 
* HTML, CSS, Javascript
* "Bokeh", which is a graph visualization tool built from Javascript which allows us to graph data from the server onto the front-end for the type of high-quality visualizations one may see in software like Tableau. 

#### Back-end
* Python version 3.6.5. This is used to write the code needed to analyze the data on the server. 
* SQLite version 3.24.0. This is the database used to store the data which is sent to the server. 

#### Data Source 
* APIs. These stream data from databases directly into the app for analysis. 
* Manually uploaded data files. These can be any standard data file (.xlsx (Excel), .csv, .xml, .json)

### How to Access the App 
<a name="how"/>

### Access
  The app will be accessible in two ways. 

#### Website Access
 This does not require any software to be downloaded and does not require any programming knowledge. The app itself will have functionality which allows you to automatically create a graph referencing a data source online, so that the website can be modified as necessary without needing to do any programming. 

#### Python Server Access
 This requires Python, Atom, Github, and SQLite to be downloaded, as well as a few additional programs which will be outlined in a more detailed technical guide. This access method allows changes to be made in the app's code. I will provide a detailed guide on how to do this during a later stage of the app (so that it is relevant, as the app is likely to change substantially during its early development phases). 

### Current Progress 
<a name="now"/>

* App can receive and graph live data from any source on the St. Louis Fed website (fred.stlouisfed.org).  
* App allows you to add and graph any additional data source from the St. Louis Fed Website simply by copying and pasting the API key from the desired data source on fred.stlouisfed.org into a submit section on the website. No coding is required for this and the graph is generated automatically at the click of a button. 

### Planned Features 
<a name="next"/>

* Allow user to upload, graph, and analyze Excel files. 
* Allow user to automatically graph data from any API (not just the St. Louis Fed) simply by submitting the API key on the website, without needing to do any coding. 
* Allow user to write in custom formulas on the website to track specific aspects of the data (creating custom ratios, indicators, etc...) 
* Automatically collect data from online databases which do not have APIs, using Python. 





