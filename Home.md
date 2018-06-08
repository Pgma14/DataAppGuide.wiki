# Data Tracking App V1

## Overview

This application is intended to allow data to be easily collected, graphed, and analyzed from online databases such as the Federal Reserve website.This guide provides a top level overview of the technology underlying the data tracking app. The actual app files are private for security reasons and can be accessed by first creating a GitHub account. 

## Table of Contents

[Key Terms](#key_terms)  
[App Structure](#app_structure)  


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
  This is where data which is uploaded to the website. Using a database ensures that any files or data which has been uploaded to the website is not lost when you refresh the page or leave the website. If you upload an Excel file, for example, it will be saved in the database and you can reference it later. This is different from the back-end server because the only job of the database is to store data. The server contains all of the logic needed to analyze the data and run the app. 

### App Structure 
<a name="key_terms"/>

#### Front-end 
* HTML, CSS, Javascript
* "Bokeh", which is a graph visualization tool which allows us to graph data from the server onto the front-end.

#### Back-end
* Python version 3.6.5
* SQLite version 3.24.0



### Installing

A step by step series of examples that tell you how to get a development env running

Say what the step will be

```
Give the example
```

And repeat

```
until finished
```

End with an example of getting some data out of the system or using it for a little demo

## Running the tests

Explain how to run the automated tests for this system

### Break down into end to end tests

Explain what these tests test and why

```
Give an example
```

### And coding style tests

Explain what these tests test and why

```
Give an example
```

## Deployment

Add additional notes about how to deploy this on a live system

## Built With

* [Dropwizard](http://www.dropwizard.io/1.0.2/docs/) - The web framework used
* [Maven](https://maven.apache.org/) - Dependency Management
* [ROME](https://rometools.github.io/rome/) - Used to generate RSS Feeds

## Contributing

Please read [CONTRIBUTING.md](https://gist.github.com/PurpleBooth/b24679402957c63ec426) for details on our code of conduct, and the process for submitting pull requests to us.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/your/project/tags).

## Authors

* **Billie Thompson** - *Initial work* - [PurpleBooth](https://github.com/PurpleBooth)

See also the list of [contributors](https://github.com/your/project/contributors) who participated in this project.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details

## Acknowledgments

* Hat tip to anyone whose code was used
* Inspiration
* etc