* Read and write images using "icafe"

   "ICAFE" support reading for GIF, BMP, PNG, PCX, and TGA image formats and writing for GIF, PNG, TIFF, JPEG, BMP. Reading for JPEG and TIFF is in progress (TIFFReader now has limited support for RGB and Palette Color with LZW, Deflate, and Packbits compression). Compared with writing image, reading is of low priority for me. There are two reasons for this: first Java ImageIO already has read support for most of the common image formats except for TIFF; second, I have found over time I need more control over how images are written.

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
		import cafe.image.core.ImageMeta;
		import cafe.image.core.ImageType;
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
* "In place" TIFF image manipulation
   
   Albeit limited, "icafe" could even do some "in place" TIFF image manipulation. The "TIFFImage" class is a simple wrapper for a TIFF image either single or multipage TIFF. It has methods to add to or remove fields from certain page of a TIFF image. Here is an example to insert a "DateTime" field to the last page of a multipage TIFF:

		import java.io.FileInputStream;
		import java.io.FileOutputStream;
		import java.io.IOException;
		import java.text.DateFormat;
		import java.text.SimpleDateFormat;
		import java.util.Date;

		import cafe.image.tiff.ASCIIField;
		import cafe.image.tiff.TIFFImage;
		import cafe.image.tiff.TiffField;
		import cafe.image.tiff.TiffTag;
		import cafe.io.FileCacheRandomAccessInputStream;
		import cafe.io.FileCacheRandomAccessOutputStream;
		import cafe.io.RandomAccessInputStream;
		import cafe.io.RandomAccessOutputStream;

		public class TestTIFFImage {
			// Test manipulate TIFF image
			public static void main(String[] args) throws IOException {
				FileInputStream fin = new FileInputStream(args[0]);
				RandomAccessInputStream rin = new FileCacheRandomAccessInputStream(fin);
				FileOutputStream fout = new FileOutputStream("NEW.tif");
				RandomAccessOutputStream rout = new FileCacheRandomAccessOutputStream(fout);
				TIFFImage tiffImage = new TIFFImage(rin, rout);
				int numOfPages = tiffImage.getNumOfPages();
				tiffImage.setWorkingPage(numOfPages - 1); // Add something to the last page
				DateFormat formatter = new SimpleDateFormat("yyyy:MM:dd HH:mm:ss z");
				TiffField<?> tiffField = new ASCIIField(TiffTag.DATETIME.getValue(), formatter.format(new Date()) + '\0');
				tiffImage.addField(tiffField);
				tiffImage.write();
				rin.close(); // Release resources
				rout.close(); // Release resources
				fin.close(); // We need to close the stream explicitly since neither input 
				fout.close(); // nor output random stream closes the underlying stream
			}
		}

   In the above example, we create a "TIFFImage", pass in a "RandomInputStream" which is used to read the input TIFF image and a "RandomOutputStream" which is used to save as a new TIFF. We first retrieve the number of pages for the input TIFF and set the working page to the last page of it. We then create a "DateTime" field and add to the current working page. Finally we save the new "TIFFImage" as "NEW.tif". If you open the resulting page with a TIFF tool like "AsTiffTagViewer", you will find the "DateTime" field on the last page of the image.

