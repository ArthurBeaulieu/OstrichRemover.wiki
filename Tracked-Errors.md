This article explains for each four categories, the type and description of tested errors in the MzkOstrichRemover script. For more precision about the naming convention, read about the [ManaZeak naming convention](https://github.com/ManaZeak/ManaZeak/wiki/Naming-convention).

## Category 1, File system naming inconsistencies

- File name *release artists* doesn't match the *artist* folder name ;
- file name *year* doesn't match the album folder name *year* ;
- file name *album* doesn't match the *album* folder name ;
- *year* is not the same on all physical files of the album ;
- the *file name* doesn't follow the naming convention.

## Category 2, File system naming against ID3 tags

- File name *year* doesn't math the track *year* tag ;
- folder name *year* doesn't math the track *year* tag ;
- file name *album* doesn't match the track *album* tag ;
- folder name *album* doesn't match the track *album* tag;
- file name *disc+track number* doesn't match the track *disc+track number* tag ;
- file name *artists* doesn't match the track *artist* tag ;
- title *remix artist* doesn't match the filename *artist* ;
- file name *title* doesn't match the track *title* tag.

## Category 3, ID3 tags inconsistencies

- Some tag requested by the naming convention aren't filled in track ;
- performer does not contains both the artist and the featuring artist ;
- some tags are not alphabetically ordered, or properly ordered.

## Category 4, Tags coherence with against album analysis

- Computed album *total track* is not equal to the track *total track* tag ;
- computed album *total disc* is not equal to the track *total disc* tag ;
- computed album *year* is not equal to the track *year* tag.