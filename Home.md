Here I am going to show some examples of how to use icafe library:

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
				
				GIFTweaker.splitFramesEx(is, writer, "bufferfly");
				
				is.close();
			}
		}

    Here we first grab a writer for GIF image, create input stream from the animated GIF, then call splitFramesEx on GIFTweaker which is a utility class with all static methods. One of the arguments "bufferfly" for the splitFramesEx method is a prefix for the output GIF images. If you pass in a path followed by the prefix, it will put the split images under the path with names started with the prefix. 

   Call the main method and pass in the path of the animated GIF - `java TestGIFTweaker images/buffterfly.gif`, it will split it into 16 frames.

   Here are the original image and the first split frame:

 ![Animated butterfly](https://github.com/dragon66/icafe/raw/master/images/butterfly.gif) 
![Butterfly-frame-0](https://github.com/dragon66/icafe/raw/master/images/bufferfly_frame_0.gif)   


   We save the split frames by passing in an "ImageWriter" which is an interface for all the "ImageWriter" implementations. This makes it possible for us to save the frames in format other than GIF, such as JPEG, TIFF, PNG etc as long as they are supported by "icafe".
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
				
				File[] files = FileUtils.listFilesMatching(new File(args[1]), args[2]);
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

***
* Extract thumbnail image from a JPEG image

   You can extract thumbnail images from JPEG image:
''
		import java.io.FileInputStream;

		import cafe.image.jpeg.JPEGTweaker;

		public class TestJPEGTweaker {
			public static void main(String[] args) throws Exception {
				FileInputStream fin = new FileInputStream(args[0]);
				JPEGTweaker.extractExifThumbnail(fin, "thumbnail");
				fin.close();
			}	
		}

   We run `java TestJPEGTweaker images/example.jpg`, the extracted thumbnail is "thumbnail.jpg". Here are the original and extracted thumbnail images:

 ![example](https://github.com/dragon66/icafe/raw/master/images/example.jpg) ![thumbnail](https://github.com/dragon66/icafe/raw/master/images/thumbnail.jpg)


***
* Remove EXIF data from JPEG image
