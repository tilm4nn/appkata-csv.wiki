# Jump To Page
## Flow Design
[[images/Feature-2.3-JumpToPage.jpg]]

Explanation of Changes:

1. "Repeated Wait for Command" has a new outgoing flow for 'j'.
2. A new FU is introduced to ask the user for the page number to go to.
3. "Select Page" has a new input "jump to page"
4. "Display Commands" displays the new command

## Implementation and Tests
are available in [Revision fb3221b414](https://github.com/tilm4nn/appkata-csv/commit/fb3221b414c31c6062fd6c974867d17697a087f5).