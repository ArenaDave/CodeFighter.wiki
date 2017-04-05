# Overview
The SpriteShifter app is a simple tool for manipulating images to create sprite sheets in one of three ways:

## Resize
This option resizes an existing horizontal sprite sheet into a new size (e.g. 64x64 to 32x32). When moving from larger to smaller, it samples all of the pixels in the origin image that would fall within the target pixel and takes the L*a*b* color-space average. When moving from smaller to larger, it applies a Gaussian Blur effect to soften the resulting image to visually match the origin.

To use this option, select a file using the "Select File" button, specify the input X & Y sizes and the output X & Y sizes, and click Resize.

## Create 8-direction rotation
This option takes a single existing image and creates a horizontal sprite sheet that represents the same image rotated to the 8 cardinal/ordinal directions. The rotation proceeds in a clockwise direction starting from a specified facing. It can also optionally resize the resulting sprite sheet by invoking the resize functionality used above. 

To use this option, select a file using the "Select File" button, specify the facing of the input file and the desired starting facing, and click Create.

## Merge
This option takes multiple existing images and attaches them together to create one continuous horizontal sprite sheet. The input files will be assembled in alphabetical order, so your file names must be in the sequence you want the final sprite sheet to use. It can also optionally resize the resulting sprite sheet by invoking the resize functionality used above. 

To use this option, select several files using the "Select File" button and click Assemble.