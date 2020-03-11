# Show Paging Position
## Flow Design
[[images/Feature-2.2-DisplayFirstPage.jpg]]

[[images/Feature-2.2-DisplayPage.jpg]]

Explanation of Changes:

1. The "Select Page" FU has now an additional output of the paging postion together with the current page.
2. "Map To Page View Model" stores this information in the view model
3. "Render Page View Model" appends the position display under the page table.

## Implementation and Tests
are available in [Revision d3d520a5d6](https://github.com/tilm4nn/appkata-csv/commit/d3d520a5d608e5b7c6def3ea732b1661197efaaa).