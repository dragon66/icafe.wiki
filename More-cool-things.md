* Read images using "icafe"

   "ICAFE" support reading for GIF, BMP, PNG, PCX, and TGA image formats. Reading for JPEG and TIFF is in progress. Compared with writing image, reading is of low priority for me. There are two reasons for this: first Java ImageIO already has read support for most of the common image formats except for TIFF; second, I have found over time I need more control over how images are written. Anyway, reading with "icafe" is as easy as Java ImageIO. Let's look at an example:

