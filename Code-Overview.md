This is a quick summary of how the website works. (WIP)

Most of the features are inspired from MediaWiki. The main difference is the content of pages themselves: In MediaWiki, pages are just "markdown" and pure text. In this wiki, we have instead items that belong to classes (like songs, composers) which follow specific skeletons. The pages are automatically generated from the info filled in each item.

This approach was taken because the previous attempt at using MediaWiki for the Club Penguin Music Wiki left the big problem of sorting redudant information (information that repeats, and changing one page requires several pages to be updated), and ensuring a standard across a big number of pages, which would be extremely difficult if it didn't have a proper skeleton like this.

The pages work like this:

1. An item class is defined (it uses a JSON like syntax to give properties like "name" to each item)
2. Items can be created following these classes, like adding new songs
3. A page generator is set up for a specific end, for example, a generator that creates the OST lists
4. The page generator accesses the info from the items to automatically update everything that depends on the items information