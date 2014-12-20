Here I am going to show some examples of how to use "icafe" library:

* Read and write images using "icafe"

   "ICAFE" support reading for GIF, BMP, PNG, PCX, and TGA image formats and writing for GIF, PNG, TIFF, JPEG, BMP. Reading for JPEG and TIFF is in progress (TIFFReader now supports RGB, YCbCr, CMYK w/o ICC_Profile, palette Color, both Uncompressed or compressed with LZW, Deflate, and Packbits. Also supports floating point sample data up to 64 bitsPerSample).

   Anyway, reading with "icafe" is as easy as using Java ImageIO while writing with "icafe", you have enough control over a lot of things like image color depth, compression method, color space, whether or not to include ICC_Profile, what kind of pre-processing filter, predictor to apply before data compression, whether or not dither should be applied and the threshold for dither etc. Let's look at an example:

		import java.awt.event.WindowAdapter;
		import java.awt.event.WindowEvent;
		import java.awt.image.BufferedImage;
		import java.io.FileOutputStream;

		import javax.swing.ImageIcon;
		import javax.swing.JFrame;
		import javax.swing.JLabel;
		import javax.swing.JScrollPane;

		import cafe.image.ImageIO;
		import cafe.image.ImageMeta;
		import cafe.image.ImageType;
		import cafe.image.options.JPEGOptions;
		import cafe.image.options.PNGOptions;
		import cafe.image.options.TIFFOptions;
		import cafe.image.png.Filter;
		import cafe.image.tiff.TiffFieldEnum.PhotoMetric;
		import cafe.image.tiff.TiffFieldEnum.Compression;
		import cafe.image.writer.ImageWriter;


		public class TestImageIO {

			 public static void main(String args[]) throws Exception
			 {
				  long t1 = System.currentTimeMillis();
				  BufferedImage img = ImageIO.read(args[0]);
				  long t2 = System.currentTimeMillis();
				
				  System.out.println("decoding time "+(t2-t1)+"ms");
					
				  final JFrame jframe = new JFrame("Image Reader");

				  jframe.addWindowListener(new WindowAdapter(){
					  public void windowClosing(WindowEvent evt)
					  {
						  jframe.dispose();
						  System.exit(0);
					  }
				  });
				  
				  ImageType imageType = ImageType.JPG;
				  
				  FileOutputStream fo = new FileOutputStream("NEW." + imageType.getExtension());
						
				  ImageWriter writer = ImageIO.getWriter(imageType);
				
				  ImageMeta.ImageMetaBuilder builder = new ImageMeta.ImageMetaBuilder();
				  
				  switch(imageType) {
					case TIFF:// Set TIFF-specific options
						 TIFFOptions tiffOptions = new TIFFOptions();
						 tiffOptions.setApplyPredictor(true);
						 tiffOptions.setTiffCompression(Compression.JPG);
						 tiffOptions.setJPEGQuality(60);
						 tiffOptions.setPhotoMetric(PhotoMetric.SEPARATED);
						 tiffOptions.setWriteICCProfile(true);
						 builder.imageOptions(tiffOptions);
						 break;
					case PNG:
						PNGOptions pngOptions = new PNGOptions();
						pngOptions.setApplyAdaptiveFilter(true);
						pngOptions.setCompressionLevel(6);
						pngOptions.setFilterType(Filter.NONE);
						builder.imageOptions(pngOptions);
						break;
					case JPG:
						JPEGOptions jpegOptions = new JPEGOptions();
						jpegOptions.setQuality(60);
						jpegOptions.setColorSpace(JPEGOptions.COLOR_SPACE_YCCK);
						jpegOptions.setWriteICCProfile(true);
						builder.imageOptions(jpegOptions);
						break;
					default:
				  }
				  
				  writer.setImageMeta(builder.build());
				  
				  t1 = System.currentTimeMillis();
				  writer.write(img, fo);
				  t2 = System.currentTimeMillis();
				
				  fo.close();
				
				  System.out.println(imageType + " writer "+ "(encoding time "+(t2-t1)+"ms)");
				
				  JLabel theLabel = new JLabel(new ImageIcon(img));
				  jframe.getContentPane().add(new JScrollPane(theLabel));
				  jframe.setSize(400,400);
				  jframe.setVisible(true);
			 }
		}

   In the above example, we read an image the same way Java ImageIO does except we are using "icafe" ImageIO instead of Java ImageIO. The image types are automatically detected by reading the first 4 bytes of the input stream and compare with known image magic numbers. If the image type to be read is known before hand, we can grab the image reader using `ImageIO.getReader(ImageType)` directly and call it's `read(InputStream)` method, this will be more efficient.

  When writing image, we already know the image type we are going to use, so we ask `ImageIO` to create corresponding `ImageWriter` for us first, then we build an `ImageMeta` using "ImageMetaBuilder" to set parameters for the writer. There are common parameters we can set on `ImageMeta` and image specific "ImageOptions" which we can set as a whole on `ImageMeta`. 

   To save image, you can also simply call `ImageIO.write(BufferedImage img, OutputStream os, ImageType imageType, ImageMeta imageMeta)` or `ImageIO.write(BufferedImage img, OutputStream os, ImageType imageType).`

   In the example above, we create a JPEG image, set quality to 60, using YCCK color space and include an ICC_Profile as well.

   We run the above example "java images\butterfly.png" which prints out the following information:

		--- PNG IMAGE INFO ---
		image width: 398
		image height: 249
		image bit depth: 8
		Image color type: 6 - True-color-with-alpha: each pixel is an R,G,B triple, followed by an alpha sample.
		image compression: 0 - Deflate/inflate compression with a 32K sliding window
		image filter method: 0 - Adaptive filtering with five basic filter types
		image interlace method: 0 - No interlace
		--- END PNG IMAGE INFO ---
		decoding time 61ms
		Jpeg writer (encoding time 162ms)

   along with the created YCCK JPEG image "ycckButterfly.jpg" ![example](https://github.com/dragon66/icafe/raw/master/images/ycckButterfly.jpg)
***
* Color quantization and dither process used by "icafe"

   When saving images as GIF, most of the time we have to do some kind of color quantization to reduce colors to within 256. This more often than not will produce terrible artifacts in the resulting images especially if no subsequent dithering process is applied.

   The most popular algorithm by far for color quantization is the median cut algorithm. A more modern popular method is clustering using octrees. The NeuQuant Neural-Net image quantization algorithm is a replacement for the common Median Cut algorithm. It is a high quality but **slow** algorithm.

   The color quantization used by "icafe" however is the old "population algorithm" or "population method", which essentially constructs a histogram of equal-sized ranges and assigns colors to the ranges containing the most points. Two reasons for this choice: first, no method I tried will produce ideal result without combining with some kind of dither process (except for NeuQuant which most of the time creates great quality output but too slow to make it feasible for simple image IO); second, the "population algorithm" "icafe" used tends to be very fast and when combined with inverse color map implementation and Floyd Steinberg error diffusion dither process produces excellent quality images especially for large dimension ones. 

   Now, let's see the result:

"Original image - stonehouse.png" ![example](https://github.com/dragon66/icafe/raw/master/images/stonehouse.png)

"Saved GIF image without dither - noDither.gif" ![example](https://github.com/dragon66/icafe/raw/master/images/noDither.gif)

"Saved GIF image with dither - withDither.gif" ![example](https://github.com/dragon66/icafe/raw/master/images/withDither.gif)

   As you see, using "icafe", even when saved as GIF image, the quality is great!
***
* Split animated GIF

     This is how you can split an animated GIF into separate GIF images:

		import cafe.image.ImageIO;
		import cafe.image.core.ImageType;
		import cafe.image.gif.GIFTweaker;
		import cafe.image.writer.ImageWriter;

        import java.io.FileInputStream;

		public class TestGIFTweaker {

			public TestGIFTweaker() {}

			public static void main(String[] args) throws Exception {
			
				ImageWriter writer = ImageIO.getWriter(ImageType.GIF);
		
				FileInputStream is = new FileInputStream(args[0]);
				
				GIFTweaker.splitFramesEx(is, writer, "split");
				
				is.close();
			}
		}

    Here we first grab a writer for GIF image, create input stream from the animated GIF, then call splitFramesEx on GIFTweaker which is a utility class with all static methods. One of the arguments "split" for the splitFramesEx method is a prefix for the output GIF images. If you pass in a path followed by the prefix, it will put the split images under the path with names started with the prefix. 

   Call the main method and pass in the path of the animated GIF - `java TestGIFTweaker images/butterfly.gif`, it will split it into 16 frames and preserve the transparency!

   Here are the original image and the first split frame:

 ![Animated butterfly](https://github.com/dragon66/icafe/raw/master/images/butterfly.gif) 
![split-frame-0](https://github.com/dragon66/icafe/raw/master/images/split_frame_0.gif)   

   We save the split frames by passing in an "ImageWriter" which is an interface for all the "ImageWriter" implementations. This makes it possible for us to save the frames in format other than GIF, such as JPEG, TIFF, PNG etc as long as they are supported by "icafe".

   When splitting animated GIFs, we do not just grab the internal frames of the image but taking into account the graphic control parameters coming with every frame, especially the "disposal method". This way, we can "correctly" handle partial or transparent internal frames.

***
* Create animated GIF from a bunch of Java BufferedImage

   It is equally easy to create an animated GIF from a number of Java BufferedImage:

		import java.awt.image.BufferedImage;
		import java.io.FileOutputStream;

		import cafe.image.gif.GIFTweaker;
		import cafe.util.FileUtils;

		public class TestGIFTweaker {

			public TestGIFTweaker() {}

			public static void main(String[] args) throws Exception {
				FileOutputStream fout = new FileOutputStream("flypiggie.gif");
				
				File[] files = FileUtils.listFilesMatching(new File(args[0]), args[1]);
				'
				BufferedImage[] images = new BufferedImage[files.length];
				int[] delays = new int[images.length];
				
				for(int i = 0; i < files.length; i++) {
					FileInputStream fin = new FileInputStream(files[i]);
					BufferedImage image = javax.imageio.ImageIO.read(fin);
					images[i] = image;
					delays[i] = 100;
					fin.close();
				}

				GIFTweaker.writeAnimatedGIF(images, delays, fout);
                fout.close();
			}
		}

   We run it like this: `java TestGIFTweaker images  tmp-\d{1,2}\.gif`. The first argument is the folder containing the separate GIF images, and the second argument is an regular expression to select the GIF images to create the animated GIF. Here our frames are named "tmp-00.gif" through "tmp-04.gif" and the output is "flypiggie.gif" as shown below:


 ![piggie-00](https://github.com/dragon66/icafe/raw/master/images/tmp-00.gif) ![flypigge](https://github.com/dragon66/icafe/raw/master/images/flypiggie.gif)   

   **Note:** The above written animated GIF assumes all the frames' coordinate are at (0,0), disposal method as "restore to background", and frame loops forever. To fine tune the writing process, we can create instance of GIFFrame with parameters such as "delay", "disposal method", "user input flag", frame transparent color, as well as different coordinates for different frames.

***
* Extract thumbnail image from a JPEG image

   There are several places where you may find a JPEG thumbnail - APP0, APP1, and APP13 segments. APP1 segment often stores EXIF data along with a thumbnail. APP0 also called JFIF segment which may contain a thumbnail image but this is rather rare. APP13 also referred to as Adobe IRB (Image Resource Block) which often contains a thumbnail. We can extract EXIF and/or APP13 Photoshop thumbnail images from JPEG image like this:
		import java.io.FileInputStream;

		import cafe.image.jpeg.JPEGTweaker;

		public class TestJPEGTweaker {
			public static void main(String[] args) throws Exception {
				FileInputStream fin = new FileInputStream(args[0]);
				JPEGTweaker.extractThumbnail(fin, "thumbnail");
				fin.close();
			}	
		}

   We run `java TestJPEGTweaker images\YCCK_color.jpg`, the extracted thumbnails are "thumbnail_exif_t.jpg" and "thumbnail_photoshop_t.jpg" respectively for EXIF and Adobe APP13 segment. Here are the original and extracted thumbnail images:

 ![example](https://github.com/dragon66/icafe/raw/master/images/YCCK_color.jpg) ![adobe_thumbnail](https://github.com/dragon66/icafe/raw/master/images/thumbnail_photoshop_t.jpg) ![exif_thumbnail]
(https://github.com/dragon66/icafe/raw/master/images/thumbnail_exif_t.jpg)

   **Note:** Theoretically, the above code could extract APP0, EXIF, and APP13 thumbnails at the same time. But I have never seen a JPEG with APP0 thumbnail.
***
* Insert thumbnail image to a JPEG image
  
   With "icafe", We can also insert an EXIF thumbnail image into a JPEG image. This is an on-going function given the complexity of the EXIF data structure. An interesting thing is the thumbnail of a JPEG image is **NOT** necessarily the same content as the main image itself depending on the image manipulation software that was used to create the edited JPEG. Now let's see what this means by inserting a thumbnail resized from a different image to an existing image.

		import java.util.Date;

		import cafe.image.jpeg.JPEGTweaker;
		import cafe.image.meta.exif.Exif;
		import cafe.image.meta.exif.ExifTag;
		import cafe.image.tiff.ASCIIField;
		import cafe.image.tiff.IFD;
		import cafe.image.tiff.RationalField;
		import cafe.image.tiff.ShortField;
		import cafe.image.tiff.TiffField;
		import cafe.image.tiff.UndefinedField;

		public class TestThumbnail {
			public static void main(String[] args) throws Exception {
				FileInputStream fin = new FileInputStream(args[0]);
				FileOutputStream fout = new FileOutputStream("thumbnailAdded.jpg");
				JPEGTweaker.insertExif(fin, fout, populateExif());
				fin.close();
				fout.close();
			}
			
			// This method is for testing only
			private static Exif populateExif() throws Exception {
				// Create an EXIF wrapper
				Exif exif = new Exif(Exif.EXIF_FLAVOR_JPG);		
				// ExifSubIFD
				IFD exifSubIFD = new IFD();		
				DateFormat formatter = new SimpleDateFormat("yyyy:MM:dd HH:mm:ss");
				TiffField<?> tiffField = new RationalField(ExifTag.EXPOSURE_TIME.getValue(), new int[] {10, 600});
				exifSubIFD.addField(tiffField);
				tiffField = new RationalField(ExifTag.FNUMBER.getValue(), new int[] {49, 10});
				exifSubIFD.addField(tiffField);
				tiffField = new ShortField(ExifTag.ISO_SPEED_RATINGS.getValue(), new short[]{273});
				exifSubIFD.addField(tiffField);
				//All four bytes should be interpreted as ASCII values - represents [0220]
				tiffField = new UndefinedField(ExifTag.EXIF_VERSION.getValue(), new byte[]{48, 50, 50, 48});
				exifSubIFD.addField(tiffField);
				tiffField = new ASCIIField(ExifTag.DATE_TIME_ORIGINAL.getValue(), formatter.format(new Date()) + '\0');
				exifSubIFD.addField(tiffField);
				tiffField = new ASCIIField(ExifTag.DATE_TIME_DIGITIZED.getValue(), formatter.format(new Date()) + '\0');
				exifSubIFD.addField(tiffField);
				tiffField = new RationalField(ExifTag.FOCAL_LENGTH.getValue(), new int[] {240, 10});
				exifSubIFD.addField(tiffField);
				// Insert ExifSubIFD
				exif.addExif(exifSubIFD);
				// Insert ThumbNailIFD
				// If don't provide thumbnail image, it will be created later from the input stream
				exif.addThumbnail(javax.imageio.ImageIO.read(new FileInputStream("images/exif_thumbnail.jpg"))); 
					
				return exif;
			}
		}

   Run "java TestThumbnail images\10.jpg", the output file is "thumbnailAdded.jpg" 

   ![thumbnailAdded](https://github.com/dragon66/icafe/raw/master/images/thumbnailAdded.jpg) 

   which contains a thumbnail image "exif_thumbnail.jpg" 

   ![exif_thumbnail](https://github.com/dragon66/icafe/raw/master/images/exif_thumbnail.jpg)

***
* Remove EXIF data from JPEG image

   Using JPEGTweaker, it's possible to remove EXIF data from JPEG images. EXIF is a format that is a standard for storing interchange information in digital photography image files. Almost all new digital cameras use the EXIF to store information such as shutter speed, exposure compensation, F number, if a flash was used,  date and time the image was taken. Some images may even store GPS information so you can easily see where the images were taken!

   The following is part of the EXIF dump of "example.jpg" from "JPEGSnoop" utility:

       		APP1: EXIF/XMP/ExtendedXMP
			Byte order: Intel LITTLE_ENDIAN
			************************************************
			IFD 0 => offset byte 8
			Total number of fields: 11
			Field 0 =>
			Tag: ImageDescription [Value: 0x010E] (Baseline)
			Data type: ASCII
			Field length: 32
			Field value: 
			Field 1 =>
			Tag: Make [Value: 0x010F] (Baseline)
			Data type: ASCII
			Field length: 6
			Field value: Canon
			Field 2 =>
			Tag: Model [Value: 0x0110] (Baseline)
			Data type: ASCII
			Field length: 24
			Field value: Canon PowerShot SX20 IS
			Field 3 =>
			Tag: Orientation [Value: 0x0112] (Baseline)
			Data type: Short
			Field length: 1
			Field value: [1] TopLeft
			Field 4 =>
			Tag: XResolution [Value: 0x011A] (Baseline)
			Data type: Rational
			Field length: 1
			Field value: [180/1]
			Field 5 =>
			Tag: YResolution [Value: 0x011B] (Baseline)
			Data type: Rational
			Field length: 1
			Field value: [180/1]
			Field 6 =>
			Tag: ResolutionUnit [Value: 0x0128] (Baseline)
			Data type: Short
			Field length: 1
			Field value: [2] Inch
			Field 7 =>
			Tag: DateTime [Value: 0x0132] (Baseline)
			Data type: ASCII
			Field length: 20
			Field value: 2010:04:04 08:58:03
			Field 8 =>
			Tag: YCbCrPositioning [Value: 0x0213] (Extended)
			Data type: Short
			Field length: 1
			Field value: [2] Cosited
			Field 9 =>
			Tag: ExifSubIFD [Value: 0x8769] (Private)
			Data type: Long
			Field length: 1
			Field value: [244] 
			<<ExifSubIFD: offset byte 130>>
			-----Total number of fields: 32
			-----Field 0 =>
			-----Tag: ExposureTime [Value: 0x829A]
			-----Data type: Rational
			-----Field length: 1
			-----Field value: [1/640]
			-----Field 1 =>
			-----Tag: FNumber [Value: 0x829D]
			-----Data type: Rational
			-----Field length: 1
			-----Field value: [28/10]
			-----Field 2 =>
			-----Tag: ISOSpeedRatings [Value: 0x8827]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [160] 
			-----Field 3 =>
			-----Tag: ExifVersion [Value: 0x9000]
			-----Data type: Undefined
			-----Field length: 4
			-----Field value: 0221
			-----Field 4 =>
			-----Tag: DateTimeOriginal [Value: 0x9003]
			-----Data type: ASCII
			-----Field length: 20
			-----Field value: 2010:04:04 08:58:03
			-----Field 5 =>
			-----Tag: DateTimeDigitized [Value: 0x9004]
			-----Data type: ASCII
			-----Field length: 20
			-----Field value: 2010:04:04 08:58:03
			-----Field 6 =>
			-----Tag: ComponentConfiguration [Value: 0x9101]
			-----Data type: Undefined
			-----Field length: 4
			-----Field value: [0x01,0x02,0x03,0x00]
			-----Field 7 =>
			-----Tag: CompressedBitsPerPixel [Value: 0x9102]
			-----Data type: Rational
			-----Field length: 1
			-----Field value: [3/1]
			-----Field 8 =>
			-----Tag: ShutterSpeedValue [Value: 0x9201]
			-----Data type: SRational
			-----Field length: 1
			-----Field 9 =>
			-----Tag: ApertureValue [Value: 0x9202]
			-----Data type: Rational
			-----Field length: 1
			-----Field value: [95/32]
			-----Field 10 =>
			-----Tag: ExposureBiasValue [Value: 0x9204]
			-----Data type: SRational
			-----Field length: 1
			-----Field 11 =>
			-----Tag: MaxApertureValue [Value: 0x9205]
			-----Data type: Rational
			-----Field length: 1
			-----Field value: [95/32]
			-----Field 12 =>
			-----Tag: MeteringMode [Value: 0x9207]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [5] 
			-----Field 13 =>
			-----Tag: Flash [Value: 0x9209]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [16] 
			-----Field 14 =>
			-----Tag: FocalLength [Value: 0x920A]
			-----Data type: Rational
			-----Field length: 1
			-----Field value: [5000/1000]
			-----Field 15 =>
			-----Tag: MakerNote [Value: 0x927C]
			-----Data type: Undefined
			-----Field length: 2284
			-----Field value: [0x1B,0x00,0x01 ...]
			-----Field 16 =>
			-----Tag: UserComment [Value: 0x9286]
			-----Data type: Undefined
			-----Field length: 264
			-----Field value: [0x00,0x00,0x0000 ...]
			-----Field 17 =>
			-----Tag: FlashPixVersion [Value: 0xA000]
			-----Data type: Undefined
			-----Field length: 4
			-----Field value: 0100
			-----Field 18 =>
			-----Tag: ColorSpace [Value: 0xA001]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [1] 
			-----Field 19 =>
			-----Tag: ExifImageWidth [Value: 0xA002]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [4000] 
			-----Field 20 =>
			-----Tag: ExifImageHeight [Value: 0xA003]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [3000] 
			-----Field 21 =>
			-----Tag: ExifInteroperabilityOffset [Value: 0xA005]
			-----Data type: Long
			-----Field length: 1
			-----Field value: [3310] 
			-----<<ExifInteropSubIFD: offset byte 510>>
			----------Total number of fields: 4
			----------Field 0 =>
			----------Tag: InteroperabilityIndex [Value: 0x0001]
			----------Data type: ASCII
			----------Field length: 4
			----------Field value: R98
			----------Field 1 =>
			----------Tag: InteroperabilityVersion [Value: 0x0002]
			----------Data type: Undefined
			----------Field length: 4
			----------Field value: [0x30,0x31,0x30,0x30]
			----------Field 2 =>
			----------Tag: RelatedImageWidth [Value: 0x1001]
			----------Data type: Short
			----------Field length: 1
			----------Field value: [4000] 
			----------Field 3 =>
			----------Tag: RelatedImageLength [Value: 0x1002]
			----------Data type: Short
			----------Field length: 1
			----------Field value: [3000] 
			-----Field 22 =>
			-----Tag: FocalPlanXResolution [Value: 0xA20E]
			-----Data type: Rational
			-----Field length: 1
			-----Field value: [4000000/244]
			-----Field 23 =>
			-----Tag: FocalPlanYResolution [Value: 0xA20F]
			-----Data type: Rational
			-----Field length: 1
			-----Field value: [3000000/183]
			-----Field 24 =>
			-----Tag: FocalPlanResolutionUnit [Value: 0xA210]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [2] 
			-----Field 25 =>
			-----Tag: SensingMethod [Value: 0xA217]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [2] 
			-----Field 26 =>
			-----Tag: FileSource [Value: 0xA300]
			-----Data type: Undefined
			-----Field length: 1
			-----Field value: [0x03]
			-----Field 27 =>
			-----Tag: CustomRendered [Value: 0xA401]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [0] 
			-----Field 28 =>
			-----Tag: ExposureMode [Value: 0xA402]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [0] 
			-----Field 29 =>
			-----Tag: WhileBalence [Value: 0xA403]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [0] 
			-----Field 30 =>
			-----Tag: DigitalZoomRatio [Value: 0xA404]
			-----Data type: Rational
			-----Field length: 1
			-----Field value: [4000/4000]
			-----Field 31 =>
			-----Tag: SceneCaptureType [Value: 0xA406]
			-----Data type: Short
			-----Field length: 1
			-----Field value: [0] 
			Field 10 =>
			Tag: GPSSubIFD [Value: 0x8825] (Private)
			Data type: Long
			Field length: 1
			Field value: [3364] 
			<<GPSSubIFD: offset byte 142>>
			-----Total number of fields: 9
			-----Field 0 =>
			-----Tag: GPSVersionID [Value: 0x0000]
			-----Data type: Byte
			-----Field length: 4
			-----Field value: [0x02,0x02,0x00,0x00]
			-----Field 1 =>
			-----Tag: GPSLatitudeRef [Value: 0x0001]
			-----Data type: ASCII
			-----Field length: 2
			-----Field value: N
			-----Field 2 =>
			-----Tag: GPSLatitude [Value: 0x0002]
			-----Data type: Rational
			-----Field length: 3
			-----Field value: [31/1,11/1,77029/1587]
			-----Field 3 =>
			-----Tag: GPSLongitudeRef [Value: 0x0003]
			-----Data type: ASCII
			-----Field length: 2
			-----Field value: W
			-----Field 4 =>
			-----Tag: GPSLongitude [Value: 0x0004]
			-----Data type: Rational
			-----Field length: 3
			-----Field value: [7/1,44/1,28024/507]
			-----Field 5 =>
			-----Tag: GPSAltitudeRef [Value: 0x0005]
			-----Data type: Byte
			-----Field length: 1
			-----Field value: [0x00]
			-----Field 6 =>
			-----Tag: GPSAltitude [Value: 0x0006]
			-----Data type: Rational
			-----Field length: 1
			-----Field value: [48350/27]
			-----Field 7 =>
			-----Tag: GPSTimeStamp [Value: 0x0007]
			-----Data type: Rational
			-----Field length: 3
			-----Field value: [8/1,58/1,3/1]
			-----Field 8 =>
			-----Tag: GPSDateStamp [Value: 0x001D]
			-----Data type: ASCII
			-----Field length: 11
			-----Field value: 2010:04:04
			************************************************
			IFD 1 => offset byte 3570
			Total number of fields: 6
			Field 0 =>
			Tag: Compression [Value: 0x0103] (Baseline)
			Data type: Short
			Field length: 1
			Field value: [6] JPEG ('old-style' JPEG)
			Field 1 =>
			Tag: XResolution [Value: 0x011A] (Baseline)
			Data type: Rational
			Field length: 1
			Field value: [180/1]
			Field 2 =>
			Tag: YResolution [Value: 0x011B] (Baseline)
			Data type: Rational
			Field length: 1
			Field value: [180/1]
			Field 3 =>
			Tag: ResolutionUnit [Value: 0x0128] (Baseline)
			Data type: Short
			Field length: 1
			Field value: [2] Inch
			Field 4 =>
			Tag: JPEGInterchangeFormat/JpegIFOffset [Value: 0x0201] (Extended)
			Data type: Long
			Field length: 1
			Field value: [3664] 
			Field 5 =>
			Tag: JPEGInterchangeFormatLength/JpegIFByteCount [Value: 0x0202] (Extended)
			Data type: Long
			Field length: 1
			Field value: [5084] 

   You can see there are a lot information buried inside this image - apart from camera specifics, it also shows GPS information such as latitude and altitude telling you where this picture was taken making it a privacy hazard.

   Now let's see how we can remove EXIF from a JPEG image:

	    import java.io.FileInputStream;
		import java.io.FileOutputStream;
		import cafe.image.jpeg.JPEGTweaker;

		public class TestJPEGTweaker {
			public static void main(String[] args) throws Exception {
				FileInputStream fin = new FileInputStream(args[0]);
				FileOutputStream fout = new FileOutputStream("ExifRemoved.jpg");
				JPEGTweaker.removeExif(fin, fout);
				fin.close();
				fout.close();
			}	
		}

   Run `java TestJPEGTweaker images/example.jpg`, the output is "ExifRemoved.jpg" with EXIF information removed from "example.jpg".

   Still as easy as before plus we don't even need to re-compress the original image! 
***
* Split multipage TIFF image into separate TIFF images

   The following example shows how you can use "icafe" to split a multipage TIFF image into single page TIFFs without ~~JAI~~ - yes, you **don't** need ~~JAI~~ or any native code to split a multipage TIFF anymore, just pure Java:

		import cafe.io.RandomAccessInputStream;
		import cafe.io.FileCacheRandomAccessInputStream;
		import cafe.util.FileUtils;

		public class TestTIFFTweaker {

			public static void main(String[] args) throws Exception {
				RandomAccessInputStream rin = new FileCacheRandomAccessInputStream(new FileInputStream(args[0]));
				TIFFTweaker.splitPages(rin, FileUtils.getNameWithoutExtension(new File(args[0])));
				rin.close();
			}
		}

   Run "java TestTIFFTweaker images/1.tif", it will split "1.tif" into 6 single page TIFFs named [1_page_#0](https://www.dropbox.com/s/qjgpystqwld5vwe/1_page_%230.tif) through [1_page_#5](https://www.dropbox.com/s/ta41txtzupgiecr/1_page_%235.tif?dl=0). One of the nice thing about this is the splitting process doesn't need to decompress the original image. So it's quick and the resulting images are faithful to the original image.
***
* Create multipage TIFF image

   We can create a multipage TIFF images from a series of Java BufferedImages. We are not interested in how the BufferedImages are created in the first place. In this example, we read existing GIF images using Java imageio, feed them to our familiar "TIFFTweaker" utility, setting some parameters for the underlying "TIFFWriter" like compression type, color depth, whether or not to keep transparency etc., and we are done:

		import java.awt.image.BufferedImage;
		import java.io.FileInputStream;
		import java.io.FileOutputStream;

		import cafe.image.core.ImageMeta;
		import cafe.image.options.TIFFOptions;
		import cafe.image.tiff.TIFFTweaker;
		import cafe.image.tiff.TiffFieldEnum.Compression;
		import cafe.io.FileCacheRandomAccessInputStream;
		import cafe.io.FileCacheRandomAccessOutputStream;
		import cafe.io.RandomAccessInputStream;
		import cafe.io.RandomAccessOutputStream;
		import cafe.util.FileUtils;

		public class TestTIFFTweaker {

			public static void main(String[] args) throws Exception {
				RandomAccessOutputStream rout = new FileCacheRandomAccessOutputStream(new FileOutputStream("multipage.tif"));
				
				File[] files = FileUtils.listFilesMatching(new File(args[0]), args[1]);
				BufferedImage[] images = new BufferedImage[files.length];				
				for(int i = 0; i < files.length; i++) {
					FileInputStream fin = new FileInputStream(files[i]);
					BufferedImage image = javax.imageio.ImageIO.read(fin);
					images[i] = image;
					fin.close();
				}				
				ImageMeta.ImageMetaBuilder builder = new ImageMeta.ImageMetaBuilder();
				  
				TIFFOptions tiffOptions = new TIFFOptions();
				tiffOptions.setTiffCompression(Compression.LZW);
				tiffOptions.setApplyPredictor(true);
				tiffOptions.setDeflateCompressionLevel(6);
				builder.imageOptions(tiffOptions);
				
				ImageMeta[] meta = new ImageMeta[3];
				meta[0] =  builder.hasAlpha(true).build();
				
				tiffOptions = new TIFFOptions(tiffOptions); // Copy constructor		
				tiffOptions.setTiffCompression(Compression.DEFLATE);
								
				meta[1] =  builder.imageOptions(tiffOptions).build();
				
				tiffOptions = new TIFFOptions(tiffOptions);				
				tiffOptions.setTiffCompression(Compression.CCITTFAX4);
				
				meta[2] = builder.bilevel(true).imageOptions(tiffOptions).build();
				
				TIFFTweaker.writeMultipageTIFF(rout, meta, images);

				rout.close();
			}
		}

   Run "java TestTIFFTweaker images tmp-\d{1,2}\.gif". The input images are the same ones used in the example to create animated GIF - the piggies. In this example, we set parameters to control how different pages of the multipage TIFF should be generated: what kind of compression to use, whether to use full color or black and white, to include transparency or not. The result is a 5 page TIFF [piggie](https://www.dropbox.com/s/g4d2w6ipacf1rnf/piggie.tif) with the first and second pages as full color images and compressed using "LZW" and "Deflate". The third through fifth pages are black and white images compressed using "Group4" fax. Besides, the first and second images both have an extra sample channel for alpha, so they are transparent.

* Merge multiple page TIFFs

   We can also merge multiple page TIFF images together. Here is how you can merge two TIFF images:

		import java.io.FileInputStream;
		import java.io.FileNotFoundException;
		import java.io.IOException;

		import cafe.image.tiff.TIFFTweaker;
		import cafe.io.FileCacheRandomAccessInputStream;
		import cafe.io.FileCacheRandomAccessOutputStream;
		import cafe.io.RandomAccessInputStream;
		import cafe.io.RandomAccessOutputStream;

		import java.io.FileOutputStream;

		public class TestTiffMerge {

			public static void main(String[] args) throws FileNotFoundException, IOException {
				File image1 = new File(args[0]);
				File image2 = new File(args[1]);
				FileOutputStream out = new FileOutputStream(args[2]);
				RandomAccessOutputStream dest = new FileCacheRandomAccessOutputStream(out);
				TIFFTweaker.mergeTiffImagesEx(dest, image1, image2);
				out.close();
			}
		}

   When we call "java images\1.tif images\layers.tif merged.tif", we merged two TIFFs [1](https://www.dropbox.com/s/xaey34s4eezvecq/1.tif) and [layers](https://www.dropbox.com/s/pq9fmx0y7xf9g4p/layers.tif) to one TIFF [merged](https://www.dropbox.com/s/dre1a9k68v57ml4/merged.tif).

   You are not limited to merge two TIFFs at a time, you can actually pass in an array of TIFF image files and have "icafe" merge them all at once creating hundreds of pages in a few seconds provided you have enough memory! This version works with BitsPerPixel > 8 and is much more robust than other versions.

   **Note:** here are some useful tools to cross check while using "icafe" library:
   * "tweakpng" - for PNG images
   * "JPEGsnoop" - for JPEG images
   * "AsTiffTagViewer" - for TIFF images

   [More cool things](https://github.com/dragon66/icafe/wiki/More-cool-things)

***