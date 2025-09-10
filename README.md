# Seam Carving Algorithm in C++

## Overview  
This project implements the **Seam Carving** algorithm for content-aware image resizing. It allows resizing images by removing or inserting seams — paths of least energy — either vertically or horizontally. Seam carving enables reducing or enlarging an image while preserving important features, such as objects or key regions, by intelligently removing pixels of least importance based on an energy function.

## Key Features  
- Resize images by removing vertical or horizontal seams.  
- Energy function based on gradient magnitude to evaluate pixel importance.  
- Dynamic resizing by specifying target width and height.

## Dependencies  
- **OpenCV** – For image processing and visualization.  
- **C++ STL** – For basic I/O and standard operations.

## Usage  
1. Install OpenCV.  
2. Build the project using your preferred build system (e.g., CMake or Make).  
3. Run the executable by providing the input image, target width, and target height.
