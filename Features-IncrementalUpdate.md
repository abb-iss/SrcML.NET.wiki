# Definition

## Feature Overview

The Incremental Update feature is a new srcML archive that allows for *incremental update* of a srcML archive. The two previous types of srcML archive are individual srcML files (where one srcML file represents one source file) and multi-file archives (where one srcML file represents multiple source files).

A srcML file that represents an individual XML file is structured like this:

	<unit filename="myfile.c"><!-- srcML for myfile.c --></unit>

There is a single unit element that then contains the srcML version of the source code. This is primarily useful when you want to analyze a single file. Because it represents a single source file, it is very easy to re-generate when the file changes.

A multi-file archive is structured like this:

    <unit>
        <unit filename="myfile.c"><!-- srcML for myfile.c --></unit>
		<unit filename="myheader.h"><!-- srcML for myheader.h --></unit>
    </unit>

There is a single root unit that contains other sub-units. Each of these sub-units represents a complete source file. This structure is very useful for querying the project or doing a large-scale transformation. Because the "filename" attribute is stored with each unit, it is also very easy to write all of the source code out to disk.

A very common query when using the `ABB.SrcML` framework is to do a query like this:

	var archive = new SrcMLFile("pathToXml");
	var newOps = from fileUnit in archive.FileUnits
			     from op in fileUnit.Descendants(OP.Operator)
				 where op.Value == "new"
			     select op;

This iterates over all of the files in the archive and looks for instances of the `new` operator. This makes it easy to do searches or make changes to an entire development project instead of file-by-file.

## Users & Use cases

### Users
Clients that wish to use get up-to-date srcML representations for source code.

### Use cases

Here are several use cases that inform the incremental update feature.

#### Sando

Sando is a Visual Studio plugin that updates its index whenever it detects that a source file has changed. The `ABB.SrcML` framework should be able to take over the monitoring of source code and the generation of srcML.

Once srcML is generated, Sando should be notified that a new srcML file is available so that it can update its index.

#### Directory Monitor

A service that monitors a directory for changes to source code files needs to be able to detect changes to source code in the directory and then generate srcML. This may be used by a 3rd-party text editor / IDE that does not have srcML integrated in it.

## Dependencies

This feature has no dependencies.

## Design

The incrementally updating archive combines the best of both of these types. Individual source files are represented by individual srcML files. However, the srcML files are grouped together in a directory that allows code built on top of `ABB.SrcML` to iterate over them via the `FileUnits` property.

Given the following directory tree:

	+ myCppProject/
	|-- main.cpp
	|-- component/
	|   |-- component.cpp
	|   +-- component.h
	+-- mainHeader.h

We would get the following "srcML archive" directory:

	+ .srcml
	|-- <hash of main.cpp path>.xml
    |-- <hash of component/component.cpp>.xml
    |-- <hash of component/component.h>.xml
    +-- <hash of mainHeader.h>.xml