***
* Extract ICC_Profile from JPEG

   This is an example showing how to extract and show ICC_Profile information:

		import java.io.FileInputStream;

		import cafe.image.jpeg.JPEGTweaker;
		import cafe.image.meta.icc.ICCProfile;

		public class TestJPEGTweaker {
			public static void main(String[] args) throws Exception {
				FileInputStream fin = new FileInputStream(args[0]);
				ICCProfile profile = JPEGTweaker.getICCProfile(fin);
				if(profile != null)
					JPEGTweaker.showICCProfile(profile);
				fin.close();
			}
		}

   Run "java images\exif-jpeg-thumbnail-sony-dsc-p150-inverted-colors.jpg" will produce the following output:

		*** Start of ICC_Profile Header ***
		Profile Size: 7261
		CMM Type: Lino
		Version: 2.10
		Profile/Device Class: 'mntr': display devices - CRTs and LCDs
		Color Space: RGB 
		PCS: XYZ 
		Date Created: 1998/2/9, 6:49:0
		Profile File Signature: acsp
		Primary Platform Signature: MSFT
		Flags: not embedded, used independently
		Device Manufacturer: IEC 
		Device Model: sRGB
		Device Attributes: reflective, glossy, positive, color
		Rendering Intent: perceptual
		PCS Illuminant: X = 0.9642029, Y = 1.0, Z = 0.8249054
		Profile Creator: HP  
		Profile ID: [0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00]
		*** End of ICC_Profile Header ***
		*** Start of ICC_Profile Tag Table ***
		Tag Count: 17
		Tag# 0, Tag Name: bTRC (blueTRCTag), Data Offset: 5201, Data Length: 2060
		Tag# 1, Tag Name: bXYZ (blueMatrixColumnTag), Data Offset: 575, Data Length: 20
		Tag# 2, Tag Name: BKPT (mediaBlackPointTag), Data Offset: 515, Data Length: 20
		Tag# 3, Tag Name: cprt (copyrightTag), Data Offset: 336, Data Length: 51
		Tag# 4, Tag Name: desc (profileDescriptionTag), Data Offset: 387, Data Length: 108
		Tag# 5, Tag Name: dmdd (deviceModelDescTag), Data Offset: 707, Data Length: 136
		Tag# 6, Tag Name: dmnd (deviceMfgDescTag), Data Offset: 595, Data Length: 112
		Tag# 7, Tag Name: gTRC (greenTRCTag), Data Offset: 3141, Data Length: 2060
		Tag# 8, Tag Name: gXYZ (greenMatrixColumnTag), Data Offset: 555, Data Length: 20
		Tag# 9, Tag Name: lumi (luminanceTag), Data Offset: 1013, Data Length: 20
		Tag# 10, Tag Name: meas (measurementTag), Data Offset: 1033, Data Length: 36
		Tag# 11, Tag Name: rTRC (redTRCTag), Data Offset: 1081, Data Length: 2060
		Tag# 12, Tag Name: rXYZ (redMatrixColumnTag), Data Offset: 535, Data Length: 20
		Tag# 13, Tag Name: tech (technologyTag), Data Offset: 1069, Data Length: 12
		Tag# 14, Tag Name: view (viewingConditionsTag), Data Offset: 977, Data Length: 36
		Tag# 15, Tag Name: vued (viewingCondDescTag), Data Offset: 843, Data Length: 134
		Tag# 16, Tag Name: wtpt (mediaWhitePointTag), Data Offset: 495, Data Length: 20
		*** End of ICC_Profile Tag Table ***

