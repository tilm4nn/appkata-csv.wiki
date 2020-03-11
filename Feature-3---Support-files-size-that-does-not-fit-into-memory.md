# Support file size that does not fit into memory
## Flow Design
[[images/Feature-3-IndexPageOffsetsAndDisplayFirstPage.jpg]]

[[images/Feature-3-NextPage.jpg]]

Explanation of Changes in the main flow:

1. File name and page size are required in multiple other functional units so they are now determined by to new configurable FUs.
2. "Repeated Wait For Command" now has an outgoing asynchronous flow starting an asynchronous index building process
3. Index building is done by the two new FUs "Determine Page Offsets" and "Store Offset in Index". The former having repeated outgoing flow of offsets and progress while progress is made.
4. "Select Page" now works differently it does no longer hold pages as state but only works on page number. It also adds the completion state of the progress to the outgoing position flow, that is still simultaneous to the outgoing page number flow but modeled separately
5. "Load Page" is a new board that is responsible for loading a page for a given page number

[[images/Feature-3-LoadPage.jpg]]

Explanation of Changes in the new "Load Page" flow:

1. A new FU "Look Up Page Offset" Retrieves the file offset of a page from the index.
2. "Read Page Lines" reads all lines from the file (file adapter is missing in the diagram) that are required for the page. That is the header line and the data lines.
3. "Compute Record Nr" calculates the number of the first record in the page which is used in the adapted "Put Into Records" to set the correct numbers for the records. For that a auto reset join is required to continue the flow only if both inputs have been set.

## Implementation and Tests
are available in [Revision 585606c700](https://github.com/tilm4nn/appkata-csv/commit/585606c700f42791bc1c1d6733fe4932939cb465).