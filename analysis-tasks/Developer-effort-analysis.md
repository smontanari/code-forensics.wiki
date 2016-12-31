### Description
One of the biggest challenges of any scaling an organisation is to find the right balance between the goals of increasing productivity (more people to the same project) and maintaining efficiency (smaller teams and simpler processes), and at the same time ensuring that critical knowledge is not lost when employees leave the company.

This analysis tracks the ownership model on each file of the codebase, and helps you to understand how the overall knowledge is distributed between teams and developers.

### Tasks
#### developer-effort-analysis
This tasks measures the developer effort on each file based on the total number of revisions. If team information is available the same data is also aggreagated at team level.

##### Usage
```bash
$ gulp developer-effort-analysis [--dateFrom=<dateFrom>] [--dateTo=<dateTo>]
```

#### knowledge-map-analysis
This tasks derives the developer ownership on each file based on the total number of added lines of code. If team information is available the same data is also aggreagated at team level.

##### Usage
```bash
$ gulp knowledge-map-analysis [--dateFrom=<dateFrom>] [--dateTo=<dateTo>]
```

**Note**: In order to aggregate data at team level you have to provide team information to **code-forensics** using the [contributors configuration setting](Configuration).

##### Visualisation
The developer effort report is displayed by means of a _treemap diagram_, another way to represent the hierarchical structure of most codebases where each rectangle/tile is a package/module or file. The diagram is interactive and you can navigate through each entity by zooming in and out of every tile.

[![Developer effort diagram](images/de1.jpg "Developer effort analysis - treemap")](images/de1.jpg)
[![Developer effort diagram - tiles](images/de2.jpg "Developer effort analysis - leaf tiles")](images/de2.jpg)

The size of each tile is proportional to the total number of revisions of the module/file, however, when the tile represents a single file, its area is split relatively to the number of revisions that each developer/team contributed for. This representation is particulary useful to understand the level of fragmentation of the development effort.

[![Developer effort diagram - developer](images/de3.jpg "Developer effort - developer")](images/de3.jpg)
[![Developer effort diagram - team](images/de4.jpg "Developer effort - team")](images/de4.jpg)

The knowledge map analysis report is presented as an _enclosure diagram_. The interaction is equivalent to the [hotspot diagram](Hotspot-analysis.md), although now the nodes characterising individual files are filled with a colour corresponding to their main developer/team.

[![Knowledge map diagram](images/km1.jpg "Knowledge map - circles")](images/km1.jpg)

Hovering on a circle will show the main developer and degree of ownership:

[![Knowledge map diagram - tooltip](images/km2.jpg "Knowledge map - main dev info")](images/km2.jpg)

Using the control on the left side you can put the spotlight on a specific developer/team:

[![Knowledge map diagram - colour filter](images/km3.jpg "Knowledge map - colour filter")](images/km3.jpg)

And again you can adjust the number of visible nodes by on ly showing nodes/files of a certain size:

[![Knowledge map diagram - sloc filter](images/km4.jpg "Knowledge map - team and sloc filter")](images/km4.jpg)
