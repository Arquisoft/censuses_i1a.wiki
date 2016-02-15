### Parts of the project
- **Object container** (Voter or something like that). It contains the info of the Excel file and is passed to the database.
- **Classes to modifiy the database**. Must satisfy the documentation: "Insert" interface, possibility to change DB implementation (interface), DB operations and use a Façade pattern. We can use Spring Data JPA.
- **Classes involving the parser**. They'll be used to **read the Excel file**, **generate passwords** and **letters**. One of these classes (named ReadCensus in the documentation) will be called from the main method. To read the Excel file is recommended the use of ApachePOI library. I advise to use interfaces for the file reading and letters since we may implement the use of different formats in the future.
- **ReportWriter** to notify errors. This class recieves errors and writes them to a file. 
- **Tests** for all the functionalities.

### Some implementation details
- **Classes managing the database**. Must declare an "Insert" interface and use a Façade pattern.
- **Classes involving the parser**. Must create a "ReadCensus" interface and should use interfaces to read the input file and to write the output one so an Adapter pattern can be used to implement different file formats.
- **Format of the Excel file**. Name, email, nif, polling station code.
- **Possible fields in the DB**. Name, email, password, nif (PRIMARY KEY?) and polling_station_code.
- **Letter format**: .txt. Contains email and password. Later the application may accept other formats like .doc.
- **Error report format**. Must be human-readable and include the non-inserted data and the reasons for the errors.