***
* Obtain text information embedded in PNG

   Quoting PNG 1.2 specification:

   > The iTXt, tEXt, and zTXt chunks are used for conveying textual information associated with the image. This specification refers to them generically as "text chunks".

   > Each of the text chunks contains as its first field a keyword that indicates the type of information represented by the text string. The following keywords are predefined and should be used where appropriate:

		   Title            Short (one line) title or caption for image
		   Author           Name of image's creator
		   Description      Description of image (possibly long)
		   Copyright        Copyright notice
		   Creation Time    Time of original image creation
		   Software         Software used to create the image
		   Disclaimer       Legal disclaimer
		   Warning          Warning of nature of content
		   Source           Device used to create the image
		   Comment          Miscellaneous comment; conversion from
							GIF comment
 

   "icafe" is able to extract from and insert into PNG all the three kinds of textural information. Let's see an example:

		import java.io.FileInputStream;
		import java.io.FileOutputStream;

		import cafe.image.png.PNGTweaker;
		import cafe.image.png.Chunk;
		import cafe.image.png.ChunkType;
		import cafe.image.png.TextBuilder;

		public class TestPNGTweaker {
			public static void main(String[] args) throws Exception {
				String text = PNGTweaker.read_text_chunks(args[0]);
				System.out.print(text);
			   
				TextBuilder builder = new TextBuilder(ChunkType.ITXT).keyword("Author").text("Wen Yu");
				Chunk authorChunk = builder.build();
				builder.keyword("Software").text("PNGTweaker 1.0");
				Chunk softwareChunk = builder.build();
				builder.keyword("Copyright").text("Copyright 2014 Wen Yu\nat Actuate Inc.");
				Chunk copyrightChunk = builder.build();
				
				Chunk[] chunks = new Chunk[] {authorChunk, softwareChunk, copyrightChunk};
		   
				FileInputStream fi = new FileInputStream(args[0]);
				FileOutputStream fo = new FileOutputStream("textInserted.png");
				
				PNGTweaker.insertChunks(chunks,	fi, fo);
				
				fi.close();
				fo.close();       
			}
		}

   Run "java images\ctzn0g04.png", this is the output from official png test "ctzn0g04.png":

		tEXt chunk:
		Title: PngSuite
		**********************
		tEXt chunk:
		Author: Willem A.J. van Schaik
		(willem@schaik.com)
		**********************
		zTXt chunk:
		Copyright: Copyright Willem van Schaik, Singapore 1995-96
		**********************
		zTXt chunk:
		Description: A compilation of a set of images created to test the
		various color-types of the PNG format. Included are
		black&white, color, paletted, with alpha channel, with
		transparency formats. All bit-depths allowed according
		to the spec are present.
		**********************
		zTXt chunk:
		Software: Created on a NeXTstation color using "pnmtopng".
		**********************
		zTXt chunk:
		Disclaimer: Freeware.
		**********************
		End of Image

   This also created a new output PNG image "textInserted.png" ![example](https://github.com/dragon66/icafe/raw/master/images/textInserted.png)

* Extract XMP data from JPEG

   Adobe sometimes uses APP1 segment to store XMP data which you can also extract with "icafe". The following are the XMP data extracted from "cmykjpg.jpg":

		<?xpacket begin="?" id="W5M0MpCehiHzreSzNTczkc9d"?>
		<x:xmpmeta x:xmptk='Adobe XMP Core 5.5-c021 79.154911, 2013/10/29-11:47:16        ' xmlns:x='adobe:ns:meta/'>
		    <rdf:RDF xmlns:rdf='http://www.w3.org/1999/02/22-rdf-syntax-ns#'>
			<rdf:Description dc:format='image/jpeg' photoshop:ColorMode='4' photoshop:ICCProfile='Uncoated FOGRA29 (ISO 12647-2:2004)' rdf:about='' xmlns:dc='http://purl.org/dc/elements/1.1/' xmlns:photoshop='http://ns.adobe.com/photoshop/1.0/' xmlns:stEvt='http://ns.adobe.com/xap/1.0/sType/ResourceEvent#' xmlns:xmp='http://ns.adobe.com/xap/1.0/' xmlns:xmpMM='http://ns.adobe.com/xap/1.0/mm/' xmp:CreateDate='2014-05-11T20:26:27-04:00' xmp:CreatorTool='Adobe Photoshop CC (Windows)' xmp:MetadataDate='2014-06-18T12:57:14-04:00' xmp:ModifyDate='2014-06-18T12:57:14-04:00' xmpMM:DocumentID='xmp.did:8b329805-62ae-f943-9fdc-8b03403c0117' xmpMM:InstanceID='xmp.iid:ac1efde9-349e-a24c-8232-280fa3a6f6d9' xmpMM:OriginalDocumentID='xmp.did:8b329805-62ae-f943-9fdc-8b03403c0117'>
			    <xmpMM:History>
				<rdf:Seq>
				    <rdf:li stEvt:action='created' stEvt:instanceID='xmp.iid:8b329805-62ae-f943-9fdc-8b03403c0117' stEvt:softwareAgent='Adobe Photoshop CC (Windows)' stEvt:when='2014-05-11T20:26:27-04:00'>
				    </rdf:li>
				    <rdf:li stEvt:action='converted' stEvt:parameters='from image/png to image/jpeg'>
				    </rdf:li>
				    <rdf:li stEvt:action='saved' stEvt:changed='/' stEvt:instanceID='xmp.iid:ac1efde9-349e-a24c-8232-280fa3a6f6d9' stEvt:softwareAgent='Adobe Photoshop CC (Windows)' stEvt:when='2014-06-18T12:57:14-04:00'>
				    </rdf:li>
				</rdf:Seq>
			    </xmpMM:History>
			</rdf:Description>
		    </rdf:RDF>
		</x:xmpmeta>
		<?xpacket end="w"?>

   The above examples are just part of the cool things that "icafe" could do. You can also remove ICC_Profile from JPEG images, manipulate PNG image trunks - inserting, deleting auxiliary chunks, merge or split IDATA chunk etc. The "TIFFTweaker" tool are able to insert pages into or remove pages from multi-page TIFF images as well.

   [Things to be desired](https://github.com/dragon66/icafe/wiki/Things-to-be-desired)

***