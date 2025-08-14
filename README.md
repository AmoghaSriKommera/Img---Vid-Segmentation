🖼️ Part A: Image Segmentation
Folder Setup:
I created a well-structured project directory, including folders for input images and output segmented results. This helped keep things organized and automated.

Script Creation:
I wrote a Python script (imgsegmentation.py) using the ultralytics library, which is built on YOLOv8. The script loads each image from the input folder, runs segmentation, and then saves the segmented images into a separate output folder.

Execution:
Running this script in VS Code allowed me to test and visualize the results immediately. Segmented images were automatically named and saved for easy review.

🎬 Part B: Video Segmentation Pipeline
Downloading and Preparing the Video:
I used the tool yt-dlp to download a video from YouTube. Then, I installed ffmpeg, added it to my system path, and verified it worked through the terminal.

Frame Extraction:
I converted the downloaded video into individual image frames using this command:
ffmpeg -i video.mp4 -vf fps=1 frames/frame%04d.png

This extracted one frame per second, giving a set of images to work with for segmentation.

Frame Segmentation:
I reused the YOLOv8 segmentation model to process each extracted frame. The output frames were saved with “_seg” added to their filenames in a new folder.

Video Reconstruction:
Finally, I stitched the segmented frames back into a video using:
ffmpeg -framerate 1 -i segmented_frames/frame%04d_seg.jpg -c:v libx264 -pix_fmt yuv420p output_video.mp4

This gave me a complete segmented video showing the detected masks frame by frame
