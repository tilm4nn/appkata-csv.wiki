# Allow Paging
## Flow Design
To fit the new functionality of feature 1-2 I had to do a little refactoring of the flow of feature 1-1.

The flow of feature 1-1 was well suited for one time flowing and then exit. If it would be closed to a loop and the new commands of feature 1-2 were just appended as other looping flows to the "Display ... Commands and Wait" this would be kind of cool from a modeling perspective because everything would be flowing but the implementation would suffer the problem of an ever growing call stack in that case. To prevent that two possibilities were to be considered:

1. Invoke Flows starting upon commands asynchronously.
2. Move the command handling functional unit to the beginning of the flow.

 I didn't like that idea of introducing asynchronous executions for such a simple case. So I decided to go the second way. 

### Revised Flow of Feature 1-1
[[images/Feature-1.2-DisplayFirstPage.jpg]]

[[images/Feature-1.2-AllowExit.jpg]]

Explanation of Changes:

1. The "Display Exit Command and Wait" was split into "Display Commands" that still resides at the old place in the flow and "Repeated Wait for Command" that was rearranged to the beginning of the flow making it the new entry point.
2. "Read Lines" was changed from entry point to configurable configured with the filename and reads the whole file now instead of only the lines required for one page.
3. Introduced "Divide into Page Size" after "Separate Header and Data" to trim the data to page sized chunks.
4. Introduced "Select Page" after the Join to select the first page to be displayed.
5. "Repeated Wait for Command" has an additional outgoing flow ending the whole process on an 'x' input.

The refactoring is implemented in [Revision 46d603724e](https://github.com/tilm4nn/appkata-csv/commit/46d603724e61e305b60764c5f642c2471705666f)

### New Flow for Feature 1-2
[[images/Feature-1.2-NextPage.jpg]]

After the refactoring presented above the new commands are easily introduced as new outgoing flows of "Reapeated Wait for Command" to the functional unit "Select Page" which in turn gains new incoming flow and now has to rember the available pages as well as the number of the currently viewing page.

## Implementation and Tests
are available in [Revision 4a9ea635f4](https://github.com/tilm4nn/appkata-csv/commit/4a9ea635f4576712d09bb98e66255a5aca4921e6)