Here I am going to show some examples of how to use icafe library:

* Split animated GIF:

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

 ![Image](https://github.com/dragon66/icafe/raw/master/images/butterfly.gif) ![Image](https://github.com/dragon66/icafe/raw/master/images/bufferfly_frame_0.gif)

   
***
