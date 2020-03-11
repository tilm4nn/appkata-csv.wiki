# Display Record Number
## Flow Design
[[images/Feature-2.1-DisplayFirstPage.jpg]]

[[images/Feature-2.1-DisplayPage.jpg]]

Explanation of Changes:

1. The data CsvLines are wrapped in CsvRecords that also hold the record number. This is done in the functional unit "Put into Records".
2. For the current changes and in preview of the future changes in the view for this iteration the view is changed from using the business logic elements directly and instead is enriched with a View Model, that holds the information to be displayed in a logic independent way. To achieve this the additional functional unit "Map To Page View Model" is introduced into the flow. As consequence the functional units used for rendering the view model have to be adapted to the new type but this step will make the processing in these FUs more easy and elegant because it now operates on data fields optimized for the view task.

## Implementation and Tests
are available in [Revision d6ed90af97](https://github.com/tilm4nn/appkata-csv/commit/d6ed90af97e39a832b5b2d4056af05801357926a).